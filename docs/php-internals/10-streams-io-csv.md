# PHP streams, files và CSV I/O

## Bản chất

Stream là abstraction cho file, network, memory và filters. Đọc streaming giúp
memory bounded, nhưng không tự giải quyết encoding, malformed row, partial output,
retry hoặc transaction.

```php
function rows(string $path): Generator
{
    $handle = fopen($path, 'rb');
    try {
        while (($row = fgetcsv($handle)) !== false) {
            yield $row;
        }
    } finally {
        fclose($handle);
    }
}
```

## Hooks và best practice

Kiểm tra `fopen`/`fread`/`fputcsv` return value, stream metadata, timeout và filter.
Không tin path/filename client; dùng allowlist directory, server-generated name,
size cap, MIME/content validation và quarantine. `tmpfile`/temp directory cần cleanup
trên success/failure.

CSV contract phải ghi delimiter, enclosure, escape, newline, encoding, BOM, header,
quote/newline trong field và error row behavior. Import batch cần idempotency theo
import ID + source row, checkpoint và dead-letter rows.

## Verification

Test empty file, quoted comma/newline, invalid encoding, huge field, partial read,
client disconnect, disk full và duplicate retry. Đo peak memory và bytes output,
không chỉ assert số record.

## So sánh I/O

| Cách | Memory | Phù hợp | Rủi ro |
|---|---|---|---|
| `file_get_contents` | tỷ lệ file | file nhỏ | peak memory |
| `fgetcsv` loop | bounded | import tuần tự | malformed/encoding |
| Generator | lazy | pipeline | resource lifetime |
| temp file | disk bounded | sort/retry | cleanup/orphan |

Business import nên tách parse → validate → persist. Persist theo batch có transaction
và idempotency key; không giữ DB transaction trong lúc đọc toàn bộ file. Error row
ghi source row/checksum và cho phép retry riêng.

## Case

CSV export qua HTTP cần authorize trước stream, set headers trước bytes, xử lý client
disconnect và không cache private response. S3/object storage upload cần checksum/state

## Sample: import idempotent

```php
foreach (csvRows($path) as $rowNumber => $row) {
    $key = [$importId, $rowNumber];
    DB::transaction(function () use ($key, $row): void {
        if (ImportRow::where(['import_id' => $key[0], 'row_number' => $key[1]])->exists()) {
            return;
        }
        ImportRow::create([
            'import_id' => $key[0],
            'row_number' => $key[1],
            'payload_hash' => hash('sha256', json_encode($row)),
        ]);
        applyBusinessChange($row);
    });
}
```

Đây là sample minh họa; production nên dùng unique constraint `(import_id,row_number)`
và xử lý race bằng insert/upsert conflict. File parser không được là authority cho
business uniqueness.

## Case business

CSV có newline trong quoted field, encoding khác UTF-8, duplicate retry và disk full.
Contract phải quy định row nào lỗi, row hợp lệ có commit không, resume từ checkpoint
nào và output error report ở đâu.

## Tips/tricks

- Luôn đóng handle bằng finally.
- Không dùng client filename làm path; path traversal là security bug.
- Stream response phải set authorization/header trước byte đầu tiên.
- Đo peak memory, bytes và row number; đừng chỉ đếm records.

## Verification matrix

| Scenario | Expected oracle |
|---|---|
| quoted newline | row count/field giữ đúng |
| invalid encoding | reject/quarantine theo policy |
| disk full | cleanup và trạng thái retryable |
| client disconnect | handle đóng, không transaction treo |
| duplicate retry | unique key giữ một business effect |

Stream chỉ là transport optimization; business correctness vẫn cần checkpoint, unique constraint, validation và reconciliation.

## Tài liệu gốc

- [PHP streams](https://www.php.net/manual/en/book.stream.php)
- [PHP filesystem](https://www.php.net/manual/en/book.filesystem.php)
- [fgetcsv](https://www.php.net/manual/en/function.fgetcsv.php)
- [fputcsv](https://www.php.net/manual/en/function.fputcsv.php)
