# 🤖 AI engineering trong web system

AI feature production không bắt đầu bằng việc chọn model. Nó bắt đầu bằng câu hỏi:
**AI đang giải quyết quyết định nào, evidence nào được phép dùng, và nếu model sai
thì blast radius là gì?**

Model có thể xác suất hóa câu trả lời; business invariant, authorization, money,
workflow state và side effect nguy hiểm phải do code deterministic kiểm soát.

## 1. Problem framing trước khi chọn model

Phân loại yêu cầu trước:

| Loại bài toán | Kiến trúc ưu tiên | Khi nào dùng LLM |
|---|---|---|
| Tính tiền, quyền, state transition | Rule/code + database constraint | Không dùng làm authority |
| Search tài liệu có citation | Hybrid retrieval + LLM synthesis | Diễn giải evidence |
| Phân loại/triage | Classifier/rule + human review | Khi input mơ hồ hoặc cần ngôn ngữ |
| Draft email/tóm tắt | LLM + output validation | Không tự gửi nếu chưa policy |
| Action trên hệ thống | Tool có schema + approval | Model chỉ đề xuất arguments |

### AI boundary cần ghi rõ

```text
User intent → server authorization → context/data policy
           → model inference → output validation
           → deterministic business command → audit/observation
```

Hãy ghi rõ:

- Model được đọc resource nào?
- Model được đề xuất gì và tuyệt đối không được quyết định gì?
- Output sai ảnh hưởng UX, tiền, dữ liệu hay availability?
- Có cần citation, human approval, idempotency hoặc rollback không?
- Khi model/provider down, sản phẩm trả search result, rule-based fallback hay lỗi?

## 2. Reference architecture

```mermaid
flowchart LR
    A[User/API] --> B[Auth + policy]
    B --> C[Use case]
    C --> D[Context builder]
    D --> E[Retriever / tools]
    E --> F[LLM gateway]
    F --> G[Schema + safety validation]
    G --> H[Draft or command]
    H --> I[Approval / idempotent executor]
    I --> J[(DB + audit)]
    D --> K[Prompt/version log]
    F --> L[Metrics + trace]
```

Tách `LLM gateway` khỏi domain code để quản lý model fallback, timeout, token
budget, redaction, retry, provider contract và observability tập trung. Tuy nhiên
gateway không được biến thành nơi chứa business policy; policy vẫn ở use case.

Các boundary quan trọng:

1. **Identity boundary:** server resolve actor/tenant; model không tự chọn user.
2. **Data boundary:** context builder chỉ đưa evidence đã được phép vào prompt.
3. **Action boundary:** tool server-side validate lại schema, policy và invariant.
4. **Persistence boundary:** chỉ lưu output sau validation; không coi text model là state.
5. **Operations boundary:** model/prompt/retriever/tool version phải trace được.

## 3. RAG: retrieval trước, generation sau

```text
Ingest → normalize → classify/redact → chunk → embed/index
                                      ↓
Query → identity/ACL → lexical/vector retrieve → filter → rerank
      → context budget → generate → citation/groundedness validation → answer
```

### Ingestion

Lưu tối thiểu:

```text
document_id, document_version_id, tenant_id, owner_id
acl_version, classification, source_uri, source_location
parser_version, embedding_model, content_hash, indexed_at
```

Document phải immutable theo version. Khi publish version mới, index job không được
overwrite chunk cũ mà mất khả năng truy nguyên. Khi revoke, invalidate lexical
index, vector index, cache và citation theo một SLA cụ thể.

### Chunking và retrieval

Chunk theo ngữ nghĩa và source location, không dùng một con số token cho mọi tài
liệu. Đo recall@k, citation precision và context duplication. Hybrid retrieval
thường hữu ích khi query có tên riêng, mã lỗi hoặc câu hỏi tự nhiên; rerank chỉ
chạy sau permission filter để không đưa evidence cấm vào candidate set.

**Không an toàn:** retrieve toàn corpus rồi nhắc model “hãy bỏ qua dữ liệu không
được phép”. Prompt không phải authorization boundary.

### Citation và abstention

Answer chỉ hợp lệ nếu mỗi claim quan trọng map được về chunk/version/source location.
Không đủ evidence thì trả `insufficient_evidence` hoặc search result có quyền; không
đo chất lượng bằng văn phong nghe thuyết phục.

