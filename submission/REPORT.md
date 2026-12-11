# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Nguyễn Cao Minh · MSSV: 2A202604099 · Máy đo: Intel Core i7-13700H (14 lõi, 20 luồng), Windows 11 Home 26H2 (build 26300), Python 3.12.5.

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI độ trễ là p95 TTFT của các request HTTP 200, với mục tiêu ≤ 800 ms. Trong lab, TTFT đo từ lúc gateway bắt đầu xử lý request đến lúc nhận token đầu tiên. TPOT đo thời gian trung bình cho mỗi token sau token đầu, phản ánh tốc độ stream. Tách hai chỉ số giúp xác định độ trễ nằm ở lúc bắt đầu phản hồi hay trong quá trình sinh token. SLI khả dụng là số request HTTP 200 chia cho tổng số request, với mục tiêu ≥ 99% trong 30 ngày. Các ngưỡng trong `submission/slo.json` đã khớp đề bài.

**A2.** Tính lại từ `results/before/baseline.requests.jsonl` bằng cùng quy tắc chọn phần tử p95 của harness:

```python
import json
from pathlib import Path

with Path("results/before/baseline.requests.jsonl").open(encoding="utf-8") as log:
    rows = [json.loads(line) for line in log]
ttft = sorted(row["ttft_ms"] for row in rows
              if row["status"] == 200 and row["ttft_ms"] is not None)
index = min(len(ttft) - 1, int(0.95 * len(ttft)))
print(len(ttft), index, ttft[index])  # 137 130 188.0
```

Mẫu có 137 TTFT hợp lệ. Phần tử tại chỉ số 130 (vị trí thứ 131 khi đếm từ 1) là **188,0 ms**, khớp `results/before/baseline.json`. Cùng lượt đo, TTFT p50/p99 là 140,0/282,0 ms, TPOT p95 là 9,1 ms/token, và cả 137 request đều trả HTTP 200 với TTFT ≤ 800 ms. Do đó `success_rate` và `good_rate` đều bằng 100%, và `meets_slo` là `true` trong mẫu baseline. Đây là mốc đo tải bình thường, không bơm lỗi, để đối chiếu với các phép đo sau.

Ví dụ, request có `correlation_id` `000001-608099f6` trong log có TTFT 172,0 ms và tổng thời gian 453,0 ms. Span `chat main-large` trong `results/before/baseline.spans.jsonl` có cùng mã ở trường `trace_id` và ghi `duration_ms = 453.0`.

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
| `fallback-small`, policy cuối · `results/cp2/final/chaos.json` | 100% / 172 / 1,290 | 100% / 141 / 1,203 | 85,19% / 172 / 1,074 |

Hai hook retry đầu tiên chưa làm đổi số lần gọi vì vẫn chỉ có một lượt gọi mỗi model. Khi cho phép một retry, `errors` tăng từ 53 lên 65 request thành công trên 69, còn `outage` tăng từ 69 lên 138 cuộc gọi provider mà vẫn không có phản hồi thành công. Breaker mở sau năm lần gọi thất bại liên tiếp, chờ hai giây rồi cho một request thăm dò ở trạng thái half-open. Lượt thăm dò thành công đóng breaker, còn thất bại mở lại breaker. Sau khi bật breaker, số cuộc gọi khi `outage` giảm từ 138 xuống 14 trước khi có fallback.

Sau khi thêm `fallback-small`, cả hai kịch bản đạt 69/69 request thành công và amplification dưới 1,6. Model nhỏ phục vụ 7,25% phản hồi thành công ở `errors` và 100% ở `outage`. `fallback_share` cho biết mức độ phụ thuộc vào model dự phòng. Phép đo này ghi nhận độ trễ và tỷ lệ thành công của mock, còn chất lượng câu trả lời sẽ cần đánh giá riêng khi dùng model thật. Các số trên lấy từ các tệp cùng hàng trong bảng.

