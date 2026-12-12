# OMR evaluation plan

**English** · [Tiếng Việt](#tiếng-việt)

Use generated or owner-approved synthetic sheets with labeled candidate IDs, paper codes and answers. Keep evaluation sheets separate from template calibration. Include clean scans, rotation and blur, faint or ambiguous marks, blank sections, and multi-page PDFs. Record how files were generated, scanner settings where applicable, and the sample count by condition and section.

| Metric | Measurement |
| --- | --- |
| Candidate ID and paper code accuracy | Report exact field matches separately. Include pages with failed or missing output in the denominator. |
| Answer recognition | Compare recognized raw values with labeled answers by MCQ, TFQ and SAQ. Publish counts for blanks, wrong values and missing results. State how TFQ sub-items and SAQ normalization are compared. |
| Latency | Record time to first page and end-to-end time for single- and multi-page PDFs. Report median and p95, page counts, repeated runs, and whether warm-up was excluded. |
| Failure rate | Divide pages with no usable recognition result by input pages. Record RPC/job failures and distinguish recognition failures from student-resolution or grading failures. |

Record the integration and component revisions, hardware, OS, container and library versions, template and rendering settings, and the exact invocation. Capture Scoring timings separately from the end-to-end upload, polling and grading timings. The README example illustrates recognition. A reproducible result requires a labeled dataset and a recorded run.

## Tiếng Việt

Dùng phiếu tổng hợp được tạo hoặc được owner chấp thuận, có nhãn mã học sinh, mã đề và đáp án. Tách bộ đánh giá khỏi bộ hiệu chỉnh template. Bao gồm bản quét rõ, bị xoay hoặc mờ, ô tô nhạt hay không rõ ràng, phần bỏ trống và PDF nhiều trang. Ghi phương pháp tạo tệp, thông số máy quét nếu có và số mẫu theo điều kiện và phần thi.

| Chỉ số | Cách đo |
| --- | --- |
| Độ chính xác mã học sinh và mã đề | Đo tỷ lệ khớp toàn bộ chuỗi riêng cho từng trường. Tính cả trang lỗi và trang thiếu kết quả vào mẫu số. |
| Nhận dạng đáp án | So sánh giá trị thô với nhãn theo MCQ, TFQ và SAQ. Báo số ô trống, giá trị sai và kết quả thiếu. Nêu cách so sánh từng ý TFQ và chuẩn hóa SAQ. |
| Thời gian xử lý | Ghi thời gian đến trang đầu và tổng thời gian cho PDF một trang và nhiều trang. Báo trung vị, p95, số trang, số lượt lặp và quy tắc warm-up. |
| Tỷ lệ lỗi | Chia số trang không có kết quả nhận dạng dùng được cho số trang đầu vào. Ghi lỗi RPC/job và phân biệt lỗi nhận dạng với lỗi phân giải học sinh hoặc chấm điểm. |

Ghi revision tích hợp và component, cấu hình máy, hệ điều hành, phiên bản container và thư viện, template, DPI và lệnh chạy. Đo thời gian Scoring riêng với thời gian upload, polling và chấm điểm đầu cuối. Ví dụ trong README chỉ minh họa kết quả nhận dạng. Số liệu tái lập cần bộ dữ liệu có nhãn và bằng chứng chạy.
