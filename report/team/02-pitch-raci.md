# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: Trưởng phòng Tuyển sinh
- Mối lo chính: Chatbot đưa sai thông tin tuyển sinh (điểm chuẩn, hạn nộp hồ sơ, học phí), gây mất uy tín trường và ảnh hưởng đến quyết định của thí sinh

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề xuất thử nghiệm chatbot AI trả lời câu hỏi tuyển sinh trên website trường trong 1 tháng mùa cao điểm. Chatbot chỉ trả lời các câu hỏi có trong bộ FAQ đã được nhân viên tư vấn duyệt; câu ngoài phạm vi sẽ tự động chuyển sang nhân viên trực tiếp.
- **Lý do:** Phòng tuyển sinh nhận trung bình hơn 200 câu hỏi/ngày trong mùa tuyển sinh, trong đó khoảng 70% là câu hỏi lặp lại (giả định dựa trên quan sát mùa trước, cần đo chính xác trong tuần đầu pilot). Nhân viên tư vấn sẽ kiểm duyệt toàn bộ bộ FAQ trước khi chatbot hoạt động, đảm bảo nội dung chính xác.
- **Bằng chứng:** Đo trên dữ liệu thật trong pilot: (1) tỷ lệ câu hỏi chatbot trả lời đúng so với bộ FAQ đã duyệt, (2) thời gian phản hồi trung bình, (3) tỷ lệ câu hỏi phải chuyển sang nhân viên, (4) khảo sát nhanh mức hài lòng của thí sinh.
- **Việc cần quyết định:** Trưởng phòng duyệt bộ FAQ chính thức và cho phép tích hợp chatbot vào website tuyển sinh trong giai đoạn thử nghiệm, trước khi mùa tuyển sinh bắt đầu.

**Phản biện có khả năng gặp:** "Nếu chatbot đưa sai thông tin điểm chuẩn hoặc hạn nộp hồ sơ, ảnh hưởng đến quyết định của thí sinh thì sao?"

**Câu trả lời:** Chatbot chỉ trả lời dựa trên bộ FAQ đã được nhân viên kiểm duyệt, mỗi câu trả lời đều có trích dẫn nguồn từ thông báo chính thức của trường. Với câu hỏi ngoài phạm vi hoặc chatbot chưa chắc chắn, hệ thống tự động chuyển sang nhân viên trực tiếp và ghi lại để bổ sung FAQ. Nhóm sẽ chạy bộ kiểm thử trên 50 câu hỏi mẫu trước khi mở cho thí sinh sử dụng; nếu tỷ lệ trả lời đúng dưới 95%, team tạm dừng chatbot để rà soát.

## RACI · 5–6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

| Công việc / quyết định | AI PM (Hải) | AI Engineer (Phong) | FDE (Tuấn Anh) | Nhân viên tư vấn | Phòng CNTT | Trưởng phòng TS |
| --- | --- | --- | --- | --- | --- | --- |
| Xây dựng bộ FAQ và kịch bản trả lời | A | R | R | C | | I |
| Phát triển chatbot và kiểm thử trên dữ liệu thật | A | R | R | C | I | |
| Theo dõi chỉ số pilot và tổng hợp kết quả | A | R | I | C | | I |
| Tạm dừng chatbot khi phát hiện trả lời sai | A | R | I | I | | I |
| Cho phép tích hợp chatbot vào website trường * | | R | | | C | A |
| Quyết định đưa chatbot vào sử dụng chính thức * | R | I | | C | C | A |

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