**B2.** Policy retry `500`, `502`, `503` và `504` vì lỗi xử lý phía provider, lỗi upstream, quá tải và timeout có thể hết ở lần gọi kế tiếp. Mỗi model có tối đa hai lượt gọi, tức một lượt đầu và một retry. Backoff lấy mẫu đều từ 0 đến cửa sổ tăng theo cấp số nhân, bắt đầu ở 50 ms và chặn cửa sổ jitter ở 200 ms. Nếu thực hiện retry có `retry-after`, thời gian chờ tối thiểu bằng giá trị header và jitter được cộng sau đó. Retry `400` gửi lại cùng payload sai, còn retry `401` gửi lại cùng thông tin xác thực. Cả hai kéo dài thời gian phản hồi và tăng tải mà không sửa nguyên nhân. Quyết định với `429` được kiểm chứng ở B3.

**B3.** Chạy thêm một lượt với cấu hình cuối và chỉ bật retry cho `429`. Gateway chờ ít nhất `retry-after` rồi mới retry cùng model. Trong `ratelimit`, lượt này tăng số request thành công từ 69/81 lên 72/81 (85,19% lên 88,89%), nhưng số request vừa thành công vừa đúng ngưỡng giảm từ 69/81 xuống 65/81 (85,19% xuống 80,25%). p95 TTFT tăng từ 172 lên 1.110 ms, vượt ngưỡng 800 ms. Số lần gọi provider tăng từ 87 lên 116 (1,074 lên 1,432 lần/request). Đối chiếu `results/cp2/final/chaos.json` với `results/cp2/05-retry-429/chaos.json`.

Policy cuối bỏ retry cùng model cho `429` để ưu tiên `good_rate` và TTFT. Provider mock trả `retry-after` tối thiểu một giây và dùng chung hạn mức token theo API key cho cả hai model. Gateway cố định vẫn có thể thử fallback một lần sau `429`. Trong lượt đo cuối, các lần thử đó không tạo ra phản hồi fallback thành công ở `ratelimit`. Hook breaker cũng chỉ nhận tín hiệu thành công hoặc thất bại, nên biết có lỗi xảy ra nhưng không phân biệt được lỗi quota với lỗi model.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Trong `results/before/baseline.requests.jsonl`, 137 request dùng `main-large` có tổng thời gian xử lý trung bình 410,7 ms. Dùng thời gian này để xấp xỉ thời gian giữ một trong 6 slot cho công suất khoảng 14,61 req/s. Đặt mỗi tenant ở **8 req/s**, gần nửa công suất và đủ cho mức tải baseline. Khi một tenant dùng hết quota còn tenant kia gửi khoảng 5 req/s, tổng khoảng 13 req/s. `burst = 10` cho phép dùng ngay 10 token nếu bucket đầy, tương đương 1,25 giây tiền nạp ở tốc độ 8 req/s. Khi nhiều tenant cùng dùng burst hoặc quota, `max_inflight = 12` giới hạn số request gateway đang xử lý, xấp xỉ hai lượt của 6 slot.

**C2.** Chạy `fairness` với `shop` ở mức 5 req/s và `noisy` ở mức 30 req/s. Các số lấy từ `results/before/fairness.json` và `results/cp34/measurement/fairness.json`.

| Tenant | Thành công trước → sau | `good_rate` trước → sau | p95 TTFT trước → sau |
|---|---:|---:|---:|
| `shop` | 91,67% → 97,22% | 11,11% → **97,22%** | 9.953 → 359 ms |
| `noisy` | 86,89% → 28,20% | 5,57% → **28,20%** | 9.937 → 406 ms |

Số request đúng hạn tăng từ 4 lên 35 cho `shop` và từ 17 lên 86 cho `noisy`. Log `results/cp34/measurement/fairness.requests.jsonl` ghi 216 request `noisy` nhận `429` từ bucket. Khi nhiều request cùng đến và số request đang xử lý đã chạm ngưỡng, gateway trả `503` ngay (3 request `noisy`, 1 request `shop`). Request bị từ chối vẫn tính vào mẫu số của `good_rate`. Trả lỗi sớm chặn việc thêm công việc vào hàng đợi chung, giữ thời gian đáp ứng cho các request đã được nhận.

**C3.** Ba replica có bucket riêng thì cùng một tenant có thể được tổng cộng 24 req/s và burst 30 nếu gửi qua cả ba. Bản production cần một bucket dùng chung theo tenant, ví dụ Redis với Lua để đọc, nạp và trừ token trong một thao tác nguyên tử. Với LLM, quyết định cấp phát cần tính số token đầu vào và dự trữ ngân sách đầu ra, rồi đối soát với lượng token thực sinh. Như vậy request có prompt dài hoặc yêu cầu output dài tiêu tốn quota tương ứng.

