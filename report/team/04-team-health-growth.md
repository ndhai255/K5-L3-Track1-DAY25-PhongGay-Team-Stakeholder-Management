# Bài 4 · Team Health & Growth Plan

> Nộp kế hoạch 1 trang. Mỗi người chấm 1–5; nhóm so điểm và bàn chỗ lệch lớn nhất. Dùng [phiếu nháp](../working/04-diem-ca-nhan.md) nếu cần.

## Hiện trạng

| Khía cạnh | Hải | Phong | Tuấn Anh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | --- | --- | --- | --- | --- | --- |
| Chất lượng AI | 3 | 4 | 3 | 3,3 | 3–4 | Chatbot trả lời tốt với FAQ cơ bản, chưa xử lý được câu hỏi phức tạp hoặc nhiều ý |
| Tiến độ | 2 | 3 | 3 | 2,7 | 2–3 | Đang chờ nhân viên tư vấn duyệt bộ FAQ, chưa có lịch cụ thể nên tiến độ bị chậm |
| Tinh thần team | 4 | 4 | 3 | 3,7 | 3–4 | Giao tiếp trực tiếp nhanh, nhưng Tuấn Anh cảm thấy đôi khi chưa được tham gia đầy đủ vào quyết định |
| Tốc độ ra sản phẩm | 2 | 3 | 2 | 2,3 | 2–3 | Prototype đã chạy trên môi trường test, nhưng chưa tích hợp website vì chờ Phòng CNTT |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** Tốc độ ra sản phẩm thấp nhất (2,3) và Tinh thần team có lệch 1 điểm (Tuấn Anh chấm 3, hai người còn lại chấm 4). Hải đánh giá tiến độ thấp nhất (2) vì trực tiếp phối hợp với phòng tuyển sinh và thấy rõ sự chậm trễ trong việc duyệt FAQ. Phong đánh giá chất lượng AI cao hơn (4) vì phần kỹ thuật vẫn tiến triển tốt. Tuấn Anh chấm tinh thần team thấp hơn vì cảm thấy chưa được tham gia sâu vào các quyết định sản phẩm. Nhóm rút ra: (1) trở ngại chính không nằm ở kỹ thuật mà ở phối hợp bên ngoài — cần chủ động lập lịch cố định với nhân viên tư vấn; (2) cần cải thiện việc chia sẻ thông tin trong team để mọi người cùng nắm tiến độ.

## Kế hoạch 30 ngày

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Tốc độ phối hợp với phòng tuyển sinh | Lập lịch họp cố định 1 buổi/tuần với nhân viên tư vấn để duyệt FAQ và thu thập câu hỏi mới; mỗi buổi duyệt tối thiểu 15 câu | Hải (AI PM) | Có lịch họp hàng tuần, bộ FAQ đạt ≥80 câu được duyệt sau 4 tuần |
| Chatbot sẵn sàng demo cho stakeholder | Hoàn thiện prototype trên môi trường test, chạy bộ kiểm thử 50 câu hỏi mẫu, chuẩn bị bản demo cho Trưởng phòng Tuyển sinh | Phong (AI Engineer) | Demo chạy được, tỷ lệ trả lời đúng ≥95% trên bộ test, có phản hồi từ Trưởng phòng |
| Quy trình tích hợp website | Gửi tài liệu kiến trúc cho Phòng CNTT, thống nhất phương án tích hợp và lịch triển khai trên website staging | Phong (AI Engineer) + Tuấn Anh (FDE) | Có phương án tích hợp được Phòng CNTT chấp thuận, chatbot chạy trên website staging |

- **Một năng lực cần nâng cho một vai trò:** AI PM (Hải) trên trục Business, từ L1 (AI Literate) hướng tới L2 (AI Practitioner). Việc học: thiết kế và áp dụng bộ chỉ số đo hiệu quả chatbot (tỷ lệ trả lời đúng, tỷ lệ chuyển nhân viên, mức hài lòng), phân tích dữ liệu tương tác để đưa ra quyết định cải thiện sản phẩm.
- **Một vị trí cần tuyển hoặc hỗ trợ:** Content Specialist từ phòng tuyển sinh, hợp tác bán thời gian 4–8 giờ/tuần. Lý do: team thiếu người am hiểu nghiệp vụ tuyển sinh để xây dựng bộ FAQ chính xác — đây là nút thắt chính khiến tiến độ chậm. Nếu không có người này, chatbot không thể triển khai vì nội dung chưa được xác nhận bởi chuyên gia.
