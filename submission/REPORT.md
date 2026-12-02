# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Trương Thị Thu Hà · 2A202603780 |
| Cloud và cách triển khai | AWS · Terraform (`./aws/lab.sh deploy-tf v1`) |
| Tên lab và Region | `day16-2a202603780-tf` · `ap-southeast-2` |
| Release, provider và model | `v1` · `gemini` · `gemini-3.1-flash-lite` |
| Image digest | `sha256:25332c1f361c84eefa13b438c65279b3bbc9034e294a411d3c6d846103d953d3` |

## Deploy và kiểm chứng API

Dòng xác nhận deploy và trạng thái ECS service (`aws ecs describe-services`):

```text
Deployed v1 (sha256:25332c1f361c84eefa13b438c65279b3bbc9034e294a411d3c6d846103d953d3). Run aws/lab.sh endpoint to get the task URL.
chatbot	ACTIVE	1	FARGATE
```

Kết quả `./aws/lab.sh verify` (health `/healthz` -> `/version` -> `/chat`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "96e32ee4ef2d440b89d24ec62f171fe0", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud bao gồm các bước chính sau:\n\n1.  **Lưu trữ Image:** Đẩy Docker image của chatbot lên kho lưu trữ (AWS ECR hoặc Google Artifact Registry).\n2.  **Triển khai (Deployment):**\n    *   Với **AWS**: Sử dụng Amazon ECS kết hợp với Fargate để quản lý và chạy container.\n    *   Với **GCP**: Sử dụng Cloud Run để phục vụ container.\n3.  **Giám sát:** Cấu hình để đẩy log về hệ thống giám sát (AWS CloudWatch hoặc Google Cloud Logging).\n4.  **Quản lý bí mật:** Các thông tin nhạy cảm (API keys, database credentials) cần được quản lý thông qua dịch vụ lưu trữ bí mật của cloud (AWS Secrets Manager hoặc Google Secret Manager) thay vì để trực tiếp trong code."}
```

## Đối chiếu log

Dòng `chat_ok` lấy từ CloudWatch (`./aws/lab.sh logs`), cùng `request_id` `96e32ee4ef2d440b89d24ec62f171fe0` với response ở trên:

```text
2026-12-02T04:41:53.854000+00:00 ecs/chatbot/7a4c72934a2047c1b2350960c0db1088 INFO:     chat_ok request_id=96e32ee4ef2d440b89d24ec62f171fe0 version=v1 latency_ms=3119 tool_calls=2
```

Release: `v1`. Tool calls: `2`.

## Danh tính, đường request và secret

- Danh tính triển khai (deployer): IAM user `day16-2a202603780` trong AWS account của tôi (profile `day16`, quyền AdministratorAccess). Danh tính này chạy Terraform và AWS CLI để tạo VPC, ECR, ECS, IAM role, CloudWatch, push image và tạo secret.
- Danh tính vận hành: ECS task execution role `day16-2a202603780-tf-execution`. Role này chỉ được kéo image từ đúng ECR repo `day16-2a202603780-tf`, ghi log vào log group `/ecs/day16-2a202603780-tf` và đọc đúng một ARN secret của tôi. Không có task role riêng vì chatbot chỉ gọi LLM qua internet, không gọi dịch vụ AWS nào khác.
- Key: key nằm trong `.env` trên máy tôi -> lệnh `create-secret` lưu vào AWS Secrets Manager thành secret `day16/day16-2a202603780-tf/llm-api-key/gemini` do tôi tự tạo. Khi task khởi động, ECS dùng execution role đọc secret theo ARN (trường `secrets` của task definition) và đưa vào container dưới biến `LLM_API_KEY`. Key không nằm trong image và không in ra log.
- Đường request: máy tôi (`smoke.py`) -> internet -> IP công khai của task Fargate, cổng 8080 (security group chỉ nhận IPv4 `/32` của tôi) -> container FastAPI -> agent (gọi tool `lookup_lab_topic`) -> HTTPS ra Internet Gateway tới Gemini API -> trả lời về máy. Container ghi `chat_ok` ra stdout -> driver `awslogs` -> CloudWatch Logs.

## Dọn tài nguyên

Lệnh: `./aws/lab.sh destroy-tf`, tên lab `day16-2a202603780-tf`.

```text
cleanup_ok lab=day16-2a202603780-tf
```

Xoá secret đã tự tạo: `aws secretsmanager delete-secret --region ap-southeast-2 --secret-id <ARN secret>`

```text
"Name": "day16/day16-2a202603780-tf/llm-api-key/gemini",
"DeletionDate": "2027-01-01T11:43:43.790000+07:00"
```

## Phần tự chọn hoặc lỗi còn gặp

Không chạy phần tự chọn L4 (v1 -> v2 -> v1).

Lỗi đã gặp và cách xử lý:
- Account của tôi nằm trong một AWS Organization có SCP chặn Secrets Manager ở `us-east-1` (thông báo `explicit deny in a service control policy`). Tôi thử từng Region bằng `aws secretsmanager list-secrets`, thấy `ap-southeast-2` được phép, nên chạy toàn bộ lab (deploy, verify, log, dọn) ở `ap-southeast-2`.
- AWS CLI cài qua Homebrew bị lỗi thư viện Python (`pyexpat ... Symbol not found`), tôi đã gỡ và cài lại bằng bộ cài chính thức `AWSCLIV2.pkg`.
- Lượt chạy đầu tiên deploy thành công nhưng mạng của tôi bị chập chờn nên `verify` không kết nối được và bước dọn tự động bị gián đoạn (`Could not connect to the endpoint URL`). Tôi chạy lại cùng `LAB_NAME`, Region và state; lượt chạy lại dùng lại image digest đã push, verify thành công và dọn sạch tài nguyên.
