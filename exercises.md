# Phiếu Phản Ánh — K4 Ngày 12

> **Bài làm cá nhân.** Trả lời bằng lời của chính bạn, dựa trên những gì bạn
> quan sát được khi chạy code — không sao chép đáp án của người khác.
>
> Cách trả lời: thay dòng placeholder bằng câu trả lời của bạn.
> `grade.py` đếm số câu đã trả lời (15 điểm).
>
> Họ và tên: Trương Công Cường  Mã học viên: 2A202601584

---

### Câu 1 — Fail fast (CP1)

Trong `Settings`, `api_token` không có giá trị mặc định nên app chết ngay khi
khởi động nếu thiếu biến môi trường. Hãy mô tả một tình huống cụ thể mà việc
"chết sớm" này cứu bạn, so với việc để mặc định `"changeme"`.

> Khi deploy lên Render mà quên set `API_TOKEN`, app chết ngay lúc khởi động với lỗi ValidationError. Tôi biết ngay thiếu biến môi trường. Nếu để mặc định `"changeme"`, service vẫn chạy, `/healthz` xanh, nhưng bất kỳ ai đoán được token mặc định (hoặc đọc code) đều gọi `/chat` được và tiêu ngân sách LLM/rate limit của tôi mà tôi chỉ phát hiện khi hóa đơn bất thường hoặc log đầy request lạ.

---

### Câu 2 — Log cho máy đọc (CP1)

Chạy service và gọi `/chat` vài lần. Dán một dòng log JSON bạn thu được, rồi
nêu **hai** việc bạn làm được với dòng log đó mà `print("đã trả lời xong")`
không làm được.

> Một dòng log thật:
> `{"event":"chat_completed","client_id":"sv01","prompt_tokens":42,"completion_tokens":85,"usd_cost":0.00012,"level":"INFO","service":"day12-chat-service"}`
>
> Hai việc làm được mà `print("đã trả lời xong")` không làm được:
> 1. Lọc/aggregate theo field (ví dụ tổng `usd_cost` theo `client_id` trong ngày).
> 2. Đưa vào hệ thống log/monitor (Datadog, CloudWatch…) vì mỗi dòng là JSON một dòng, máy parse ổn định.

---

### Câu 3 — Kích thước image (CP2)

Build cả hai phiên bản và ghi lại số đo thật:

```bash
docker build -f Dockerfile.single-stage -t chat:single .
docker build -t chat:multi .
docker images | grep chat
```

| Bản | Dung lượng |
|-----|-----------|
| 1 stage (python:3.11 đầy đủ) | 1.19 GB |
| Multi-stage (python:3.11-slim) | 209 MB |

Giải thích: phần dung lượng chênh lệch đó là những gì?

> Chênh lệch chủ yếu đến từ base image đầy đủ (compiler, header, công cụ build, thư viện hệ thống không cần lúc chạy) còn nằm trong image 1 stage. Multi-stage chỉ copy kết quả `pip install` sang stage runtime `slim`, nên image cuối không mang theo toolchain build — deploy nhanh hơn và bề mặt tấn công nhỏ hơn.

---

### Câu 4 — Thứ tự lệnh trong Dockerfile (CP2)

Sửa một ký tự trong `app/main.py` rồi build lại. Với Dockerfile của bạn, những
layer nào được dùng lại từ cache, layer nào phải chạy lại? Nếu bạn đặt
`COPY . .` lên trước `RUN pip install` thì kết quả khác thế nào?

> Với Dockerfile hiện tại: các layer `FROM`, `COPY requirements.txt`, `RUN pip install` vẫn lấy từ cache vì `requirements.txt` không đổi. Chỉ các layer sau `COPY app/` phải chạy lại.
>
> Nếu `COPY . .` đứng trước `pip install`, mỗi lần sửa một ký tự trong `main.py` cũng làm invalidate layer copy → Docker cài lại toàn bộ dependency, build chậm hơn rất nhiều dù thư viện không đổi.

---

### Câu 5 — Vì sao không chạy bằng root (CP2)

Container mặc định chạy bằng root. Mô tả chuỗi sự kiện dẫn từ "một lỗ hổng
trong code Python của bạn" tới "kẻ tấn công có quyền cao trên máy host", và
lệnh `USER` cắt đứt chuỗi đó ở chỗ nào.

