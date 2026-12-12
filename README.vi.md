# BHP Website — Hệ thống quản lý học tập và thi cử

[English](README.md) · **Tiếng Việt**

![Java](https://img.shields.io/badge/Java-17-ED8B00) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.x-6DB33F) ![React](https://img.shields.io/badge/React-19-149ECA) ![Python](https://img.shields.io/badge/Python-3.12-3776AB) ![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1) ![gRPC](https://img.shields.io/badge/gRPC-Protobuf-087F8C) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

**Nền tảng quản lý hoạt động của cơ sở dạy thêm, tổ chức thi trực tuyến và nhận dạng phiếu trả lời trắc nghiệm (OMR) theo kiến trúc microservices.**

Dự án đồ án ngành Công nghệ phần mềm tại Trường Đại học Công nghệ Thông tin, ĐHQG-HCM. Hệ thống tích hợp nghiệp vụ vận hành và đánh giá học sinh trong một ứng dụng web, đồng thời phân tách các miền nghiệp vụ thành những dịch vụ được quản lý độc lập.

![Trang chủ BHP Website trong báo cáo đồ án](docs/images/screenshots/landing.png)

## Mục lục

- [Chức năng nổi bật](#chức-năng-nổi-bật) · [Hình ảnh giao diện](#hình-ảnh-giao-diện)
- [Kiến trúc hệ thống](#kiến-trúc-hệ-thống) · [Quyết định kỹ thuật](#quyết-định-kỹ-thuật) · [Luồng nghiệp vụ chính](#luồng-nghiệp-vụ-chính)
- [Các repository](#các-repository) · [Công nghệ sử dụng](#công-nghệ-sử-dụng)
- [Khởi chạy nhanh](#khởi-chạy-nhanh) · [Cấu hình và bảo mật](#cấu-hình-và-bảo-mật)
- [Tài liệu API và hợp đồng dịch vụ](#tài-liệu-api-và-hợp-đồng-dịch-vụ) · [Kiểm thử và CI](#kiểm-thử-và-ci)
- [Tài liệu bổ sung](#tài-liệu-bổ-sung) · [Thông tin đồ án](#thông-tin-đồ-án)

## Chức năng nổi bật

- **Quản lý học tập:** đăng ký học, hồ sơ học sinh và nhân sự, khối và khóa học, lịch học theo tuần, điểm danh, học liệu, chi phí và xử lý vi phạm.
- **Thi trực tuyến:** ngân hàng câu hỏi, nhóm câu hỏi tái sử dụng, cấu hình đề thi, chọn câu hỏi ngẫu nhiên, lưu lịch sử trả lời, nộp bài và chấm điểm.
- **Thi trên giấy:** tạo bản in đề thi kèm snapshot câu hỏi, nhập phiếu trả lời đã quét, nhận dạng ô tô tự động và theo dõi kết quả xử lý từng trang.
- **Tích hợp dịch vụ:** REST qua API Gateway; gRPC phân giải mã học sinh và server-streaming OMR; cơ sở dữ liệu MySQL riêng cho quản lý và thi cử.
- **Hỗ trợ phát triển:** hợp đồng Protocol Buffers dùng chung, Docker Compose, tài liệu API tập trung và CI bằng GitHub Actions.

## Kiến trúc hệ thống

![Kiến trúc hệ thống](docs/images/architecture.png)

Ứng dụng React được phục vụ bởi Nginx. Trình duyệt gọi API qua Gateway để chuyển tiếp đến dịch vụ Spring Boot tương ứng. Management Service phát hành JWT và quản lý dữ liệu học sinh, vận hành; Exam Service xử lý nghiệp vụ thi và điểm số cuối cùng. Scoring Service nhận dạng ô tô và trả dữ liệu có cấu trúc theo từng trang cho Exam Service. Hai dịch vụ này dùng chung volume exam-storage, trong khi các dịch vụ nghiệp vụ sử dụng hai cơ sở dữ liệu MySQL riêng.

## Quyết định kỹ thuật

| Vấn đề | Cách triển khai và lợi ích | Đánh đổi |
| --- | --- | --- |
| Tách vận hành học tập khỏi nghiệp vụ thi | Management và Exam sở hữu schema riêng trên hai MySQL instance trong Compose. Gateway cung cấp một đầu mối REST cho trình duyệt. Exam tra cứu mã học sinh qua gRPC của Management. | Luồng liên dịch vụ phụ thuộc vào khả năng đáp ứng và timeout của các dịch vụ. Gateway định tuyến và xử lý CORS. Dịch vụ nghiệp vụ chịu trách nhiệm phân quyền. |
| Xử lý PDF mà không giữ kết nối upload | Exam tạo job bất đồng bộ và nhận kết quả từng trang từ Scoring qua server-streaming RPC. Exam ánh xạ các ô tô vào snapshot bản in và tính điểm cuối cùng. | Client phải truy vấn tiến độ. Mỗi trang có thể lỗi độc lập và hai dịch vụ cần cùng truy cập một volume. |
| Giữ phiên bản câu hỏi học sinh đã nhận | Exam lưu snapshot câu hỏi cho lượt thi và bản in. Việc chấm điểm dùng phiên bản gắn với lượt thi hoặc bản in. | Snapshot làm tăng dữ liệu lưu trữ. Việc sửa câu hỏi sau khi bắt đầu thi hoặc phát hành bản in cần quy trình xử lý riêng. |
| Đồng bộ build giữa các repository | Repository tích hợp lưu hợp đồng Protobuf dùng chung và ghim từng component bằng gitlink, giúp xác định chính xác bộ revision. | Sau khi component được merge, cần cập nhật gitlink để đưa vào bản tích hợp. Build độc lập có thể cần checkout tích hợp để lấy hợp đồng dùng chung. |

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

[Mở sơ đồ OMR kích thước đầy đủ](docs/images/omr-workflow.svg)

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

Cài Git, Docker Engine hoặc Docker Desktop, và Docker Compose v2. Kiểm tra clone đệ quy không dùng credential tại revision được tài liệu hóa đã lấy đủ năm submodule. Nếu component chuyển sang private, Git cần quyền đọc revision được ghim.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# PowerShell: Copy-Item .env.example .env
git submodule status --recursive
```

Đặt `JWT_SECRET` và hai mật khẩu cơ sở dữ liệu trong `.env`. Xem [hướng dẫn Docker](DOCKER.md#tiếng-việt) để chạy với cơ sở dữ liệu cô lập, kiểm tra dịch vụ, truy cập [frontend](http://localhost:3000) và [Swagger UI qua Gateway](http://localhost:8084/swagger-ui.html), rồi dừng hệ thống. Compose mặc định nạp SQL dump đã được commit khi khởi tạo lần đầu. Dùng override cơ sở dữ liệu rỗng khi demo công khai hoặc chưa xác nhận được nguồn gốc dữ liệu.

Với repository đã clone, chạy `git submodule update --init --recursive` để checkout các revision được ghim. Xem README từng component để biết công cụ và điều kiện chạy độc lập.

## Cấu hình và bảo mật

Compose có cấu hình phát triển gồm các cổng dịch vụ được publish trên host, tài khoản cơ sở dữ liệu root, phạm vi Management Actuator rộng và log chẩn đoán. Khi triển khai công khai, dùng TLS, giới hạn CORS và truy cập mạng, cấp quyền tối thiểu cho tài khoản cơ sở dữ liệu, giới hạn Actuator, và lưu secret cùng thông tin SMTP ngoài Git. Rà soát dump, phiếu trả lời và ảnh chẩn đoán để phát hiện dữ liệu cá nhân trước khi chia sẻ.

```bash
openssl rand -base64 64
```

Dùng giá trị sinh ra làm `JWT_SECRET` chung cho Management và Exam. Để trống `GEMINI_API_KEY`. Vite có thể thay biến này bằng giá trị thực trong mã trình duyệt nếu được tham chiếu. Compose chỉ truyền hai biến URL API công khai vào frontend build. Khi chạy frontend trực tiếp, Vite đọc `.env` từ thư mục cha của `Project_1`.

Gateway giới hạn multipart 100 MB mỗi tệp và 110 MB mỗi yêu cầu. Management và Exam mặc định 50 MB cho cả tệp lẫn yêu cầu, nên giới hạn thực tế do dịch vụ phía sau quyết định và tính cả overhead multipart. Gateway có cấu hình rate limit, nhưng tại revision đã đối chiếu chưa tìm thấy phần thực thi.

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

Common CI cấu hình build và test Java, kiểm tra compile và smoke Python, kiểm tra kiểu dữ liệu và build frontend, cùng build Docker image. [Lượt chạy #10](https://github.com/PhDuy2005/DoAn1_BhpWebsite/actions/runs/48916606229) lỗi khi fetch repository tích hợp tại bước checkout. Các bước build và test chưa chạy. Xem [báo cáo kiểm chứng](docs/reviews/readme-improvement-report.md) để biết kết quả kiểm tra cục bộ và phạm vi còn lại.

Ví dụ ở trên minh họa kết quả OMR. [Kế hoạch đánh giá](docs/omr-evaluation.md#tiếng-việt) mô tả cách đo độ chính xác, thời gian xử lý và tỷ lệ trang lỗi trên bộ dữ liệu tổng hợp có nhãn.

## Tài liệu bổ sung

- [Hướng dẫn Docker](DOCKER.md#tiếng-việt)
- [Tóm tắt nghiệp vụ Management](Management%20Service%20(MS)%20-%20Business%20Summary.md)
- [Thiết kế cơ sở dữ liệu Management](%F0%9F%93%98%20Management%20Service%20Database%20Design%20(Final%20Version).md)
- [Đặc tả cơ sở dữ liệu Exam](Exam%20Service%20(ES)%20-%20Database%20Schema%20Specification.md)
- [Tài liệu phát triển frontend](https://github.com/TuantdUIT/Project_1/tree/APIGateway_implement)
- [Cấu trúc repository](#cấu-trúc-repository) · [Tài liệu API và hợp đồng dịch vụ](#tài-liệu-api-và-hợp-đồng-dịch-vụ) · [Xử lý sự cố](DOCKER.md#xử-lý-sự-cố)

## Hình ảnh giao diện

Ảnh giao diện trích từ báo cáo đồ án; thông tin nhận dạng hiển thị đã được che ở các ảnh được chọn. Ảnh minh họa trạng thái tại thời điểm lập báo cáo, không phải ảnh chụp phiên bản HEAD mới nhất.

![Dashboard quản lý trong báo cáo đồ án](docs/images/screenshots/dashboard.png)

| Quản lý thời khóa biểu | Ngân hàng câu hỏi |
| --- | --- |
| ![Quản lý thời khóa biểu](docs/images/screenshots/timetable.png) | ![Ngân hàng câu hỏi](docs/images/screenshots/question-bank.png) |

| Chi tiết phòng thi trước khi bắt đầu | Tạo mã đề và chuẩn bị upload OMR |
| --- | --- |
| ![Chi tiết phòng thi trước khi bắt đầu](docs/images/screenshots/exam-detail.png) | ![Tạo mã đề và chuẩn bị upload OMR](docs/images/screenshots/omr-upload.png) |


## Thông tin đồ án

Đồ án học thuật, Khoa Công nghệ phần mềm, UIT – ĐHQG-HCM. Repository tích hợp chưa công bố tệp giấy phép. Phần ghi nhận đóng góp cá nhân đang chờ nhóm xác nhận.