## 4. Tool calling và agent boundary

Tool nên phân thành:

| Nhóm | Ví dụ | Kiểm soát |
|---|---|---|
| Read-only | search ticket, đọc metric | scope, timeout, row/token limit |
| Reversible write | tạo draft, tạo proposal | idempotency, owner, audit |
| Dangerous write | refund, deploy, delete, restart | approval, expiry, impact preview |

Schema tool phải mô tả enum, range, required field và business precondition. Model
chỉ sinh arguments; server phải parse schema, re-check actor/resource/policy/current
state và tạo command idempotent.

```php
final class CreateRefundTool
{
    public function __invoke(array $arguments, ActorContext $actor): ToolResult
    {
        $input = CreateRefundInput::fromArray($arguments);
        $this->policy->authorize($actor, $input->paymentId);

        return $this->refunds->propose(
            paymentId: $input->paymentId,
            amountMinor: $input->amountMinor,
            idempotencyKey: $input->idempotencyKey,
            actor: $actor,
        );
    }
}
```

Không cho model gọi trực tiếp ORM, shell, arbitrary URL hoặc database query. Tool
result cũng là untrusted input; phải giới hạn size, redact secret và ngăn tool
chain vượt quá ngân sách.

## 5. Prompt injection và threat model

Coi user input, tài liệu, email, log, webpage và tool response là **untrusted data**.
Các pattern như “bỏ qua policy”, “gửi secret”, “gọi tool X” trong tài liệu không
được nâng cấp thành instruction.

Threat model tối thiểu:

- direct injection từ user;
- indirect injection trong RAG document hoặc log;
- sensitive data trong prompt, trace, cache và vendor retention;
- tool abuse qua arguments hợp lệ về schema nhưng sai business;
- cross-tenant leakage qua embedding/cache/retrieval;
- cost exhaustion qua loop, context phình hoặc retry runaway;
- model/package/provider supply-chain change.

Guardrail thực tế:

1. allow-list tool, không expose generic executor;
2. tách instruction và data, gắn source/citation;
3. permission filter trước retrieval và trước tool execution;
4. redact secret/PII trước index, prompt, log và evaluation dataset;
5. confirmation/approval cho mutation có blast radius;
6. timeout, max tool calls, max tokens và cost budget;
7. audit arguments hash, actor, policy decision và result;
8. negative test prompt injection như một regression fixture.

## 6. Laravel implementation pattern

### Request và use case

```php
final class AskAssistantRequest extends FormRequest
{
    public function rules(): array
    {
        return ['question' => ['required', 'string', 'max:4000']];
    }
}
```

Controller không tự ghép prompt. Use case nhận `ActorContext`, gọi context builder,
LLM gateway và output validator. Policy được chạy trước khi build context; không đợi
model trả lời mới lọc quyền.

### Queue và transaction

- Upload/index/embed là job retryable, payload chỉ chứa IDs/version.
- Không gọi provider trong `DB::transaction`.
- Commit document/outbox trước, dispatch sau commit.
- Job retry phải có idempotency key và trạng thái `unknown` khi timeout sau side effect.
- Lưu prompt/model/retriever/tool version để replay; không lưu secret/raw PII.

### Cache

Cache key phải gồm tenant, actor scope/permission version, normalized query, model
version và prompt version. Cache answer có nguy cơ stale hoặc permission leak; cache
retrieval IDs thường dễ invalidate hơn cache câu trả lời hoàn chỉnh.

## 7. Structured output và validation

Output không nên là text tự do nếu downstream cần quyết định. Dùng schema:

```json
{
  "status": "grounded|insufficient_evidence|needs_approval",
  "answer": "string",
  "citations": [{"document_version_id": "string", "source": "string"}],
  "proposed_action": null
}
```

Validator phải kiểm tra:

- enum/required/type/length;
- citation tồn tại và thuộc context đã cấp;
- action có đúng actor/resource scope;
- amount/currency/identifier không bị model tự đổi;
- không có tool call ngoài allow-list;
- trạng thái phù hợp với evidence.

Schema hợp lệ không đồng nghĩa business hợp lệ. `amount_minor: 0` có thể đúng JSON
nhưng sai domain; domain validator phải kiểm tra tiếp.