> Chuỗi sự kiện: lỗ hổng trong app (ví dụ RCE qua input) → attacker chạy lệnh trong container với quyền root → nếu có lỗ hổng escape/container breakout hoặc mount volume nhạy cảm, họ đã là root nên dễ chiếm thêm quyền trên host.
>
> `USER appuser` cắt chuỗi ngay sau khi chiếm được shell trong container: process không còn là root, nên nhiều đường leo thang/ghi đè file hệ thống trong container bị chặn hoặc khó hơn nhiều.

---

### Câu 6 — Bearer token (CP3)

Vì sao 401 phải kèm header `WWW-Authenticate: Bearer`? Và vì sao ta trả **cùng
một** thông báo lỗi cho cả ba trường hợp (thiếu header, sai scheme, sai token)
thay vì nói rõ sai ở đâu cho người dùng dễ sửa?

> `WWW-Authenticate: Bearer` là chuẩn HTTP cho 401 — nói cho client biết phải xác thực kiểu Bearer (thư viện/HTTP client hiểu và xử lý đúng).
>
> Trả cùng một message vì nếu phân biệt "sai scheme" / "thiếu token" / "token sai", kẻ dò sẽ biết mình đang tiến gần đúng token (information leak). Fail-closed với một thông báo chung an toàn hơn.

---

### Câu 7 — Token bucket (CP3)

Với `capacity=10`, `refill_per_minute=10`: một client im lặng 10 phút rồi gửi
liên tiếp. Nó gửi được bao nhiêu request trước khi bị 429? Nếu bỏ đoạn
`min(capacity, ...)` trong `available()` thì con số đó thành bao nhiêu, và tại sao?

> Im lặng 10 phút rồi bắn liên tiếp: gửi được **10** request rồi 429, vì xô chỉ chứa tối đa `capacity=10` dù đã chờ lâu.
>
> Bỏ `min(capacity, ...)` thì sau 10 phút xô “tích” khoảng 100 token (10/phút × 10 phút) → gửi được ~100 request trước khi 429. Đó là lý do phải cap theo capacity: im lặng không được phép tích burst vô hạn.

---

### Câu 8 — Ngân sách theo ngày (CP3)

So sánh hạn mức $30/tháng với hạn mức $1/ngày cho cùng một client. Giả sử có sự
cố khiến một client gọi liên tục từ 2h sáng. Với mỗi cách, thiệt hại tối đa là
bao nhiêu và service tự hồi phục khi nào?

> -$30/tháng: sự cố từ 2h sáng có thể đốt gần hết **$30** trong vài giờ; phải chờ sang tháng (hoặc can thiệp tay) mới có hạn mức mới.
> -$1/ngày: thiệt hại tối đa khoảng **$1** trong ngày đó; sang ngày UTC mới key `spend:...:YYYY-MM-DD` đổi → hạn mức tự về lại mà không cần restart.

---

### Câu 9 — /healthz khác /readyz (CP4)

Nếu gộp hai endpoint làm một và cho nó kiểm tra Redis, chuyện gì xảy ra với cụm
3 container khi Redis mất kết nối 30 giây? Trả lời theo đúng thứ tự sự kiện.

> 1. Redis mất kết nối → cả 3 instance đều fail health check (vì probe chung có gọi Redis).
> 2. Orchestrator coi cả 3 “unhealthy” và restart đồng loạt.
> 3. Trong lúc restart, không còn instance nào phục vụ → outage toàn cụm dù app process vẫn sống được.
> 4. Redis về lại rồi container mới kịp healthy — sự cố Redis 30 giây bị phóng đại thành downtime dài hơn.
>
> Tách `/healthz` (không phụ thuộc Redis) và `/readyz` (có kiểm tra Redis) tránh restart cả cụm chỉ vì dependency tạm lỗi.

---

### Câu 10 — Deploy thật (CP5)

Ghi lại **một** lỗi bạn gặp khi deploy lên cloud (build fail, health check
timeout, sai REDIS_URL, app không đọc `$PORT`...): thông báo lỗi là gì, bạn
tìm ra nguyên nhân bằng cách nào, và sửa ra sao?

> Lỗi: `GET /readyz` trả `{"status":"not ready","redis":false}` (và trước đó còn gặp `Field required` vì thiếu `API_TOKEN`).
>
> Cách tìm: so sánh `/healthz` (200) với `/readyz` (503) → app sống nhưng không ping được Redis; kiểm tra Environment trên Render thấy `REDIS_URL` đang đứng kiểu `localhost` copy từ `.env` local.
>
> Cách sửa: tạo Render Key Value, gán `REDIS_URL` bằng Internal URL (`redis://red-...:6379`), set `API_TOKEN` trên dashboard, redeploy — `/readyz` trả 200 `{"status":"ready","redis":true}`.
