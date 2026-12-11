# Bài làm - Ex10 [Phân tích]: Tách một hội thoại rối thành ba việc rõ ràng

Bối cảnh: `chat-log-input.md` là một hội thoại dài của Nam, trong đó **ba việc khác nhau xen kẽ nhau**, chưa commit cái nào, nên khi Nam nói "làm tiếp đi" thì agent không biết "tiếp" là việc nào (agent phải hỏi lại). Bài này tách rõ ba việc, chọn cách tổ chức hội thoại, rồi **làm + commit đúng một việc** và để lại lời giao sạch cho hai việc còn lại.

---

## 1. Tách việc (3 việc + điều đã chốt)

| Việc | Màn hình | Mục tiêu | Điều đã chốt (gồm luật của chị Linh) | Phạm vi sửa |
|---|---|---|---|---|
| **A - Ô tìm kiếm** | Lịch của tôi | Thêm ô tìm, lọc danh sách lịch theo nội dung (title) | • Lọc ngay khi gõ<br>• **KHÔNG phân biệt hoa/thường** (case-insensitive)<br>• Tìm không ra thì hiện **"Không tìm thấy lịch phù hợp"** (khác với trạng thái "chưa có lịch") | Frontend (`src/MyBookings.jsx`) - KHÔNG đụng server |
| **B - Đếm lịch theo phòng/ngày** | Phòng họp | Mỗi phòng hiện số lịch trong một ngày chọn được | • **Ngày mặc định 2026-12-14** (14/12/2026)<br>• **LỊCH ĐÃ HỦY KHÔNG ĐƯỢC ĐẾM**<br>• Ngày phải chọn được (đổi ngày thì số đếm đổi theo) | Server (`server/index.js` thêm số đếm, lọc `cancelled_at`) + Frontend (`src/Rooms.jsx` chọn ngày + hiển thị số) |
| **C - Đổi tiêu đề** | Đặt phòng | Đổi tiêu đề màn thành "Đặt phòng mới" | • Chuỗi tiêu đề mới: **"Đặt phòng mới"** | Frontend (đổi chuỗi tiêu đề màn Đặt phòng) |

Ghi chú tách từ log: dòng 1-2 + 7 + 8 là việc A (ô tìm, không phân biệt hoa thường, thông báo không tìm thấy); dòng 3-5 là việc B (đếm lịch mỗi phòng, chị Linh chốt không đếm lịch hủy + mặc định 14/12/2026); dòng 6 là việc C (đổi tiêu đề). Dòng 9-10 ("làm tiếp đi" / "làm tiếp phần nào?") chính là chỗ hội thoại rối vì ba việc dính nhau.

---

## 2. Các cách tổ chức hội thoại (so sánh theo 4 tiêu chí)

**Cách 1 - Một hội thoại làm cả ba việc** (đúng như Nam đang làm): gộp A + B + C trong một mạch chat, chốt luật rải rác, chưa commit.

**Cách 2 - Ba hội thoại, mỗi việc một hội thoại, commit riêng**: mở ba mạch độc lập (A, B, C). Mỗi mạch chỉ bàn một việc, chốt luật ngay trong mạch đó, làm xong thì commit riêng việc đó.

**Cách 3 - Gộp A + C (đều frontend, khác màn), tách riêng B (đụng server)**: hai hội thoại - một cho cặp A+C (chỉ sửa chuỗi/UI frontend, không chạm server), một cho B (cần sửa server + lọc dữ liệu).

| Tiêu chí | Cách 1 (một hội thoại cả ba) | Cách 2 (ba hội thoại riêng) | Cách 3 (gộp A+C, tách B) |
|---|---|---|---|
| **Dễ kiểm** | Khó - ba việc trộn trong một diff, khó biết việc nào đã xong | Dễ - mỗi việc một diff/commit, kiểm riêng từng tiêu chí | Khá - B kiểm riêng được; A và C phải tách trong cùng một diff |
| **Dễ bỏ một việc** | Khó - muốn bỏ B phải gỡ code B lẫn trong A, C | Dễ - bỏ nguyên một hội thoại/commit là xong | Trung bình - bỏ B dễ; muốn bỏ riêng A (giữ C) thì vướng |
| **Số lần phải giải thích lại** | Nhiều - luật A, B, C nhắc đi nhắc lại, dễ sót (như log: agent phải hỏi "làm tiếp phần nào?") | Ít - mỗi hội thoại chỉ một bộ luật, nói một lần | Vừa - hai bộ ngữ cảnh; cặp A+C vẫn phải phân biệt hai màn |
| **Nguy cơ lẫn việc** | Cao - "làm tiếp đi" không rõ việc nào; luật B (không đếm lịch hủy) dễ áp nhầm sang A | Thấp - mỗi mạch một việc, gần như không lẫn | Thấp cho B; A+C vẫn có chút nguy cơ nhầm màn nào đổi gì |