## Phần D: Capacity, đầu gối, Little's law

**D1.** Tải Poisson open-loop đến theo lịch riêng, kể cả khi gateway và provider đang xử lý chậm. Bảng lấy từ `results/before/ramp.csv` và `results/cp34/measurement/ramp.csv`.

| Tải danh nghĩa (req/s) | Goodput starter (req/s) | Goodput sau CP4 (req/s) | p95 TTFT starter → sau CP4 (ms) |
|---:|---:|---:|---:|
| 4 | 3,50 | 3,50 | 157 → 157 |
| 8 | 6,33 | 6,33 | 219 → 219 |
| 12 | 11,83 | 11,83 | 406 → 406 |
| 16 | 14,67 | 16,00 | 922 → 515 |
| 20 | 6,50 | 16,33 | 1.719 → 500 |
| 24 | 6,00 | 16,00 | 3.438 → 531 |
| 28 | 3,00 | 16,33 | 5.406 → 546 |

Cả hai bản có bậc đầu tiên dưới SLO tại **16 req/s** theo `first_step_below_slo_rps` trong hai tệp `ramp_meta.json`. Harness đánh dấu bậc đầu tiên có `good_rate < 99%`. Tại 16 req/s, starter vẫn trả HTTP 200 cho mọi request nhưng p95 TTFT đã lên 922 ms. Policy sau CP4 giữ p95 TTFT ở 515 ms, còn 9/105 request bị từ chối nên `good_rate` là 91,43%. Bậc cao nhất đạt mục tiêu ở cả hai bản là 12 req/s. Policy cải thiện cách hệ thống xử lý quá tải: tại 28 req/s, goodput là **16,33 req/s**, bằng **100%** mức đỉnh đo được, vượt yêu cầu 80%.

**D2.** Theo định luật Little, `L = λ × W`. Khi 6 slot đều bận, `λ ≈ 6 / W`. Lấy trung bình trường `total_ms` của 137 request HTTP 200 dùng `main-large` trong `results/before/baseline.requests.jsonl` cho `W ≈ 0,4107 s`, suy ra **14,61 req/s**. Đây là xấp xỉ thời gian giữ slot vì log đo cả thời gian gateway và chờ slot. Đỉnh starter là 14,67 req/s, còn đỉnh sau CP4 là 16,33 req/s, cao hơn xấp xỉ 11,8%. Harness đếm cả các request đến trong mỗi bậc 6 giây và hoàn tất sau khi ngừng gửi rồi chia cho 6 giây. Kết quả phản ánh phép đo ngắn và dao động Poisson. Để tính số replica đạt SLO, dùng bậc cao nhất đã đo đạt mục tiêu.

**D3.** Bậc 12 req/s sau CP4 đạt `good_rate = 100%` với p95 TTFT 406 ms (`results/cp34/measurement/ramp.csv`). Tính theo tải danh nghĩa, cần ít nhất **5 replica provider và 5 replica gateway** khi triển khai theo cặp, vì `ceil(60 / 12) = 5`. Để vận hành dưới mức đã kiểm chứng khi lưu lượng dao động, chọn **6 cặp** để mỗi cặp nhận khoảng 10 req/s. Ước tính giả định chia tải đều, mỗi provider có 6 slot độc lập, prompt và số token đầu ra tương tự bài đo, tổng quota đủ cho toàn cụm, và hạ tầng không có nút thắt chung. Lab đo công suất của cả cặp gateway–provider, nên số gateway ở đây dựa trên triển khai theo cặp.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Burn rate bằng tỷ lệ lỗi quan sát chia cho tỷ lệ lỗi cho phép (1%). Với lưu lượng đều và burn rate duy trì tại ngưỡng, tỷ lệ budget bị tiêu trong cửa sổ dài bằng `burn_rate × số phút cửa sổ dài / 43.200`. Rule chỉ bắn khi burn rate **vượt ngưỡng ở cả hai cửa sổ**. Cửa sổ dài lọc các đợt lỗi ngắn. Cửa sổ ngắn xác nhận lỗi còn tiếp diễn và giúp cảnh báo tắt sớm khi hệ thống hồi phục.

