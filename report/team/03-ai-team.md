# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.

- **Giai đoạn dự án:** Thử nghiệm (pilot)
- **Kiến trúc:** Tập trung — **lý do:** Team chỉ có 2 người, cần thống nhất cách xây dựng và đánh giá chatbot. Chưa có nhiều team sản phẩm để nhúng. Mô hình tập trung giúp tận dụng nguồn lực hạn chế, tránh phân mảnh công việc. Hạn chế: phụ thuộc vào phòng tuyển sinh để lấy nội dung FAQ, cần quản lý phối hợp chặt.
- **Loại team theo Team Topologies:** Stream-aligned — **mục tiêu team sở hữu:** Sở hữu quy trình từ xây dựng bộ FAQ đến khi thí sinh nhận được câu trả lời chính xác qua chatbot. Đầu ra: chatbot trả lời đúng ≥95% câu hỏi FAQ, thời gian phản hồi dưới 5 giây. Phạm vi: toàn bộ vòng đời chatbot gồm thu thập FAQ, huấn luyện, triển khai, giám sát và cập nhật nội dung.

## Sơ đồ và vai trò

```
┌─────────────────────────────────────────────────┐
│          AI Chatbot Tuyển sinh Team              │
│              (Stream-aligned)                    │
├─────────────────────────────────────────────────┤
│                                                  │
│  ┌──────────────┐     ┌──────────────────┐      │
│  │  AI PM       │     │  AI Engineer     │      │
│  │  (Phong) ✓   │────▶│  (Tuấn Anh) ✓   │      │
│  └──────┬───────┘     └────────┬─────────┘      │
│         │                      │                 │
│         ▼                      ▼                 │
│  ┌──────────────┐     ┌──────────────────┐      │
│  │  Content     │     │  Data Engineer   │      │
│  │  Specialist  │     │  (thiếu, cần     │      │
│  │  (thiếu) ✗   │     │   sau 6 tháng) ✗ │      │
│  └──────────────┘     └──────────────────┘      │
│                                                  │
│         ┌──────────────────┐                    │
│         │  QA Specialist   │                    │
│         │  (thiếu, cần     │                    │
│         │   sau 6 tháng) ✗ │                    │
│         └──────────────────┘                    │
│                                                  │
│  ✓ = có  ✗ = thiếu                              │
└─────────────────────────────────────────────────┘
         ▲ Phối hợp
         │
  ┌──────────────┐
  │  Nhân viên   │
  │  tư vấn TS   │
  │  (bên ngoài) │
  └──────────────┘
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| AI PM | Có (Phong) | Có | Quản lý dự án, thiết kế bộ FAQ, đo chỉ số hiệu quả, phối hợp stakeholder |
| AI Engineer | Có (Tuấn Anh) | Có | Phát triển chatbot, tích hợp hệ thống, kiểm thử kỹ thuật, vận hành |
| Content Specialist | Thiếu | Cần có | Xây dựng và cập nhật nội dung FAQ, đảm bảo thông tin tuyển sinh chính xác |
| Data Engineer | Chưa cần | Còn thiếu | Thiết lập pipeline dữ liệu, quản lý log tương tác, phân tích xu hướng câu hỏi |
| QA Specialist | Chưa cần | Còn thiếu | Kiểm thử chatbot liên tục, đánh giá chất lượng trả lời khi mở rộng kịch bản |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Content Specialist (tại phòng tuyển sinh) | Hợp tác bán thời gian | Nút thắt lớn nhất hiện tại: team không có người am hiểu nghiệp vụ tuyển sinh để xây dựng và duyệt bộ FAQ chính xác. Không có vị trí này, chatbot không thể triển khai vì nội dung chưa được xác nhận. Hợp tác với nhân viên tư vấn hiện có thay vì tuyển mới vì họ đã nắm rõ quy trình. |
| 2 | Data Engineer | Thuê ngoài | Sau pilot, cần thiết lập pipeline dữ liệu để phân tích log tương tác, nhận diện câu hỏi mới và tự động cập nhật FAQ. Thuê ngoài vì đây là công việc thiết lập ban đầu, sau đó bàn giao vận hành cho AI Engineer. |
| 3 | QA Specialist | Tự tuyển | Khi chatbot mở rộng từ FAQ cơ bản sang tư vấn chuyên sâu (chương trình đào tạo, học bổng), cần người kiểm thử liên tục để đảm bảo chất lượng. Tự tuyển vì vai trò này gắn với sản phẩm lâu dài, cần hiểu ngữ cảnh tuyển sinh. |