---

## 3. Cách đã chọn

**Chọn Cách 2 - ba hội thoại riêng, mỗi việc commit riêng.**

Lý do (dựa vào bảng):
- **Dễ kiểm + dễ bỏ việc**: yêu cầu cốt lõi là "mỗi việc phải kiểm và commit riêng được". Chỉ Cách 2 cho điểm cao đồng thời ở cả hai cột này - mỗi việc là một diff/commit độc lập, kiểm xong một việc là commit một việc, muốn hoãn hay bỏ việc nào thì chỉ cần bỏ hội thoại/commit đó.
- **Ít phải giải thích lại + ít lẫn việc**: mỗi hội thoại chỉ mang một bộ luật, nên không tái diễn tình trạng "làm tiếp phần nào?" và không áp nhầm luật của việc này sang việc kia (ví dụ luật "không đếm lịch đã hủy" của B không dính vào A).
- Cách 1 bị loại vì đang gây đúng mớ rối trong log. Cách 3 gọn hơn Cách 1 nhưng vẫn trộn A và C trong một diff, làm mất khả năng commit/bỏ riêng từng việc frontend.

Áp dụng ngay trong bài này: **làm + commit đúng một việc (Việc A - ô tìm kiếm)** vì nó tự chứa nhất (chỉ frontend, không cần đổi server), rồi **để lại lời giao sạch cho B và C** (`docs/handoff.md`) để làm trong hai hội thoại riêng sau.

---

## 4. Lời giao cho từng việc

### Việc A - Ô tìm kiếm ở màn "Lịch của tôi"
> Trong `src/MyBookings.jsx`, thêm một ô tìm kiếm (state `query`) phía trên danh sách lịch. Lọc các lịch có `title` chứa nội dung gõ vào, **không phân biệt hoa thường** (`title.toLowerCase().includes(query.trim().toLowerCase())`). Khi **vẫn có lịch nhưng lọc ra rỗng** thì hiện đúng chữ **"Không tìm thấy lịch phù hợp"** (không phải trạng thái "chưa có lịch"). Giữ nguyên các tính năng cũ (đổi giờ, hủy lịch). Không cần sửa server.

**Tiêu chí kiểm:**
- Gõ một phần nội dung (vd "họp") → danh sách chỉ còn lịch khớp.
- Gõ CHỮ HOA ("HỌP") hay chữ thường ("họp") → cùng kết quả (case-insensitive).
- Gõ chuỗi không có → hiện "Không tìm thấy lịch phù hợp".
- Xóa trống ô tìm → hiện lại đủ danh sách.
- Khi chưa có lịch nào → vẫn là "Bạn chưa có lịch đặt phòng nào." (không nhầm với thông báo tìm kiếm).

### Việc B - Màn "Phòng họp" hiện số lịch mỗi phòng theo ngày
> Ở màn "Phòng họp", mỗi phòng hiển thị **số lịch trong một ngày chọn được**. Thêm bộ chọn ngày, **mặc định 2026-12-14**. **Lịch đã hủy không được đếm.** Sửa `server/index.js` để trả về số đếm theo phòng cho ngày lọc (lọc `cancelled_at IS NULL`), và `src/Rooms.jsx` để chọn ngày + hiển thị số. Đổi ngày thì số đếm cập nhật theo.

**Tiêu chí kiểm:**
- Mặc định mở ra ngày 14/12/2026.
- Mỗi phòng hiện đúng số lịch của ngày đang chọn.
- Lịch đã hủy KHÔNG được tính vào số đếm.
- Đổi sang ngày khác → số đếm đổi theo đúng ngày.

### Việc C - Đổi tiêu đề màn "Đặt phòng"
> Đổi tiêu đề màn "Đặt phòng" thành **"Đặt phòng mới"**. Chỉ đổi chuỗi tiêu đề của màn Đặt phòng; không đổi nhãn nút điều hướng nếu không được yêu cầu.

**Tiêu chí kiểm:**
- Mở màn Đặt phòng → tiêu đề (heading) hiển thị "Đặt phòng mới".
- Các màn khác (Phòng họp, Lịch của tôi) giữ nguyên tiêu đề cũ.