| Rule | Dài / ngắn | Ngưỡng | Budget ở ngưỡng | Kết quả replay |
|---|---:|---:|---:|---|
| `page-fast` | 60 / 5 phút | 14,4× | 2% | Page `fast_burn` sau 34 phút |
| `page-slow` | 360 / 30 phút | 6× | 5% | Page `slow_burn` sau 273 phút |
| `ticket-chronic` | 4.320 / 360 phút | 1× | 10% | Ticket `chronic` sau 2.200 phút, không page |

`blip` không phát cảnh báo và `noise_pages = 0`. Các tỷ lệ ở cột budget là phép quy đổi theo ngưỡng. Chi phí thực tế của từng sự cố trong replay được tính theo số request và thay đổi theo lưu lượng ngày đêm. Nguồn số đo là `results/alerts.json`.

**E2. Runbook cho `page-fast`.**

1. **Xác nhận sự cố.** On-call nhận page, ghi thời điểm và mở kênh incident. Trên dashboard, kiểm burn rate 5 phút và 60 phút, lượng request, tỷ lệ HTTP 200, p95 TTFT, TPOT và tỷ lệ dùng fallback. Tách theo tenant, model và mã lỗi để xác định phạm vi.
2. **Khoanh vùng.** Lọc log theo `status`, `reason`, `tenant`, `model`, `attempts` và `fallback`. Xem `ttft_ms`, `total_ms` và `output_tokens` để phân biệt chờ token đầu với decode chậm. Nối `correlation_id` với `trace_id`. Đối chiếu `provider_503` hoặc `breaker_open` với lỗi upstream. Đối chiếu `tenant_rate_limit` hoặc `shed` với lưu lượng tenant và in-flight.
3. **Giảm thiểu theo tín hiệu.** Nếu lỗi tập trung ở model chính, xác nhận model nhỏ còn khỏe và bảo đảm fallback hoạt động. Chuyển thêm lưu lượng sang model nhỏ qua cấu hình triển khai nếu lỗi tiếp diễn, đồng thời theo dõi `fallback_share` và tải của model nhỏ. Nếu tải dồn từ một tenant, siết bucket của tenant đó và giữ shedding để bảo vệ hàng đợi. Nếu thời điểm lỗi trùng với thay đổi gần nhất, đối chiếu và rollback thay đổi liên quan. Kiểm lại burn rate, TTFT và lưu lượng sau mỗi bước.
4. **Escalate và đóng.** Gọi đội provider nếu lỗi upstream tiếp diễn sau 10 phút giảm thiểu hoặc ngay khi cả hai model lỗi. Gọi đội platform nếu backlog hoặc saturation của gateway vẫn tăng. Đóng incident khi page đã tắt, tỷ lệ lỗi dưới 1% và p95 TTFT ≤ 800 ms trong 30 phút liên tiếp. Ghi budget đã tiêu, kiểm thử trước khi chuyển dần lại model chính và giao người theo dõi.

**E3. Postmortem `fast_burn` — replay mô phỏng.** Trong một giờ, kịch bản tiêm tỷ lệ lỗi 25%. Lỗi vượt nền tiêu **4,66% ngân sách lỗi 30 ngày**. Ở phút mô phỏng **7.800** lỗi bắt đầu, **7.834** page xuất hiện và **7.860** giai đoạn tiêm lỗi kết thúc. Các mốc và tác động lấy từ `results/alerts.json`.

- **Nguyên nhân giả định.** Model chính mất công suất, phát sinh hàng đợi và trả `503` kéo dài. Replay chỉ mô phỏng tỷ lệ lỗi. Giả thuyết này cần đối chiếu bằng số slot bận, mã lỗi provider, số retry và tình trạng fallback trong môi trường thật.
- **Điều làm tốt.** Cặp cửa sổ đã page trong thời gian sự cố và bỏ qua đợt nhiễu `blip`.
- **Điều cần cải thiện.** Có 34 phút từ lúc lỗi bắt đầu đến lúc page. Cần nhìn thấy dấu hiệu mất công suất và kiểm tra khả năng chuyển tải trước khi mức lỗi kéo dài đủ lâu để tiêu nhiều budget.
- **Hành động.** Đội gateway bổ sung dashboard `503`, `attempts`, `fallback_share` theo model và chạy lại kịch bản mất model chính trong vòng một tuần. Đội provider bổ sung kiểm tra công suất fallback, ghi giới hạn an toàn và diễn tập chuyển tải trong vòng hai tuần.

