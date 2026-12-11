# Bài 4 · Team Health & Growth Plan

> Nộp kế hoạch 1 trang. Mỗi người chấm 1–5; nhóm so điểm và bàn chỗ lệch lớn nhất. Dùng [phiếu nháp](../working/04-diem-ca-nhan.md) nếu cần.

## Hiện trạng

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | ---: | --- | --- |
| Chất lượng AI | 3,5 | 3 – 4 | Đã có bản thiết kế prompt & nguyên mẫu Option B (Lab 19), nhưng chưa có bộ đề lớn đo tỷ lệ trích đúng ngày/giờ trên ảnh chụp màn hình mờ hoặc nhiều chữ. |
| Tiến độ | 3,5 | 3 – 4 | Nhóm hoàn thành đúng hạn phỏng vấn (Lab 17) và kiểm thử 3 phiên (Lab 19), nhưng chưa chuyển thành bản chạy thử kết nối lịch thật. |
| Tinh thần team | 4,5 | 4 – 5 | Hai thành viên phối hợp nhịp nhàng khi bàn luận và phản biện nguyên mẫu, bám sát phân công từng checkpoint. |
| Tốc độ ra sản phẩm | 2,5 | 2 – 3 | Chậm ở khâu hiện thực hóa kỹ thuật (OCR ảnh chụp, nối API Google Calendar) vì đội 2 người hiện thiên về sản phẩm/PM và AI/Prompt, thiếu kỹ sư tích hợp chuyên trách. |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** Điểm chênh lệch nhất nằm ở **Tốc độ ra sản phẩm** (2–3 điểm) và **Chất lượng AI** (3–4 điểm) giữa đánh giá của PM/Ops (Đạt) và AI Lead (Mai): phần giao diện prototype chạy nhanh, nhưng phần xử lý ảnh chụp thực tế và đẩy thông báo lúc 20:00 vẫn chưa sẵn sàng để đưa cho 15–20 người dùng thử. Nhóm rút ra cần ưu tiên xử lý nút thắt đánh giá ảnh chụp và quy trình bảo mật trước khi cố gắng thêm tính năng mới.

## Kế hoạch 30 ngày

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| **1. Chuẩn hóa bộ đề & độ chính xác trích xuất ảnh chụp** | Thu thập 100 ảnh chụp ghi chú/tin nhắn ẩn danh, chạy kiểm thử prompt và bổ sung chip chọn giờ nhanh cho các ca thiếu hạn. | AI Lead (Mai) + Cộng tác viên gán nhãn | Tỷ lệ trích đúng đầu việc & hạn đạt `≥ 85%`, `0` ca tự đặt nhắc sai giờ mà chưa qua duyệt. |
| **2. Chốt rào bảo mật & mở pilot 15–20 người** | Hoàn tất checklist ẩn vùng nhạy cảm trên ảnh chụp, xin duyệt của Phụ trách Bảo mật và mở pilot Inbox 20:00 trên 15–20 người dùng. | PM & Ops Lead (Đạt) | Có văn bản xác nhận của Phụ trách Bảo mật trước ngày 7 và có đủ nhật ký dùng thật 3 tuần của ≥ 15 người. |
| **3. Rút ngắn thời gian đẩy bản thử chạy thật** | Dựng luồng kết nối tối thiểu (chỉ đồng bộ Google Calendar sau khi người dùng bấm Duyệt) và họp chốt lỗi 15 phút mỗi thứ Sáu. | PM & Ops Lead (Đạt) + Kỹ sư tích hợp thuê ngoài | Bản thử nghiệm đồng bộ lịch ổn định trong tuần 2 và cập nhật đủ bảng tỷ lệ sửa lỗi hằng tuần. |

- **Một năng lực cần nâng cho một vai trò:** Vai trò **AI / Prompt & Eval Lead** (`Mai`) — trục **Governance** (Quản trị & Đánh giá AI): nâng từ mức *cơ bản* (mới kiểm thử trên nguyên mẫu nhỏ) lên mức *thực hành chuẩn hóa* thông qua tự xây dựng rubric chấm lỗi OCR ảnh chụp, quy trình che dữ liệu cá nhân theo Điều 9, 11 Luật AI `134/2025/QH15` và kiểm tra chéo với Đạt hằng tuần.
- **Một vị trí cần tuyển hoặc hỗ trợ:** Bổ sung **01 Cộng tác viên Data & Eval Annotator (hợp tác theo giờ)** ngay tuần 1 để gán nhãn 100+ ca ảnh chụp và giải phóng thời gian cho đội 2 người tập trung vào sửa prompt và vận hành pilot.
