# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: _(điền)_ · MSSV: _(điền)_ · Máy đo: Intel Core i7-13700H (14 lõi, 20 luồng), Windows 11 Home 26H2 (build 26300), Python 3.12.5.

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI độ trễ là p95 TTFT của các request HTTP 200, với mục tiêu ≤ 800 ms. Trong lab, TTFT đo từ lúc gateway bắt đầu xử lý request đến lúc nhận token đầu tiên. TPOT đo thời gian trung bình cho mỗi token sau token đầu, phản ánh tốc độ stream. Tách hai chỉ số giúp xác định độ trễ nằm ở lúc bắt đầu phản hồi hay trong quá trình sinh token. SLI khả dụng là số request HTTP 200 chia cho tổng số request, với mục tiêu ≥ 99% trong 30 ngày. Các ngưỡng trong `submission/slo.json` đã khớp đề bài.

**A2.** Tính lại từ `results/baseline.requests.jsonl` bằng cùng quy tắc chọn phần tử p95 của harness:

```python
import json
from pathlib import Path

with Path("results/baseline.requests.jsonl").open(encoding="utf-8") as log:
    rows = [json.loads(line) for line in log]
ttft = sorted(row["ttft_ms"] for row in rows
              if row["status"] == 200 and row["ttft_ms"] is not None)
index = min(len(ttft) - 1, int(0.95 * len(ttft)))
print(len(ttft), index, ttft[index])  # 137 130 188.0
```

Mẫu có 137 TTFT hợp lệ. Phần tử tại chỉ số 130 (vị trí thứ 131 khi đếm từ 1) là **188,0 ms**, khớp `results/baseline.json`. Cùng lượt đo, TTFT p50/p99 là 140,0/282,0 ms, TPOT p95 là 9,1 ms/token, và cả 137 request đều trả HTTP 200 với TTFT ≤ 800 ms. Do đó `success_rate` và `good_rate` đều bằng 100%, và `meets_slo` là `true` trong mẫu baseline. Đây là mốc đo tải bình thường, không bơm lỗi, để đối chiếu với các phép đo sau.

Ví dụ, request có `correlation_id` `000001-608099f6` trong log có TTFT 172,0 ms và tổng thời gian 453,0 ms. Span `chat main-large` trong `results/baseline.spans.jsonl` có cùng mã ở trường `trace_id` và ghi `duration_ms = 453.0`.

**A3.** Theo SLO trong `submission/slo.json`, error budget là `1 − 0,99 = 0,01` (1% số request). Cửa sổ 30 ngày có `30 × 24 × 60 = 43.200` phút, tương đương **432 phút** nếu lưu lượng đều và mọi request trong khoảng đó đều lỗi. Với 300 request/phút, tổng số request là 12.960.000, nên ngân sách là **129.600 request lỗi**.

## Phần B: Resilience dưới chaos

**B1.** Các thay đổi được áp dụng lũy kế. Mỗi ô ghi tỷ lệ thành công / p95 TTFT (ms) / số lần gọi provider trên mỗi request. Dấu — chỉ lượt đo không có request thành công để tính TTFT.

| Thay đổi và tệp kết quả | `errors` | `outage` | `ratelimit` |
|---|---|---|---|
| Starter · `results/before/chaos.json` | 76,81% / 172 / 1,000 | 0% / — / 1,000 | 85,19% / 234 / 1,000 |
| `is_retryable` · `results/cp2/01-retryable/chaos.json` | 76,81% / 172 / 1,000 | 0% / — / 1,000 | 85,19% / 234 / 1,000 |
| `backoff_delay` · `results/cp2/02-backoff/chaos.json` | 76,81% / 157 / 1,000 | 0% / — / 1,000 | 85,19% / 203 / 1,000 |
| `max_attempts = 2` · `results/cp2/03-attempts/chaos.json` | 94,20% / 218 / 1,232 | 0% / — / 2,000 | 85,19% / 187 / 1,000 |
| `CircuitBreaker` · `results/cp2/04-breaker/chaos.json` | 94,20% / 219 / 1,232 | 0% / — / 0,203 | 85,19% / 188 / 1,000 |
| `fallback-small`, policy cuối · `results/chaos.json` | 100% / 172 / 1,290 | 100% / 141 / 1,203 | 85,19% / 172 / 1,074 |

