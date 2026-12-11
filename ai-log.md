# Nhật ký giao việc: Bài 09, Đổi phòng qua hai hội thoại

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (Phiên 1) | Đề bài Bài 09 (đổi phòng, giữ nguyên giờ; đổi phòng không sửa dòng cũ mà đánh dấu hủy và tạo lịch mới; phòng đích đã có người thì báo lỗi, lịch cũ giữ nguyên). Phiên 1: tự đề xuất giao diện, chỉ dựng giao diện, chưa lưu. | Nút "Đổi phòng" trên thẻ lịch, mở khung có dòng "Giữ nguyên: ngày · giờ", ô chọn phòng (bỏ phòng hiện tại), nút xác nhận. Nút xác nhận chỉ hiện thông báo "chưa lưu", không gọi API ghi. | Chạy web, chụp ảnh `01`, `02`; chạy `npm run show:bookings` sau khi bấm: 3 dòng y nguyên. |
| 2 | Viết `docs/handoff.md` có quy tắc ở mục 3 đề bài; mục "đã xong" ghi đã thử gì. | `docs/handoff.md`: mục tiêu, 2 quy tắc, bối cảnh mã nguồn, bảng "đã xong / đã thử gì / kết quả", việc còn lại kèm hợp đồng API gợi ý, mục cẩn thận. | Đối chiếu từng dòng "đã xong" với những gì đã chạy thật ở Phiên 1. |
| 3 (Phiên 2) | Chỉ đọc `docs/handoff.md` rồi làm tiếp. | Route `PATCH /api/bookings/:id/move-room`; nối `confirmMoveRoom` với route; bỏ thông báo giả. | Chạy 2 ca có dữ liệu (mục 3) và 5 ca biên bằng API. |

Lưu ý trung thực: cả hai phiên do mình giao trong **cùng một cuộc trò chuyện** với agent (agent thực hiện Phiên 2 chỉ dựa vào nội dung `handoff.md`, không dùng lại thiết kế ngoài tệp). Nếu giảng viên yêu cầu hội thoại tách hẳn, hãy mở hội thoại mới, đính kèm thư mục này và chỉ giao: "Đọc docs/handoff.md rồi làm tiếp", sau đó thay phần mô tả ở đây bằng lời giao thật.

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: không thấy chỗ lệch so với hai quy tắc nghiệp vụ. Có một chỗ cần giữ cẩn thận: nếu hủy dòng cũ trước rồi mới kiểm tra trùng thì khi báo lỗi lịch cũ đã mất.
- Phát hiện bằng cách nào: đọc lại route `reschedule` có sẵn (nó kiểm tra trùng trước khi hủy) và ghi thành mục "Cẩn thận" trong `handoff.md`.
- Đã xử lý và kiểm lại ra sao: route mới kiểm tra trùng trước khi hủy, nằm trong giao dịch `BEGIN IMMEDIATE`. Ca trùng: `show-bookings` trước và sau giống hệt (`evidence/tc2-trung-db.txt`, dòng "Giống nhau: True").

Đã kiểm và thấy:
- Thành công: lịch #2 (Mai, 15/12 14:00–15:30) → dòng #2 có `cancelled_at`, dòng #4 mới ở Sen, cùng ngày giờ (`tc1-thanh-cong-db.txt`, ảnh 03, 04).
- Trùng: tạo lịch #5 ở Trúc 14:30–15:00 rồi chuyển #4 sang Trúc → 409, giao diện báo "Phòng đã có người đặt trong giờ này", dữ liệu không đổi (ảnh 05, `tc2-trung-db.txt`).
- Ca biên (`api-edge-cases.txt`): cùng phòng 400, phòng không tồn tại 404, thiếu `roomId` 400, lịch đã hủy 404, chạm đầu mút giờ (15:30) không bị tính trùng 200.
