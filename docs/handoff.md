# Bàn giao: chức năng "Đổi phòng"

Người nhận: phiên làm việc tiếp theo. Chỉ cần đọc tệp này là làm tiếp được, không cần xem lại hội thoại trước.

## 1. Mục tiêu

Phòng Mai sắp sửa máy chiếu, nhiều người cần chuyển lịch sang phòng khác mà **giữ nguyên ngày và giờ**. Ứng dụng hiện chỉ đổi được giờ (`PATCH /api/bookings/:id/reschedule`). Cần thêm đổi phòng.

## 2. Quy tắc nghiệp vụ (bắt buộc)

1. **Đổi phòng không sửa dòng cũ.** Dòng cũ được đánh dấu hủy (điền `cancelled_at`), rồi tạo một dòng lịch mới ở phòng đích. Không `UPDATE room_id` trên dòng cũ.
2. **Phòng đích đã có người trong giờ đó thì báo lỗi, lịch cũ giữ nguyên.** Nghĩa là không hủy dòng cũ, không tạo dòng mới, dữ liệu không đổi gì.

Hệ quả cần nhớ:
- Dòng mới giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time`; chỉ khác `room_id`.
- Hai thao tác (hủy cũ + tạo mới) phải nằm trong một giao dịch: lỗi giữa chừng thì hoàn tác cả hai.
- "Có người" chỉ tính lịch chưa hủy (`cancelled_at IS NULL`). Hai khoảng giờ chạm đầu mút (10:00 kết thúc, 10:00 bắt đầu) không tính là trùng. Điều kiện trùng của dự án: `start_time < endMới AND end_time > startMới`.

## 3. Bối cảnh mã nguồn

- Gốc dự án: `npm install`, rồi `npm run server` (API cổng 5191) và `npm run dev` (web cổng 5190), mở hai terminal. Cần Node 22.13 trở lên.
- Xem dữ liệu: `npm run show:bookings`. Muốn về dữ liệu ban đầu: tắt server, xóa `server/data.db`, chạy lại.
- Server: `server/index.js` (HTTP thuần, SQLite qua `node:sqlite`). Bảng `bookings` đã có cột `cancelled_at`.
- Mẫu tham khảo trong `server/index.js`: route `reschedule` đã làm đúng kiểu BEGIN/COMMIT, hủy dòng cũ rồi chèn dòng mới. Route đổi phòng nên theo cùng kiểu.
- Giao diện: `src/MyBookings.jsx`.
- Dữ liệu mẫu ban đầu: phòng 1 Sen (6 chỗ), 2 Trúc (10), 3 Mai (20). Lịch: #1 Nam, Sen, 14/12/2026 09:00–10:00; #2 Nam, Mai, 15/12/2026 14:00–15:30; #3 Hà, Trúc, 14/12/2026 13:30–14:30.

## 4. Đã xong

| Việc | Đã thử gì | Kết quả |
|---|---|---|
| Nút "Đổi phòng" trên mỗi thẻ lịch | Chạy web, vào "Lịch của tôi", bấm nút | Hiện khung đổi phòng, ẩn các nút khác của thẻ đó |
| Khung đổi phòng: dòng "Giữ nguyên: ngày · giờ", ô chọn phòng | Mở thẻ "Demo cho khách" (đang ở Phòng Mai) | Danh sách phòng không có phòng hiện tại, chỉ còn Sen và Trúc |
| Kiểm tra bắt buộc chọn phòng | Bấm xác nhận khi chưa chọn | Báo "Vui lòng chọn phòng muốn chuyển sang." |
| Nút "Đóng" | Mở rồi đóng khung | Khung biến mất, không đổi gì |
| Xác nhận là chưa lưu | Chọn Sen, bấm xác nhận, chạy `npm run show:bookings` | 3 dòng y nguyên, không dòng nào bị hủy, không dòng mới |
| Build | `npx vite build` | Qua |

Ảnh: `evidence/01-phien1-danh-sach.png`, `evidence/02-phien1-giao-dien-chua-luu.png`.

## 5. Chưa làm (phần việc của phiên sau)

1. **Route server** `PATCH /api/bookings/:id/move-room`, body `{ "roomId": <số> }`. Gợi ý phản hồi:
   - 200 `{ ok: true, booking }` với `booking` là dòng mới (cùng dạng `BOOKING_SELECT`, có `roomName`).
   - 400 nếu `roomId` thiếu hoặc không phải số.
   - 404 nếu lịch không tồn tại hoặc đã hủy; 404 hoặc 400 nếu phòng đích không tồn tại.
   - 400 nếu phòng đích trùng phòng hiện tại.
   - 409 `{ error: 'Phòng đã có người đặt trong giờ này' }` khi trùng giờ ở phòng đích. Phải kiểm tra **trước** khi hủy dòng cũ.
2. **Nối giao diện**: hàm `confirmMoveRoom` trong `src/MyBookings.jsx` hiện chỉ hiện dòng thông báo giả "chưa lưu". Thay bằng gọi route trên. Thành công thì thay thẻ cũ bằng `result.booking` trong state (như `saveTimeChange` đang làm) và đóng khung. Lỗi 409 thì hiện lỗi ngay trong khung (dùng `moveError`), không đóng khung, thẻ cũ giữ nguyên. Xóa dòng thông báo giả và state `moveNotice`. Nên thêm trạng thái "đang lưu" để khóa nút.
3. **Kiểm thử có dữ liệu**, ghi lại vào `evidence/`:
   - Thành công: chuyển #2 (Mai → Sen, 15/12 14:00–15:30). Kỳ vọng: #2 có `cancelled_at`, có dòng #4 mới ở Sen, cùng ngày giờ.
   - Trùng: tạo trước một lịch ở phòng đích cùng giờ rồi chuyển. Kỳ vọng: 409, bảng `bookings` không đổi.

## 6. Cẩn thận

- Đừng sửa `room_id` của dòng cũ cho nhanh, vi phạm quy tắc 1.
- Đừng để bước kiểm tra trùng chạy sau bước hủy.
- `server/data.db` nằm trong `.gitignore`, đừng đưa lên git.

---

## 7. Cập nhật sau Phiên 2

Mục 5 đã làm xong: route `PATCH /api/bookings/:id/move-room` trong `server/index.js`, `confirmMoveRoom` trong `src/MyBookings.jsx` gọi route thật, đã bỏ thông báo giả. Kết quả kiểm thử nằm ở `evidence/` (ảnh 03 đến 05, `tc1-thanh-cong-db.txt`, `tc2-trung-db.txt`, `api-edge-cases.txt`).
