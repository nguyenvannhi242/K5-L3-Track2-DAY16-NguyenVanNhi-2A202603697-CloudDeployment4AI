# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyen Van Nhi · 2A202603697 |
| Cloud và cách triển khai | AWS CLI, CloudFormation, Amazon ECR và ECS Fargate |
| Tên lab và Region | `day16-2a202603697` · `ap-southeast-2` |
| Release, provider và model | `v1` · `deepseek` · `deepseek-flash` |
| Image digest | `sha256:086dba62f9d78a193ffa0382403f2789e2c62d070441d6155e7c80910de77116` |

## Chuẩn bị

- Git Bash chạy được AWS CLI v2.42.7, Python 3.12.2 và Docker Engine Linux x86_64. Lệnh `aws sts get-caller-identity` xác nhận profile `day16` đăng nhập vào đúng project AWS.
- Key DeepSeek lấy từ `DEEPSEEK_API_KEY` trong `.env` và truyền cho script qua biến môi trường `LLM_API_KEY`. Lệnh `python3 app/read_key.py .env --settings` in `deepseek deepseek-flash`. Kiểm tra sự có mặt của key thành công.

## Deploy và kiểm chứng API

`bash aws/lab.sh create-secret` tạo secret `day16/day16-2a202603697/llm-api-key/deepseek` trong AWS Secrets Manager tại `ap-southeast-2` trước khi deploy.

`bash aws/lab.sh deploy v1` hoàn tất cập nhật stack. ECS service `chatbot` báo `ACTIVE`, launch type `FARGATE` và 1/1 task đang chạy. Task báo `HEALTHY`.

```text
Successfully created/updated stack - day16-2a202603697
Deployed v1 (sha256:086dba62f9d78a193ffa0382403f2789e2c62d070441d6155e7c80910de77116). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả `bash aws/lab.sh verify` từ `/healthz`, `/version` và `/chat`.

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "deepseek-flash", "provider": "deepseek", "request_id": "0eb4e831cea64eb8bf2c0a326b3abfde", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên cloud:\n\n**AWS (ECR + ECS Fargate)**\n1. Build Docker image cho chatbot.\n2. Push image lên **ECR** (lưu trữ image).\n3. Tạo service trên **ECS** (điều phối service).\n4. Dùng **Fargate** làm compute (không quản lý server).\n5. Gửi log về **CloudWatch**.\n\n**Google Cloud (Artifact Registry + Cloud Run)**\n1. Build Docker image cho chatbot.\n2. Push image lên **Artifact Registry**.\n3. Deploy container lên **Cloud Run** (phục vụ request).\n4. Log tự động về **Cloud Logging**.\n\nĐiểm chung: build image → push lên registry → deploy lên dịch vụ container → thu thập log. Bạn có muốn mình xem thêm phần xử lý secrets không?"}
```

## Đối chiếu log

`bash aws/lab.sh logs` đọc log group `/ecs/day16-2a202603697` trong CloudWatch. Trích sự kiện có cùng `request_id` với phản hồi API.

```text
2026-11-30T19:08:21.038000+00:00 ecs/chatbot/843a1ba02cc342cabf6905c4ecaf8404 INFO:     chat_ok request_id=0eb4e831cea64eb8bf2c0a326b3abfde version=v1 latency_ms=3249 tool_calls=2
```

Log ghi nhận release `v1`, độ trễ `3249 ms` và `2` lượt gọi tool.

## Danh tính, đường request và secret

- AWS CLI dùng profile `day16` với phiên `AccountFullAccessRole` để gọi CloudFormation và đẩy image lên ECR.
- ECS dùng task execution role do CloudFormation tạo để kéo image từ ECR, gửi log lên CloudWatch và đọc secret của lab. ECS nạp key vào biến môi trường `LLM_API_KEY` trong container. Mã chatbot gọi DeepSeek qua HTTPS.
- Request từ máy kiểm thử đi đến IPv4 công cộng của task qua HTTP cổng `8080`. Security group chỉ cho phép kết nối từ IPv4 công cộng `/32` của máy kiểm thử.

## Dọn tài nguyên

Đã lưu và đối chiếu image digest, kết quả `DAY16_SMOKE` và dòng `chat_ok` trước khi chạy `bash aws/lab.sh destroy` cho lab `day16-2a202603697` tại `ap-southeast-2`. Sau khi lệnh hoàn tất, CloudFormation xác nhận stack không còn tồn tại.

```text
cleanup_ok lab=day16-2a202603697
```

Đã chạy `aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"` cho secret DeepSeek của lượt lab. AWS xác nhận secret đã được lên lịch xóa theo cửa sổ khôi phục mặc định.

```json
{
    "DeletionDate": "2026-12-31T02:11:46.271000+07:00"
}
```

## Lỗi gặp trong lượt chạy

Docker Desktop báo `The stub received bad data` khi lưu credential ECR. Lượt deploy tiếp tục trên cùng stack và secret với cấu hình Docker tạm, sau đó xóa cấu hình tạm.
