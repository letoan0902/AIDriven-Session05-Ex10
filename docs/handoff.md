# Handoff - hai việc còn lại (B và C)

Việc A (ô tìm kiếm màn "Lịch của tôi") đã làm xong và commit riêng trong repo này
(`src/MyBookings.jsx`). File này giao lại hai việc còn lại để làm trong **hai hội thoại
riêng, mỗi việc commit riêng** (theo cách tổ chức đã chọn ở `bai-lam.md`).

---

## Việc B - Màn "Phòng họp" hiện số lịch mỗi phòng theo ngày chọn

**Mục tiêu:** Ở màn "Phòng họp", mỗi phòng hiển thị số lịch đặt trong một ngày người dùng chọn được.

**Quyết định đã chốt (của chị Linh):**
- Ngày mặc định: **2026-12-14** (14/12/2026).
- **Lịch đã hủy KHÔNG được đếm.**
- Ngày phải chọn được; đổi ngày thì số đếm cập nhật theo ngày đó.

**Gợi ý chỗ sửa:**
- `server/index.js`:
  - Thêm một endpoint (hoặc tham số) trả số lịch theo phòng cho một ngày, ví dụ
    `GET /api/rooms/booking-counts?date=YYYY-MM-DD`.
  - Dùng `GROUP BY room_id` và **lọc `cancelled_at IS NULL`** (xem mẫu các câu query đã có
    trong file: endpoint `/api/bookings` cũng đang lọc `WHERE b.cancelled_at IS NULL`).
  - Trả về map `{ [roomId]: count }` hoặc danh sách `{ roomId, count }`.
- `src/Rooms.jsx`:
  - Thêm state `date` khởi tạo `'2026-12-14'` + một `<input type="date">` để chọn ngày.
  - Khi `date` đổi thì fetch lại số đếm; hiển thị số lịch trên mỗi `room-card`.

**Cách kiểm:**
- Mở màn Phòng họp → ngày mặc định là 14/12/2026.
- Mỗi phòng hiện đúng số lịch của ngày đang chọn.
- Tạo rồi hủy một lịch → số đếm KHÔNG tăng vì lịch đó (đã hủy không đếm).
- Đổi sang ngày khác → số đếm đổi theo đúng ngày mới.

---

## Việc C - Đổi tiêu đề màn "Đặt phòng" thành "Đặt phòng mới"

**Mục tiêu:** Tiêu đề (heading) màn Đặt phòng hiển thị "Đặt phòng mới".

**Quyết định đã chốt:**
- Chuỗi tiêu đề mới: **"Đặt phòng mới"**.

**Gợi ý chỗ sửa:**
- `src/main.jsx`: trong hằng `TITLES`, đổi khóa `book` từ `'Đặt phòng họp'` thành
  `'Đặt phòng mới'` (tiêu đề `<h1>{TITLES[screen]}</h1>` lấy từ đây).
- Chỉ đổi tiêu đề màn; **không** đổi nhãn nút điều hướng "Đặt phòng" trừ khi được yêu cầu.

**Cách kiểm:**
- Bấm vào màn Đặt phòng → heading hiển thị "Đặt phòng mới".
- Màn "Phòng họp" và "Lịch của tôi" giữ nguyên tiêu đề cũ.