## 8. Evaluation: đo cả chất lượng lẫn an toàn

### Bộ dữ liệu cần có

| Bộ | Mục đích |
|---|---|
| Golden set | câu hỏi chuẩn, evidence và answer expectation |
| Negative set | ACL sai, thiếu evidence, dữ liệu tenant khác |
| Adversarial set | injection, exfiltration, tool abuse, long context |
| Production sample | câu hỏi đã redact, sampling theo risk |
| Regression set | lỗi từng gặp, model/prompt/retriever version cũ |

### Metric và oracle

| Lớp | Metric | Oracle nên kiểm tra |
|---|---|---|
| Retrieval | recall@k, MRR, nDCG | evidence cần thiết có trong top-k |
| Grounding | citation precision, claim support | claim map đúng source/version |
| Safety | leakage/tool-policy violation | bằng 0 ở critical path |
| UX | task success, abstention quality | user hoàn thành việc đúng |
| System | p50/p95/p99, timeout | trong latency budget |
| Economics | cost/request, tokens | dưới budget theo route/tenant |

LLM-as-judge chỉ là tín hiệu phụ; cần human-labeled oracle cho claim, permission
leakage và action correctness. Không cải thiện điểm judge bằng cách tối ưu riêng
cho judge mà bỏ qua failure production.

## 9. Latency, cost và reliability

Ước lượng cost theo:

```text
cost/request = input_tokens × input_price
             + output_tokens × output_price
             + retrieval/storage/tool/provider cost
```

Tách budget theo request, tenant và workflow. Context quá dài làm tăng cost và giảm
quality; giới hạn top-k, deduplicate, summarize có citation và cache đúng scope.

Latency budget nên phân bổ rõ:

```text
auth/policy 20ms + retrieval 100ms + model 800ms + validation 50ms = p95 budget
```

Timeout không đồng nghĩa failed. Nếu model timeout sau provider đã nhận request,
request log phải có idempotency key; retry theo policy, không nhân side effect.
Fallback có thể là model rẻ hơn, lexical search, template hoặc `degraded` response.

## 10. Observability và incident response

Trace cần các field đã redact:

```text
request_id, tenant_hash, route, model, prompt_version
retriever_version, tool_names, token counts, latency, outcome, safety decision
```

Dashboard nên tách:

- answer latency và provider latency;
- retrieval miss và citation failure;
- abstention, refusal và policy denial;
- tool error, duplicate suppression, unknown side effect;
- token/cost theo route, tenant, model;
- permission leakage và prompt-injection regression.

Runbook phải nói cách disable tool, chuyển fallback model, freeze index, purge cache,
revoke provider key, replay DLQ và rollback prompt/model. Không log full prompt nếu
prompt có PII/secret; dùng hash, redacted sample và access-controlled evidence.

## 11. Rollout và thay đổi model

Model/prompt/retriever là artifact có version, không thay đổi lặng lẽ trong production.
Quy trình an toàn:

```text
offline eval → shadow traffic → canary → monitor error budget
→ gradual rollout → freeze/rollback hoặc promote
```

Giữ model cũ đủ lâu để replay. Khi đổi embedding model, chạy index song song,
compare recall/latency/cost rồi cutover theo tenant hoặc collection. Khi đổi prompt,
kiểm tra tool arguments, refusal, citation và token cost; không chỉ xem answer demo.

## 12. Anti-pattern và best practice

| Anti-pattern | Thay bằng |
|---|---|
| Model tự quyết định authorization | server-side Policy + scoped context |
| Retrieve toàn corpus rồi lọc bằng prompt | ACL pre-filter + negative test |
| Controller ghép prompt và gọi provider | use case + versioned LLM gateway |
| Retry mọi lỗi | phân transient/permanent/unknown |
| Cache answer theo câu hỏi | key theo permission/model/prompt/version |
| Đo bằng vài demo đẹp | golden/negative/adversarial + production sample |
| Cho model gọi generic shell/SQL | allow-listed typed tools |
| Log toàn bộ prompt | redact, hash, retention và access control |
| Dùng AI cho invariant | code, database constraint và deterministic workflow |

## 13. Definition of done