Hai hook retry đầu tiên chưa làm đổi số lần gọi vì vẫn chỉ có một lượt gọi mỗi model. Khi cho phép một retry, `errors` tăng từ 53 lên 65 request thành công trên 69, còn `outage` tăng từ 69 lên 138 cuộc gọi provider mà vẫn không có phản hồi thành công. Breaker mở sau năm lần gọi thất bại liên tiếp, chờ hai giây rồi cho một request thăm dò ở trạng thái half-open. Lượt thăm dò thành công đóng breaker, còn thất bại mở lại breaker. Sau khi bật breaker, số cuộc gọi khi `outage` giảm từ 138 xuống 14 trước khi có fallback.

Sau khi thêm `fallback-small`, cả hai kịch bản đạt 69/69 request thành công và amplification dưới 1,6. Model nhỏ phục vụ 7,25% phản hồi thành công ở `errors` và 100% ở `outage`. `fallback_share` cho biết mức độ phụ thuộc vào model dự phòng. Phép đo này ghi nhận độ trễ và tỷ lệ thành công của mock, còn chất lượng câu trả lời sẽ cần đánh giá riêng khi dùng model thật. Các số trên lấy từ các tệp cùng hàng trong bảng.

**B2.** Policy retry `500`, `502`, `503` và `504` vì lỗi xử lý phía provider, lỗi upstream, quá tải và timeout có thể hết ở lần gọi kế tiếp. Mỗi model có tối đa hai lượt gọi, tức một lượt đầu và một retry. Backoff lấy mẫu đều từ 0 đến cửa sổ tăng theo cấp số nhân, bắt đầu ở 50 ms và chặn cửa sổ jitter ở 200 ms. Nếu thực hiện retry có `retry-after`, thời gian chờ tối thiểu bằng giá trị header và jitter được cộng sau đó. Retry `400` gửi lại cùng payload sai, còn retry `401` gửi lại cùng thông tin xác thực. Cả hai kéo dài thời gian phản hồi và tăng tải mà không sửa nguyên nhân. Quyết định với `429` được kiểm chứng ở B3.

**B3.** Chạy thêm một lượt với cấu hình cuối và chỉ bật retry cho `429`. Gateway chờ ít nhất `retry-after` rồi mới retry cùng model. Trong `ratelimit`, lượt này tăng số request thành công từ 69/81 lên 72/81 (85,19% lên 88,89%), nhưng số request vừa thành công vừa đúng ngưỡng giảm từ 69/81 xuống 65/81 (85,19% xuống 80,25%). p95 TTFT tăng từ 172 lên 1.110 ms, vượt ngưỡng 800 ms. Số lần gọi provider tăng từ 87 lên 116 (1,074 lên 1,432 lần/request). Đối chiếu `results/chaos.json` với `results/cp2/05-retry-429/chaos.json`.

Policy cuối bỏ retry cùng model cho `429` để ưu tiên `good_rate` và TTFT. Provider mock trả `retry-after` tối thiểu một giây và dùng chung hạn mức token theo API key cho cả hai model. Gateway cố định vẫn có thể thử fallback một lần sau `429`. Trong lượt đo cuối, các lần thử đó không tạo ra phản hồi fallback thành công ở `ratelimit`. Hook breaker cũng chỉ nhận tín hiệu thành công hoặc thất bại, nên biết có lỗi xảy ra nhưng không phân biệt được lỗi quota với lỗi model.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`: _(điền)_

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau: _(điền)_

**C3.** Token bucket khi có nhiều replica và bản production: _(điền)_

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered: _(điền)_

**D2.** Kiểm Little's law: _(điền)_

**D3.** Số replica cho 60 req/s và giả định: _(điền)_

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule: _(điền)_

**E2.** Runbook cảnh báo page nhanh: _(điền)_

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang): _(điền)_

## Ghi chú dùng AI

CP1 dùng Codex để giải thích SLI/SLO, đối chiếu số liệu và hỗ trợ soạn phần A. Codex tính lại p95 từ log JSONL do người làm lab chạy, so với JSON tổng hợp và đối chiếu mã request với span. Đoạn Python ở mục A2 có thể chạy lại để kiểm chứng độc lập.

CP2 dùng Codex để triển khai policy, chạy lại ba kịch bản sau mỗi thay đổi và soạn phần B. Số đo được đối chiếu với các tệp `chaos.json` trong bảng. Codex cũng kiểm tra giới hạn jitter, thời gian chờ tối thiểu theo `retry-after` và việc breaker chỉ cho một request thăm dò khi có nhiều luồng yêu cầu đồng thời.
