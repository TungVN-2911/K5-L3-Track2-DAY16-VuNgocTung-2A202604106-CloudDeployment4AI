# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS (ECS trên Fargate), Terraform qua `./aws/lab.sh deploy-tf v1` |
| Tên lab và Region | `day16-vungoctung-2a202604106`, `ap-southeast-2` |
| Release, provider và model | `v1`, `openai`, `gpt-4o-mini` |
| Image digest | `sha256:952ad7ad769c47fd9bedd5d5b13555b4c5d9b6d8d85616a5b924ba3c8dde3cb1` |

## Deploy và kiểm chứng API

Kết quả `./aws/lab.sh deploy-tf v1`:

```text
Deployed v1 (sha256:952ad7ad769c47fd9bedd5d5b13555b4c5d9b6d8d85616a5b924ba3c8dde3cb1). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả `./aws/lab.sh verify` (gọi `/healthz`, `/version` và `/chat`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4o-mini", "provider": "openai", "request_id": "8572d47d77b8460ebfd590a4b41fb6e5", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm những bước sau:\n\n- **AWS**: \n  - ECR lưu trữ hình ảnh\n  - ECS lên lịch dịch vụ\n  - Fargate cung cấp tài nguyên tính toán\n  - CloudWatch nhận logs\n\n- **Google Cloud**:\n  - Artifact Registry lưu trữ hình ảnh\n  - Cloud Run phục vụ container\n  - Cloud Logging nhận logs"}
```

## Đối chiếu log

Dòng `chat_ok` từ CloudWatch Logs (`./aws/lab.sh logs`):

```text
2026-11-30T13:11:58.164000+00:00 ecs/chatbot/5a278a4070d2403ea057bf1fcb8032c6 INFO:     chat_ok request_id=8572d47d77b8460ebfd590a4b41fb6e5 version=v1 latency_ms=7276 tool_calls=4
```

- `request_id` khớp với response: `8572d47d77b8460ebfd590a4b41fb6e5`.
- Release: `v1`. `tool_calls`: 4. `latency_ms`: 7276.

## Danh tính, đường request và secret

- **Danh tính deploy:** phiên tạm thời của `aws login`, assumed role `AccountFullAccessRole`. Danh tính này chạy Terraform, push image lên ECR và ghi key vào SSM.
- **Danh tính runtime:** container không có ECS task role. ECS dùng task execution role `day16-vungoctung-2a202604106-execution` để kéo image từ ECR repo của lab, ghi log vào log group của lab và đọc đúng parameter chứa key (`ssm:GetParameters`).
- **Đường request:** máy gọi → HTTP tới public IPv4 của task, cổng 8080 (qua Internet Gateway) → security group chỉ nhận TCP 8080 từ IPv4 `/32` của máy gọi → container. Container gọi OpenAI qua HTTPS 443 outbound.
- **Key:** lưu ở SSM Parameter Store dạng `SecureString`. Khi task khởi động, ECS dùng execution role đọc parameter và inject vào container thành `LLM_API_KEY` qua trường `secrets` của task definition.

## Dọn tài nguyên

Lệnh: `./aws/lab.sh destroy-tf`, tên lab `day16-vungoctung-2a202604106`, Region `ap-southeast-2`.

```text
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-vungoctung-2a202604106
```

Kiểm tra lại bằng AWS CLI sau khi dọn: không còn ECR repository, SSM parameter, log group, VPC của lab, network interface hay IAM role của lab. ECS cluster ở trạng thái `INACTIVE` với 0 task.

## Phần tự chọn hoặc lỗi còn gặp

- Không thực hiện phần L4 `v1 → v2 → v1`.
- Lỗi đã gặp và xử lý: lần deploy đầu dừng ở bước đăng nhập ECR với thông báo `error storing credentials - err: exit status 1, out: The stub received bad data.` Nguyên nhân nhiều khả năng là token ECR dài 4.289 ký tự vượt giới hạn mỗi mục của Windows Credential Manager. Dùng `DOCKER_CONFIG` riêng không có `credsStore` rồi chạy lại `deploy-tf v1` thì thành công.