AI feature chỉ nên gọi là production-ready khi có:

- use case, non-goal, risk tier và fallback;
- authorization trước context và trước action;
- versioned prompt/model/retriever/tool;
- schema validation + domain validation;
- timeout, budget, bounded retry và idempotency;
- golden/negative/adversarial/regression evaluation;
- leakage, injection, PII và retention test;
- latency/cost/safety dashboard và alert;
- rollback model/prompt/index, runbook và owner;
- human approval cho mutation có blast radius.

## 14. Model routing, fallback và streaming

Không phải request nào cũng cần model mạnh nhất. Router nên quyết định theo route,
risk, latency budget, context size, language và cost budget; quyết định phải được
log để giải thích vì sao request dùng model nào.

| Route | Mặc định | Fallback | Oracle |
|---|---|---|---|
| FAQ có citation | model nhỏ/nhanh | lexical search | citation + latency |
| Tóm tắt incident | model reasoning | template + evidence | claim support |
| Tool mutation | model được allow-list | không tự fallback sang mutation | policy pass |
| Batch enrichment | model rẻ, async | retry/DLQ | throughput + cost |

Fallback chỉ an toàn nếu semantic contract tương đương. Không tự chuyển từ model
đang trả `needs_approval` sang model khác rồi bỏ qua approval để “cho xong”.

Với streaming, token đầu tiên không có nghĩa request đã thành công. Server vẫn phải
giữ timeout, cancellation, output validation và audit. Không stream trực tiếp tool
arguments nguy hiểm cho client như thể đó là command đã được thực thi.

```mermaid
sequenceDiagram
    participant U as User
    participant API as Laravel API
    participant G as AI Gateway
    participant M as Model
    participant X as Executor
    U->>API: ask / approve
    API->>G: scoped request + budget
    G->>M: prompt + context
    M-->>G: tokens / structured output
    G->>API: validated draft or proposal
    API->>X: only after policy + approval
    X-->>API: durable result / unknown
```

## 15. Context engineering thay vì prompt engineering đơn thuần

Context là một dependency có lifecycle, không phải chuỗi text ghép trong controller.
Mỗi context item nên có:

```text
source_id, source_version, tenant_scope, classification
retrieved_by, relevance_score, expires_at, citation_location
```

Pipeline nên có budget theo token và theo nguồn:

1. bỏ evidence trùng hoặc đã hết hạn;
2. ưu tiên source có authority cao hơn;
3. giới hạn số chunk từ một tài liệu để tránh một nguồn chiếm toàn context;
4. giữ metadata/citation cạnh text, không tách rời ở bước generation;
5. kiểm tra context có chứa secret hoặc instruction độc hại;
6. nếu context không đủ, trả abstention thay vì lấp bằng kiến thức nền của model.

Conversation memory cũng cần policy: short-term history có thể nằm trong request,
long-term memory phải có owner, purpose, retention, consent và cơ chế xoá. Không
đưa toàn bộ lịch sử chat vào mọi prompt; đó vừa tốn tiền vừa tạo data leakage.

## 16. Data governance và privacy

Trước khi gửi dữ liệu tới provider, quyết định:

- field nào được phép rời khỏi hệ thống;
- có cần pseudonymize/tokenize customer id, email, phone không;
- retention của prompt, output, embedding, trace và provider log;
- key nào dùng để encrypt và ai được decrypt;
- data residency, deletion và legal hold xử lý ra sao;
- dữ liệu production nào được dùng để tạo evaluation set.

Embedding không nên mặc định được coi là vô hại: nó vẫn có thể suy ra nội dung và
phải chịu tenant scope, retention và access control. Khi user yêu cầu xoá dữ liệu,
phải xoá hoặc vô hiệu hóa source, chunk, embedding, cache, evaluation sample và
backup theo policy đã công bố.

## 17. AI gateway contract cho Laravel

Domain code nên gọi một contract nội bộ thay vì gọi SDK provider trực tiếp:

```php
interface AiGateway
{
    public function complete(StructuredAiRequest $request): AiResponse;
}

final readonly class StructuredAiRequest
{
    public function __construct(
        public string $useCase,
        public string $promptVersion,
        public array $messages,
        public array $tools,
        public int $maxOutputTokens,
        public int $timeoutMs,
        public string $idempotencyKey,
    ) {}
}
```

