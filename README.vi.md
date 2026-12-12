# BHP Website — Hệ thống quản lý học tập và thi cử

[English](README.md) · **Tiếng Việt**

![Java](https://img.shields.io/badge/Java-17-ED8B00) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.x-6DB33F) ![React](https://img.shields.io/badge/React-19-149ECA) ![Python](https://img.shields.io/badge/Python-3.12-3776AB) ![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1) ![gRPC](https://img.shields.io/badge/gRPC-Protobuf-087F8C) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

**Nền tảng quản lý hoạt động của cơ sở dạy thêm, tổ chức thi trực tuyến và nhận dạng phiếu trả lời trắc nghiệm (OMR) theo kiến trúc microservices.**

Dự án đồ án ngành Công nghệ phần mềm tại Trường Đại học Công nghệ Thông tin, ĐHQG-HCM. Hệ thống tích hợp nghiệp vụ vận hành và đánh giá học sinh trong một ứng dụng web, đồng thời phân tách các miền nghiệp vụ thành những dịch vụ được quản lý độc lập.

## Chức năng nổi bật

- **Quản lý học tập:** đăng ký học, hồ sơ học sinh và nhân sự, khối và khóa học, lịch học theo tuần, điểm danh, học liệu, chi phí và xử lý vi phạm.
- **Thi trực tuyến:** ngân hàng câu hỏi, nhóm câu hỏi tái sử dụng, cấu hình đề thi, chọn câu hỏi ngẫu nhiên, lưu lịch sử trả lời, nộp bài và chấm điểm.
- **Thi trên giấy:** tạo bản in đề thi kèm snapshot câu hỏi, nhập phiếu trả lời đã quét, nhận dạng ô tô tự động và theo dõi kết quả xử lý từng trang.
- **Tích hợp dịch vụ:** REST qua API Gateway; gRPC phân giải mã học sinh và server-streaming OMR; cơ sở dữ liệu MySQL riêng cho quản lý và thi cử.
- **Hỗ trợ phát triển:** hợp đồng Protocol Buffers dùng chung, Docker Compose, tài liệu API tập trung và CI bằng GitHub Actions.

## Kiến trúc hệ thống

![Kiến trúc hệ thống](docs/images/architecture.png)

Ứng dụng React được phục vụ bởi Nginx. Trình duyệt gọi API qua Gateway để chuyển tiếp đến dịch vụ Spring Boot tương ứng. Management Service phát hành JWT và quản lý dữ liệu học sinh, vận hành; Exam Service xử lý nghiệp vụ thi và điểm số cuối cùng. Scoring Service nhận dạng ô tô và trả dữ liệu có cấu trúc theo từng trang cho Exam Service. Hai dịch vụ này dùng chung volume exam-storage, trong khi các dịch vụ nghiệp vụ sử dụng hai cơ sở dữ liệu MySQL riêng.

## Các repository

| Thành phần | Repository | Đường dẫn submodule | Cổng mặc định |
| --- | --- | --- | --- |
| Frontend | [Project_1](https://github.com/TuantdUIT/Project_1/tree/APIGateway_implement) | `Project_1` | `3000` |
| API Gateway | [BhpWebsite_ApiGateway](https://github.com/PhDuy2005/BhpWebsite_ApiGateway/tree/main) | `APIGateway/ApiGateway` | `8084` |
| Management Service | [ManagementService_BhpWebbsite](https://github.com/PhDuy2005/ManagementService_BhpWebbsite/tree/main) | `ManagementService` | `8081 / 9092 (gRPC)` |
| Exam Service | [ExamService](https://github.com/PhDuy2005/ExamService/tree/main) | `ExamService/ExamService` | `8080` |
| Scoring Service | [BhpWebsite_ScoringService](https://github.com/PhDuy2005/BhpWebsite_ScoringService/tree/main) | `ScoringService` | `50051 (gRPC)` |

Frontend được duy trì trên nhánh `APIGateway_implement`. Repository chính điều phối các dịch vụ, lưu hợp đồng giao tiếp dùng chung và ghim revision của các Git submodule để tái lập môi trường.

## Luồng nghiệp vụ chính

### Thi trực tuyến

![Vòng đời bài thi trực tuyến](docs/images/online-exam.png)

Sau khi giáo viên cấu hình và công bố đề thi, học sinh đủ điều kiện có thể bắt đầu làm bài. Hệ thống chọn và lưu snapshot câu hỏi, ghi nhận thay đổi đáp án, sau đó chấm bài dựa trên quy tắc MCQ, TFQ và SAQ được cấu hình.

### Thi trên giấy và OMR

![Quy trình OMR](docs/images/omr-workflow.png)

PDF phiếu trả lời được tải lên Exam Service để tạo job và nhận HTTP 202. Worker bất đồng bộ gọi `ReadOmr` trên Scoring Service. Mỗi trang trong stream chứa mã học sinh, mã đề, đáp án theo phần hoặc thông tin lỗi. Exam Service phân giải học sinh qua Management Service, ánh xạ đáp án vào snapshot bản in, chấm điểm và lưu kết quả từng trang. Frontend có thể truy vấn job để theo dõi tiến độ và kết quả.

### Ví dụ nhận dạng OMR

| Trước nhận dạng — phiếu trả lời đã quét | Sau nhận dạng — các ô tô được phát hiện |
| --- | --- |
| ![Phiếu trả lời gốc đã che thông tin định danh](docs/images/omr/answer-sheet-before.png) | ![Ảnh kết quả OMR với các ô tô được đánh dấu](docs/images/omr/answer-sheet-after.png) |

Ảnh kết quả nhận dạng thực tế đánh dấu các ô tô được phát hiện trong vùng mã đề và ba phần trả lời: trắc nghiệm nhiều lựa chọn (MCQ), đúng/sai (TFQ) và trả lời ngắn (SAQ). Các dấu màu thể hiện ô tô được nhận dạng, không biểu thị đáp án đúng/sai hay điểm cuối cùng. Họ tên và số báo danh đã được che trên cả hai ảnh để công bố. Đây là một ví dụ minh họa, không phải benchmark độ chính xác.

## Công nghệ sử dụng

| Tầng | Công nghệ |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Ant Design, TanStack Query, Nginx |
| Backend | Java 17, Spring Boot 4, Spring MVC, Spring Security, Spring Data JPA, Gradle |
| Tích hợp API | Spring Cloud Gateway MVC, REST, OpenAPI, gRPC, Protocol Buffers |
| OMR | Python 3.12 (CI), OpenCV, NumPy, PyMuPDF, FastAPI, grpcio |
| Dữ liệu & triển khai | MySQL 8.4, Docker Compose, named volume, GitHub Actions |

## Khởi chạy nhanh

**Yêu cầu:** Git có quyền truy cập tất cả submodule, Docker Engine/Desktop và Docker Compose v2.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# PowerShell: Copy-Item .env.example .env
# Chỉnh sửa .env trước khi khởi chạy.
docker compose up --build -d
docker compose ps
```

Mở [Frontend](http://localhost:3000) hoặc [Swagger UI qua Gateway](http://localhost:8084/swagger-ui.html). Cổng MySQL trên máy host là `3307` (management) và `3308` (exam); bên trong container dùng `3306`. Các script trong `db-dump/` được sử dụng khi khởi tạo volume MySQL rỗng lần đầu.

```bash
docker compose logs -f exam-service scoring-service
docker compose down
```

Với repository đã clone, dùng `git submodule update --init --recursive` để checkout revision được ghim, không tự động lấy mọi HEAD mới nhất. Không chạy `docker compose down -v` nếu muốn giữ dữ liệu và file bài thi.

## Cấu hình và bảo mật

Sao chép `.env.example` làm mẫu. Thay `JWT_SECRET` bằng khóa Base64 mới dùng chung cho Management và Exam Service; thay mật khẩu DB và cấu hình SMTP nếu cần. Không sử dụng giá trị mặc định phát triển trong production. Hạn chế cổng DB/gRPC/Actuator công khai, sử dụng HTTPS và quản lý secret ngoài Git. Không công bố hồ sơ, bài làm hoặc dữ liệu xuất thật của học sinh.

## Tài liệu API và hợp đồng dịch vụ

- Swagger UI qua Gateway: `http://localhost:8084/swagger-ui.html`
- Management OpenAPI: `/docs/management-service/v3/api-docs`
- Exam OpenAPI: `/docs/exam-service/v3/api-docs`
- Phân giải học sinh: [`proto/management/v1/student_resolver.proto`](proto/management/v1/student_resolver.proto)
- Luồng OMR: [`proto/scoring/v1/scoring_normal.proto`](proto/scoring/v1/scoring_normal.proto)

## Cấu trúc repository

```text
DoAn1_BhpWebsite/
├── APIGateway/ApiGateway/     # Submodule Gateway
├── ManagementService/        # Submodule quản lý
├── ExamService/ExamService/   # Submodule thi cử
├── ScoringService/           # Submodule OMR
├── Project_1/                # Submodule frontend
├── proto/                    # Hợp đồng gRPC dùng chung
├── db-dump/                  # Khởi tạo cơ sở dữ liệu
├── .github/workflows/        # CI tích hợp
├── .env.example
└── docker-compose.yml
```

## Kiểm thử và CI

Workflow GitHub Actions chung kiểm tra build/test Java, compile và smoke import Python, type check/build frontend, cùng build Docker image. Đây là mô tả cấu hình pipeline, không phải xác nhận lượt CI mới nhất đã pass.

## Tài liệu bổ sung

- [Hướng dẫn Docker](DOCKER.md)
- [Tóm tắt nghiệp vụ Management](Management%20Service%20(MS)%20-%20Business%20Summary.md)
- [Đặc tả cơ sở dữ liệu Exam](Exam%20Service%20(ES)%20-%20Database%20Schema%20Specification.md)

## Hình ảnh giao diện

Ảnh giao diện trích từ báo cáo đồ án; thông tin nhận dạng hiển thị đã được che ở các ảnh được chọn. Ảnh minh họa trạng thái tại thời điểm lập báo cáo, không phải ảnh chụp phiên bản HEAD mới nhất.

| Trang chủ | Dashboard quản lý |
| --- | --- |
| ![Trang chủ](docs/images/screenshots/landing.png) | ![Dashboard quản lý](docs/images/screenshots/dashboard.png) |

| Quản lý thời khóa biểu | Ngân hàng câu hỏi |
| --- | --- |
| ![Quản lý thời khóa biểu](docs/images/screenshots/timetable.png) | ![Ngân hàng câu hỏi](docs/images/screenshots/question-bank.png) |

| Chi tiết phòng thi trước khi bắt đầu | Tạo mã đề và chuẩn bị upload OMR |
| --- | --- |
| ![Chi tiết phòng thi trước khi bắt đầu](docs/images/screenshots/exam-detail.png) | ![Tạo mã đề và chuẩn bị upload OMR](docs/images/screenshots/omr-upload.png) |


## Thông tin đồ án

Đồ án học thuật, Khoa Công nghệ phần mềm, UIT – ĐHQG-HCM.
<!-- Bổ sung danh sách thành viên, giảng viên hướng dẫn và giấy phép sau khi xác nhận. -->
