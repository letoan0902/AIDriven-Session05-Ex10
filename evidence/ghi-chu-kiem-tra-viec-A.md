# Ghi chú tự kiểm - Việc A (ô tìm kiếm màn "Lịch của tôi")

Orchestrator sẽ thêm ảnh chụp ô tìm kiếm hoạt động vào thư mục này.
Dưới đây là hành vi mong đợi để đối chiếu (không cần chạy server mới kiểm được logic).

## Logic lọc (trong `src/MyBookings.jsx`)

```js
const normalizedQuery = query.trim().toLowerCase();
const filteredBookings = normalizedQuery
  ? bookings.filter((booking) => booking.title.toLowerCase().includes(normalizedQuery))
  : bookings;
```

## Bảng hành vi mong đợi

Giả sử danh sách lịch có các nội dung: "Họp tuần", "Review sprint", "Phỏng vấn".

| Gõ vào ô tìm | Kết quả mong đợi |
|---|---|
| (để trống) | Hiện cả 3 lịch |
| `họp` | Chỉ "Họp tuần" |
| `HỌP` | Chỉ "Họp tuần" (không phân biệt hoa thường) |
| `  review ` (có khoảng trắng) | Chỉ "Review sprint" (đã `trim()`) |
| `n` | "Họp tuần", "Review sprint", "Phỏng vấn" (đều chứa chữ n) |
| `xyz` | Hiện đúng chữ **"Không tìm thấy lịch phù hợp"** |

## Phân biệt hai trạng thái rỗng

- **Chưa có lịch nào** (`bookings.length === 0`): hiện "Bạn chưa có lịch đặt phòng nào." + nút Đặt phòng (ô tìm KHÔNG hiện).
- **Có lịch nhưng lọc ra rỗng** (`filteredBookings.length === 0`): hiện "Không tìm thấy lịch phù hợp" (ô tìm vẫn hiện để sửa lại từ khóa).

## Giữ nguyên tính năng cũ

- Nút "Đổi giờ" và "Hủy lịch" vẫn chạy trên danh sách đã lọc.
- Sau khi hủy một lịch, danh sách (và danh sách đã lọc) cập nhật đúng.