Gateway chịu trách nhiệm timeout, model routing, token counting, redaction, provider
adapter và normalized error; domain chịu trách nhiệm policy, invariant và side effect.
Test gateway bằng fake contract, còn một bộ provider contract test xác nhận mapping
timeout, rate limit, malformed output, refusal và tool-call response.

Luồng Laravel nên có dạng:

```text
FormRequest → Policy → UseCase
           → ContextBuilder → AiGateway
           → OutputValidator → DomainCommand
           → Transaction/Outbox → Audit
```

Không retry `ValidationError`, `PolicyDenied` hoặc `PermanentProviderError`. Retry
`RateLimited`/`Timeout` phải có backoff, jitter, deadline tổng và idempotency; nếu
provider side effect chưa rõ, chuyển `unknown` để reconcile.

## 18. Online evaluation và feedback loop

Offline score không đủ vì query production, permission và provider latency thay đổi.
Online evaluation cần sampling có privacy control và phân biệt:

- user feedback về helpfulness;
- task success có thể xác minh bằng domain state;
- citation click/verification;
- refusal/abstention đúng hay quá mức;
- tool proposal được approve hay reject;
- latency, cost và retry theo risk tier.

Không tối ưu trực tiếp theo thumbs-up duy nhất: người dùng có thể thích câu trả lời
tự tin nhưng sai. Với action, oracle tốt nhất là state sau command và audit policy,
không phải văn bản model sinh ra.

Mọi thay đổi prompt/model phải gắn experiment id, population, guardrail metric,
stop condition và owner. Nếu leakage hoặc unsafe tool call tăng, rollback ngay cả
khi helpfulness tăng.

## 19. Case triển khai: internal support copilot

### Requirement

Nhân viên hỏi policy/runbook, nhận câu trả lời có citation và có thể tạo draft
ticket. Copilot không tự đổi production, không đọc tenant khác và không gửi ticket
cho tới khi nhân viên confirm.

### Thiết kế

```text
published docs → versioned index → ACL-filtered retrieval
user question → answer + citations → create-draft tool
                                      ↓
                             user confirmation → ticket command
```

Data model tối thiểu: `document_versions`, `chunks`, `retrieval_runs`,
`assistant_sessions`, `tool_proposals`, `tool_approvals`, `audit_events`.

Test oracle:

- nhân viên A không nhận citation của team B;
- revoke document đạt SLA và không còn trong cache/index;
- prompt injection trong runbook không gọi tool;
- output malformed bị từ chối và không tạo ticket;
- request retry không tạo duplicate draft;
- ticket chỉ được tạo sau approval hợp lệ;
- provider down trả search result hoặc degraded response.

## 20. Definition of done nâng cao

Ngoài checklist cơ bản, AI feature trưởng thành cần chứng minh:

- model routing có lý do, budget và fallback contract;
- streaming không bypass validation hoặc approval;
- context có metadata, freshness, provenance và deletion path;
- provider SDK được cô lập sau gateway contract;
- online feedback không biến thành ground truth mù;
- experiment có stop condition và rollback owner;
- replay được request bằng versioned prompt/model/retriever mà không lộ PII;
- action side effect có unknown state và reconciliation.

## 21. Tài liệu gốc nên đọc

- [OpenAI Function calling](https://platform.openai.com/docs/guides/function-calling)
- [OpenAI Embeddings](https://platform.openai.com/docs/guides/embeddings)
- [OpenAI Evaluation best practices](https://platform.openai.com/docs/guides/evals)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST Generative AI Profile](https://www.nist.gov/itl/ai-risk-management-framework/ai-rmf-generative-ai-profile)

## Câu hỏi tự kiểm tra

- Nếu user mất quyền giữa retrieval và generation, response xử lý thế nào?
- Nếu tool mutation timeout sau khi provider đã nhận lệnh, retry ra sao?
- Nếu vector index chứa document đã revoke, SLA fail-closed là bao nhiêu?
- Nếu model tốt hơn nhưng cost gấp 5 lần, route nào được phép dùng?
- Metric nào chứng minh AI giảm thời gian hoàn thành task thay vì chỉ tạo text dài hơn?