## Chạy thử thủ công

Khởi động stack bằng `python lab.py serve` và gửi request qua HTTP tới gateway trên cổng 8025.

| Request | Kết quả quan sát |
|---|---|
| `GET /readyz` | HTTP 200, `{"ready": true}` |
| `POST /chat` với tenant `shop` và `{"max_tokens": 16}` | HTTP 200, model `main-large`, 16 token đầu ra, 1 lượt gọi provider, TTFT 156 ms |

## Vòng kiểm tra cuối

Ở lần đầu chạy toàn bộ lab với giới hạn từ CP3 (8 req/s, burst 10), baseline có 15/137 request nhận `429` dù provider khỏe. Kết quả được giữ ở `results/cp34/limits-8-10/baseline.json`. Vì tải Poisson có thể gửi dồn nhiều request hơn tốc độ danh nghĩa trong một khoảng ngắn, policy cuối dùng **9 req/s và burst 16** mỗi tenant. Tốc độ mới có thêm 12,5% so với tải baseline 8 req/s và bucket chứa xấp xỉ 1,8 giây tiền nạp. Ngưỡng in-flight 12 vẫn bảo vệ hàng đợi chung. Các tệp ở gốc `results/` ghi lượt chạy với policy cuối. Các thư mục con lưu bằng chứng của từng checkpoint.

- `results/baseline.json`: 137/137 thành công, p95 TTFT 203 ms, đạt SLO trong mẫu.
- `results/chaos.json`: `errors` và `outage` đều thành công 100%, amplification lần lượt 1,290 và 1,203.
- `results/fairness.json`: `shop.good_rate` là 91,67% (33/36), đạt ngưỡng 90%. `noisy.good_rate` là 31,80%. Burst lớn hơn giúp baseline hấp thụ lưu lượng dồn cục. Trong thử nghiệm có tenant ồn, tỷ lệ đúng hạn của `shop` giảm từ 97,22% ở CP3 xuống 91,67% ở lượt cuối.
- `results/ramp.csv` và `results/ramp_meta.json`: bậc đầu dưới SLO vẫn là 16 req/s. Ở 28 req/s, goodput là 16,17 req/s, bằng mức đỉnh của lượt chạy, với p95 TTFT 547 ms.

## Ghi chú dùng AI

CP1 dùng Codex để giải thích SLI/SLO, đối chiếu số liệu và hỗ trợ soạn phần A. Codex tính lại p95 từ log JSONL do người làm lab chạy, so với JSON tổng hợp và đối chiếu mã request với span. Đoạn Python ở mục A2 có thể chạy lại để kiểm chứng độc lập.

CP2 dùng Codex để triển khai policy, chạy lại ba kịch bản sau mỗi thay đổi và soạn phần B. Số đo được đối chiếu với các tệp `chaos.json` trong bảng. Codex cũng kiểm tra giới hạn jitter, thời gian chờ tối thiểu theo `retry-after` và việc breaker chỉ cho một request thăm dò khi có nhiều luồng yêu cầu đồng thời.

CP3–CP4 dùng Codex để triển khai token bucket, load shedding, chạy lại fairness và ramp, và soạn các mục C–D. Các tỷ lệ được đối chiếu từ JSON, CSV và log JSONL. Kiểm tra riêng xác nhận bucket nạp token lẻ, tôn trọng burst khi nhiều luồng gọi đồng thời và gateway từ chối khi chạm ngưỡng in-flight. Lượt thử lại CP2 với policy sau CP4 trong `results/cp34/chaos/chaos.json` vẫn đạt các ngưỡng `errors` và `outage`.

CP5 dùng Codex để triển khai luật cảnh báo, soạn runbook và postmortem, rồi hiệu chỉnh bucket sau khi đo lại baseline. Các mốc cảnh báo và tác động được đối chiếu trong `results/alerts.json`. Hai endpoint được kiểm tra trực tiếp qua HTTP trên gateway do `lab.py serve` khởi động.
