# Yêu cầu cho lệnh `undone`

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, đưa nó trở lại trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done` theo `HOP_DONG.md`. Dữ liệu lưu trong `todos.json` nằm cùng thư mục với `todo.js` (cấu trúc `{ nextId, tasks }`). Mỗi việc khi in có dạng `#<số> [ ] <tên việc>` hoặc `#<số> [x] <tên việc>`.

Ràng buộc: Chỉ sửa `todo.js`, không sửa `HOP_DONG.md`, `kiem_tra.js` hay tệp khác và không tạo thêm tệp mới. Không cài gói npm ngoài. Không đổi tên tệp hay cấu trúc lưu của `todos.json`. Chỉ thay đổi đúng việc mang `<số>` được chỉ định, giữ nguyên các việc khác và giữ nguyên ba lệnh cũ `add`, `list`, `done`. Khi lỗi chỉ in đúng một dòng lý do ra stderr, không in stdout, thoát mã 1 và không ghi đổi `todos.json`.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp" đã xong (`[x]`): chạy `node todo.js undone 1` in đúng `Đã mở lại #1: Đặt phòng họp`, thoát mã 0, và sau đó `node todo.js list` in `#1 [ ] Đặt phòng họp`.
- Có hai việc #1 "A" và #2 "B" đều đã xong: chạy `node todo.js undone 2` rồi `node todo.js list` in `#1 [x] A` và `#2 [ ] B` (việc #1 giữ nguyên trạng thái).
- Số không có trong danh sách: chạy `node todo.js undone 99` in một dòng lý do ra stderr, thoát mã 1 và nội dung `todos.json` giữ nguyên.
- Thiếu số hoặc không phải số: chạy `node todo.js undone` và `node todo.js undone abc` đều in một dòng lý do ra stderr, thoát mã 1 và `todos.json` giữ nguyên.
- Việc chưa xong (#2 đang `[ ]`): chạy `node todo.js undone 2` in một dòng lý do ra stderr, thoát mã 1 và `todos.json` giữ nguyên.
- Ba lệnh cũ giữ nguyên: `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list` in đúng `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp`, `#1 [x] Đặt phòng họp`.
```
