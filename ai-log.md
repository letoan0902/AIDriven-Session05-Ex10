# Nhật ký giao việc

Người làm: Lê Toàn - khóa AIDD, Session 05, Ex10 [Phân tích].

Ghi chú công cụ: Antigravity GUI không dùng được nên tôi làm trực tiếp, nhưng vẫn giữ đúng kỷ luật "tách việc → làm + commit đúng một việc → giao lại phần còn lại". Việc tôi chọn làm trong bài này là **Việc A - ô tìm kiếm màn "Lịch của tôi"** vì nó tự chứa nhất (chỉ sửa frontend, không đụng server).

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Đọc `chat-log-input.md`, tách thành 3 việc rõ ràng (A ô tìm, B đếm lịch theo phòng/ngày, C đổi tiêu đề), kèm điều đã chốt của chị Linh cho từng việc." | Tách đúng 3 việc, gắn luật: A case-insensitive + 'Không tìm thấy lịch phù hợp'; B mặc định 14/12/2026 + không đếm lịch hủy; C tiêu đề 'Đặt phòng mới'. | Đối chiếu từng dòng log với bảng tách việc trong `bai-lam.md`; xác nhận không sót luật nào. |
| 2 | "Nêu ít nhất 2 cách tổ chức hội thoại, so sánh bằng bảng theo 4 tiêu chí (dễ kiểm, dễ bỏ một việc, số lần giải thích lại, nguy cơ lẫn việc), rồi chọn một cách." | Đưa 3 cách (một hội thoại / ba hội thoại riêng / gộp A+C tách B), bảng so sánh 4 tiêu chí, chọn Cách 2 - ba hội thoại riêng commit riêng. | Đọc bảng; kiểm lý do chọn bám đúng yêu cầu "mỗi việc phải kiểm và commit riêng được". |
| 3 | "Làm + commit đúng Việc A: trong `src/MyBookings.jsx` thêm ô tìm (state query) phía trên danh sách; lọc title chứa query không phân biệt hoa thường; có lịch mà lọc rỗng thì hiện 'Không tìm thấy lịch phù hợp'; giữ tính năng cũ; không sửa server." | Thêm `useState('')` cho query, input `type="search"` phía trên danh sách, lọc bằng `title.toLowerCase().includes(query.trim().toLowerCase())`, nhánh rỗng hiện đúng thông báo, giữ nút Đổi giờ/Hủy lịch. | Đối chiếu code với bảng hành vi mong đợi ở `evidence/ghi-chu-kiem-tra-viec-A.md`; kiểm cân bằng JSX; xác nhận nhánh "chưa có lịch" vẫn khác nhánh "không tìm thấy". |
| 4 | "Viết `docs/handoff.md` cho Việc B và C: mục tiêu, quyết định đã chốt, gợi ý chỗ sửa, cách kiểm." | Hai mục B, C với đủ bốn phần; B chỉ đúng `server/index.js` + `src/Rooms.jsx`, C chỉ đúng `TITLES.book` trong `src/main.jsx`. | Mở lại `server/index.js` và `src/main.jsx` để xác nhận gợi ý chỗ sửa trỏ đúng chỗ (endpoint lọc cancelled, hằng TITLES). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Lần đầu dựng lại khối render, phần đóng thẻ JSX (đóng `map`, `</div>`, đóng ternary trong/ngoài, đóng fragment `</>`) chưa khớp với cấu trúc mới (thêm fragment + ternary lồng để tách nhánh "không tìm thấy").
- **Phát hiện bằng cách nào:** Đọc lại từ dòng `return (` xuống cuối, đếm thủ công số thẻ/ngoặc mở và đóng theo từng cấp lồng.
- **Đã xử lý và kiểm lại ra sao:** Sửa lại đúng thứ tự đóng `})}` → `</div>` → `)}` → `</>` → `)}` → `</section>`, rồi đọc lại toàn khối render xác nhận cân bằng. Cũng kiểm hai trạng thái rỗng tách bạch: "chưa có lịch" (empty-state) vẫn khác "không tìm thấy lịch phù hợp" (sau khi lọc). Không chạy vite theo yêu cầu đề, nên kiểm logic bằng bảng hành vi mong đợi trong `evidence/`.

Ngoài chỗ trên, tôi đã kiểm: (1) lọc đúng là case-insensitive và có `trim()`; (2) ô tìm nằm phía trên danh sách; (3) các tính năng cũ (Đổi giờ, Hủy lịch) không bị đụng; (4) server không bị sửa cho Việc A; (5) `.gitignore` đã bao `node_modules/` và `server/data.db`.
