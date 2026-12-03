# 🧾 Project case: Ledger, marketplace payout & reconciliation

Case này luyện double-entry accounting, immutable history, money correctness và
settlement. Đây là case khó hơn “payment thành công”: tiền phải giải thích được
đang thuộc về ai, ở trạng thái nào và vì sao.

## 1. Invariant và model

- Tổng debit và credit của mỗi journal entry bằng nhau.
- Ledger entry đã posted không update/delete; correction là entry mới.
- Số dư available không âm nếu policy không cho overdraft.
- Payout không chạy hai lần cho cùng settlement window/beneficiary.
- Mọi amount có currency, minor unit và rounding policy.

```text
accounts, journal_entries, journal_lines
holds, settlements, payouts, payout_attempts
provider_events, reconciliation_runs
```

`journal_entries` là business audit; `accounts.balance` chỉ là projection tối ưu
đọc. Settlement đóng kỳ từ orders/refunds/fees; payout chuyển tiền sau hold period
và risk review.

## 2. API và flow

```text
GET  /accounts/{account}/balance
GET  /statements?cursor=
POST /payouts
POST /provider/webhooks
POST /reconciliation-runs
```

Order event → journal pending → fees/refund adjustment → settlement close → hold
release → payout intent → provider → reconcile. Không dùng floating point và không
để controller cộng/trừ balance bằng read-modify-write.

## 3. Laravel boundary

Money value object bắt currency/scale; database transaction lock account hoặc dùng
serializable/conditional version theo access pattern. Unique business key bảo vệ
journal/payout retry. Outbox phát event sau commit; webhook raw signature + unique
provider event. Support adjustment cần permission, reason, approval và audit.

Payout provider timeout là `unknown`; query/reconcile bằng idempotency key trước khi
tạo payout mới. Multi-currency không được tự quy đổi bằng rate hiện tại khi xem
statement cũ; lưu rate/source/effective time.

## 4. Test oracle, monitoring và trade-off

Property test mọi journal entry cân bằng, replay event không đổi tổng, refund không
âm, payout không double. Test rounding, currency mismatch, concurrent debit, retry
provider, late webhook, correction và reconciliation diff.

Theo dõi imbalance (phải bằng 0), pending/unknown payout, settlement lag, negative
balance, reconciliation mismatch, fee ratio và manual adjustment. Ledger chuẩn audit
nhưng query phức tạp; balance projection nhanh nhưng phải rebuild được từ journal.

## Câu hỏi interview

- Vì sao không update trực tiếp `wallet.balance` rồi ghi audit sau?
- Nếu payout đã gửi nhưng local transaction rollback thì xử lý gì?
- Reconciliation phát hiện lệch: freeze payout nào và khôi phục ra sao?
- Hold period giải quyết risk nào, không giải quyết risk nào?
