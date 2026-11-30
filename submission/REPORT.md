# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · ECS Fargate · CLI (CloudFormation + AWS CLI) |
| Tên lab và Region | `day16-buitheanh-2a202603546` · `us-east-1` |
| Release, provider và model | `v1` · `gemini` · `gemini-3.1-flash-lite` |
| Image digest | `sha256:3c65659a88ab4111884429e7b5184c22a47ec98be7485a435088946d970b3a22` |

## Deploy và kiểm chứng API

```text
Deployed v1 (sha256:3c65659a88ab4111884429e7b5184c22a47ec98be7485a435088946d970b3a22). Run aws/lab.sh endpoint to get the task URL.
```

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "8058591bd4e7431783f20eb092e984ca", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên AWS bao gồm:\n\n1.  **Lưu trữ hình ảnh (Image):** Đẩy (push) image của chatbot lên **Amazon ECR**.\n2.  **Lập lịch dịch vụ:** Sử dụng **Amazon ECS** để định nghĩa và lập lịch cho dịch vụ chatbot.\n3.  **Cung cấp tài nguyên tính toán:** Sử dụng **AWS Fargate** để chạy container mà không cần quản lý máy chủ.\n4.  **Giám sát:** Cấu hình **Amazon CloudWatch** để thu thập và theo dõi log của chatbot."}
```

Kết quả `DAY16_SMOKE` có `status=ok`, `version=v1`, đúng provider/model, câu trả lời thật từ `/chat` và `request_id`.

## Đối chiếu log

```text
2026-11-30T10:24:58.373000+00:00 ecs/chatbot/ebf8506da75849d3a08eba5cc9aab39a INFO:     chat_ok request_id=8058591bd4e7431783f20eb092e984ca version=v1 latency_ms=4775 tool_calls=1
```

- Dòng `chat_ok` đến từ CloudWatch Logs `/ecs/day16-buitheanh-2a202603546`.
- `request_id` khớp với CP2.
- `version=v1`, `tool_calls=1`, `latency_ms=4775`.

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM user `day16-lab` qua profile `day16-sandbox`, dùng AWS CLI và CloudFormation. Không dùng root.
- **Danh tính runtime:** ECS task execution role `day16-buitheanh-2a202603546-TaskExecutionRole-6KSONfk1DzDF`. Ứng dụng không có task role vì không gọi AWS API.
- **Secret:** Gemini key lưu trong SSM Parameter Store dạng `SecureString` tại `/day16/day16-buitheanh-2a202603546/<owner>/llm-api-key/gemini`. Task definition inject qua trường `secrets` thành biến `LLM_API_KEY` khi container khởi động; key không nằm trong image và không bị ghi ra log.
- **Đường request:** Client (IPv4 công cộng của học viên) → Internet → public IPv4 của ECS task tại thời điểm CP2/CP3 (`32.202.132.23:8080`) trong public subnet `10.16.1.0/24` → security group cho phép TCP 8080 từ `/32` của học viên → container FastAPI/uvicorn → gọi Gemini qua HTTPS 443. Log stdout đi qua driver `awslogs` tới CloudWatch `/ecs/day16-buitheanh-2a202603546`. Task bị thay khi thử L4 nên IP có thể đổi; giá trị trên là IP tại thời điểm CP2/CP3.
- **Ghi chú môi trường:** ISP dùng hai IPv4 egress `14.238.145.227` và `203.205.17.217`; security group được thêm rule `/32` thứ hai để endpoint ổn định. Cả hai rule đều bị xóa khi stack bị xóa.

## Dọn tài nguyên

- Lệnh: `./aws/lab.sh destroy`
- Kết quả: `cleanup_ok lab=day16-buitheanh-2a202603546`
- Đã kiểm tra: CloudFormation stack không còn; ECR repository không còn; SSM parameter dưới `/day16/<lab>/` rỗng; CloudWatch log group rỗng; ECS cluster `INACTIVE`.

## Phần tự chọn hoặc lỗi còn gặp

- **L4 đã thử:** deploy `v2` lúc 10:31 UTC, log có `agent_ready version=v2` và `chat_ok request_id=a90187b8802f466a8c412d577662089e version=v2 latency_ms=4213 tool_calls=1`. Sau đó deploy lại `v1` lúc 10:34 UTC; `/version` trả `v1` và `chat_ok request_id=0f722a8bf43042a99a0a31149ccfeeed version=v1 latency_ms=1784 tool_calls=0`. Image digest của cả `v1` và `v2` là `sha256:3c65659a88ab4111884429e7b5184c22a47ec98be7485a435088946d970b3a22` vì nội dung image không đổi, chỉ khác biến `APP_VERSION` lúc runtime.
- **Lỗi tạm thời:** lần `verify` đầu sau khi quay lui `v1` trả 502; log ghi `chat_failed request_id=db7b9c3eb0ba42b280d15ff6e7ecb056 error_type=GoogleAPIError`. Gọi lại `/chat` sau đó thành công (HTTP 200), nên đây là lỗi tạm thời từ Gemini API, không phải cấu hình lab.
- **Sự cố môi trường:** file `.sh` checkout CRLF gây lỗi `bash\r`; đã chuyển các script sang LF. ISP dùng nhiều IP egress; đã thêm rule `/32` thứ hai cho security group.
