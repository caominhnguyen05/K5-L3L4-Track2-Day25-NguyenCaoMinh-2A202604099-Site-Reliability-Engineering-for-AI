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

**B1.** Bảng trước/sau theo từng hook:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | _(điền)_ | _(điền)_ | _(điền)_ |
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

**B2.** Status được retry và lý do: _(điền)_

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`: _(điền)_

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
