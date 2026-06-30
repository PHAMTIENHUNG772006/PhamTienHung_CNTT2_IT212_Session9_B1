# Đáp án: Chọn **Phương án B (Antigravity Workspace)**

## Lý do chọn
- Index toàn bộ dự án nên AI có đầy đủ ngữ cảnh (Controller, Service, Repository, Security Filter, JWT...).
- Tự động truy vết luồng xử lý từ API `/api/v1/checkout` đến các tầng bên dưới.
- Tổng hợp chính xác thành tài liệu SRS (Pre-condition, Main Flow, Exception).
- Hạn chế tối đa **context loss** và bỏ sót nghiệp vụ.
- Phù hợp với dự án có mã nguồn lớn.

## Lý do không chọn Phương án A (VSCode + Copilot)
- Chỉ phân tích được từng file đang mở.
- Người dùng phải tự ghép các luồng xử lý.
- Dễ bỏ sót nghiệp vụ và mất ngữ cảnh giữa các file.

## Lý do không chọn Phương án C (ChatGPT/Gemini + copy code)
- Chỉ phân tích được các đoạn code được dán vào.
- Không thể tự truy vết sang các file liên quan.
- Dễ xảy ra **context loss**, dẫn đến thiếu hoặc sai logic nghiệp vụ.