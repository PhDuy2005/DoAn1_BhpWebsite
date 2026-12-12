# Docker run guide

**English** · [Tiếng Việt](#tiếng-việt)

## Isolated local startup

From the integration repository root, check out the [pinned submodules](README.md#quick-start). Copy `.env.example` to `.env` and replace `JWT_SECRET`, `MANAGEMENT_DB_ROOT_PASSWORD` and `EXAM_DB_ROOT_PASSWORD`. Generate the JWT secret with `openssl rand -base64 64`. Leave SMTP credentials and `GEMINI_API_KEY` empty for this smoke run.

Bind every published port to localhost by setting these entries in `.env`. Use unused ports if any collide, and update the frontend API URLs and allowed origins to match.

```dotenv
MANAGEMENT_DB_HOST_PORT=127.0.0.1:3307
EXAM_DB_HOST_PORT=127.0.0.1:3308
MANAGEMENT_SERVICE_HOST_PORT=127.0.0.1:8081
MANAGEMENT_GRPC_HOST_PORT=127.0.0.1:9092
EXAM_SERVICE_HOST_PORT=127.0.0.1:8080
SCORING_SERVICE_HOST_PORT=127.0.0.1:50051
API_GATEWAY_HOST_PORT=127.0.0.1:8084
FRONTEND_HOST_PORT=127.0.0.1:3000
MANAGEMENT_ACTUATOR_EXPOSURE=health,info
MANAGEMENT_LOG_LEVEL=INFO
MANAGEMENT_JPA_SHOW_SQL=false
MANAGEMENT_INIT_EMPLOYEE_RA_ENABLED=false
```

The default Compose file mounts SQL dumps with application records. For an isolated run, create `empty-init.sql` at the repository root containing only a SQL comment, such as `-- Empty for local smoke test`. Create `local-smoke.yml` alongside it to replace the two dump mounts. Keep these local files out of commits.

```yaml
services:
  management-db:
    volumes:
      - ./empty-init.sql:/docker-entrypoint-initdb.d/da1.sql:ro
  exam-db:
    volumes:
      - ./empty-init.sql:/docker-entrypoint-initdb.d/exam_service.sql:ro
```

```bash
docker compose -p bhp-local -f docker-compose.yml -f local-smoke.yml config --quiet
docker compose -p bhp-local -f docker-compose.yml -f local-smoke.yml up --build -d
docker compose -p bhp-local -f docker-compose.yml -f local-smoke.yml ps
```

Use a fresh project name if its MySQL volumes already exist. MySQL only runs the init scripts when initializing an empty volume. Both container databases listen on `3306`. Exam and Scoring share `exam-storage` at `/data/exam-service`.

## Readiness and demo

Check that both MySQL containers are healthy in Compose. The application containers can be running before their services accept requests. Check the following URLs at the configured ports:

- [Frontend](http://localhost:3000/)
- [Gateway health](http://localhost:8084/actuator/health)
- [Exam API health through Gateway](http://localhost:8084/api/v1/health)
- [Management health](http://localhost:8081/actuator/health)
- [Gateway Swagger UI](http://localhost:8084/swagger-ui.html) for both published OpenAPI documents

Scoring runs a gRPC server on port `50051` in Compose. Use an authenticated OMR job with an approved test PDF to verify the integrated gRPC and storage path. A successful HTTP readiness check covers only its own endpoint.

There is no verified public demo account for the isolated databases. With approved synthetic staff and student accounts, use the frontend to review a timetable, create and publish an exam, submit a student attempt, and upload a synthetic OMR sheet for a matching paper code. The [main workflow descriptions](README.md#key-workflows) explain the service boundaries.

## Troubleshooting

- Missing Dockerfiles or contracts: run `git submodule update --init --recursive` from the integration root and check the output of `git submodule status --recursive`.
- Port collision: change the corresponding host port, update the two `VITE_APP_API_URL_*` variables if the Gateway port changed, and rebuild the frontend. If the frontend port changed, update `APP_CORS_ALLOWED_ORIGINS`.
- Service still initializing or dependency download fails: inspect the relevant logs. A clean build needs access to dependency registries.
- OMR upload rejected: compare multipart limits across the Gateway and Exam, including request overhead. For a job with page failures, inspect its status and page results.

```bash
docker compose -p bhp-local -f docker-compose.yml -f local-smoke.yml logs --tail=100 api-gateway management-service exam-service scoring-service
docker compose -p bhp-local -f docker-compose.yml -f local-smoke.yml down
```

`down` preserves the MySQL and exam-storage volumes. To reset without deleting existing data, use a new project name on free ports. Adding `-v` deletes the named volumes for the selected project and permanently removes its local database and stored exam files.

## Tiếng Việt

### Khởi chạy cục bộ cô lập

Tại thư mục gốc, checkout [các submodule được ghim](README.vi.md#khởi-chạy-nhanh). Sao chép `.env.example` thành `.env`. Thay `JWT_SECRET`, `MANAGEMENT_DB_ROOT_PASSWORD` và `EXAM_DB_ROOT_PASSWORD`. Sinh JWT secret bằng `openssl rand -base64 64`. Để trống thông tin SMTP và `GEMINI_API_KEY` khi chạy kiểm tra.

Dùng [bảng cấu hình ở trên](#isolated-local-startup) để bind các cổng công bố về localhost, thu hẹp phạm vi Actuator, giảm log và tắt khởi tạo dữ liệu nhân sự từ workbook. Nếu trùng cổng, đổi cổng host và cập nhật URL API frontend cùng CORS tương ứng.

Compose mặc định mount SQL dump có bản ghi ứng dụng. Tạo `empty-init.sql` chỉ chứa một chú thích SQL, ví dụ `-- Empty for local smoke test`, và `local-smoke.yml` theo ví dụ phía trên để thay hai mount dump. Giữ các tệp cục bộ ngoài commit. Chạy lần lượt `config --quiet`, `up --build -d` và `ps` với cùng project name và hai tệp Compose như ví dụ.

Dùng project name mới nếu đã có volume MySQL cũ. MySQL chỉ chạy script khởi tạo với volume rỗng. Hai DB dùng cổng `3306` trong container. Exam và Scoring cùng dùng `exam-storage` tại `/data/exam-service`.

### Kiểm tra dịch vụ và demo

Kiểm tra hai container MySQL ở trạng thái healthy. Container ứng dụng có thể ở trạng thái running trước khi nhận được request. Mở [frontend](http://localhost:3000/), [health Gateway](http://localhost:8084/actuator/health), [health Exam qua Gateway](http://localhost:8084/api/v1/health), [health Management](http://localhost:8081/actuator/health) và [Swagger UI](http://localhost:8084/swagger-ui.html). Swagger UI cung cấp hai tài liệu OpenAPI.

Scoring chạy gRPC trên cổng `50051` trong Compose. Kiểm chứng gRPC và shared storage bằng job OMR có xác thực và PDF thử nghiệm đã được duyệt. Kết quả HTTP health chỉ xác nhận endpoint tương ứng.

Chưa có tài khoản demo công khai được xác minh cho cơ sở dữ liệu cô lập. Sau khi có tài khoản nhân sự và học sinh tổng hợp được duyệt, dùng frontend để xem thời khóa biểu, tạo và công bố đề, nộp lượt thi và upload phiếu OMR tổng hợp khớp mã đề. Xem thêm [luồng nghiệp vụ](README.vi.md#luồng-nghiệp-vụ-chính).

### Xử lý sự cố

- Thiếu Dockerfile hoặc hợp đồng gRPC: chạy `git submodule update --init --recursive` rồi kiểm tra `git submodule status --recursive`.
- Trùng cổng: đổi host port, chỉnh hai biến `VITE_APP_API_URL_*` và build lại frontend nếu đổi cổng Gateway. Chỉnh `APP_CORS_ALLOWED_ORIGINS` nếu đổi cổng frontend.
- Dịch vụ đang khởi tạo hoặc tải dependency lỗi: xem log dịch vụ theo ví dụ phía trên. Build mới cần truy cập kho dependency.
- Upload OMR lỗi: kiểm tra giới hạn multipart và overhead ở Gateway và Exam. Xem trạng thái job và kết quả từng trang nếu có trang thất bại.

Dùng lệnh `down` ở trên để dừng và giữ volume. Để tạo môi trường rỗng mà vẫn giữ dữ liệu cũ, dùng project name mới và cổng còn trống. Thêm `-v` sẽ xóa vĩnh viễn volume cơ sở dữ liệu và tệp bài thi cục bộ của project được chọn.
