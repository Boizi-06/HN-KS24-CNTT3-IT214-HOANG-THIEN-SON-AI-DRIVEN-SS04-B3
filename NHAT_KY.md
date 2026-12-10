# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Hoàng Thiên Sơn
- Lớp: HN-K24-CNTT3
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (hỏi trước khi chạy lệnh terminal và trước khi sửa tệp)
- Ngày làm: 2026-12-10

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Kiểm tra mốc ban đầu | `node kiem_tra.js` | `5/8 tình huống đạt.` (hỏng 3 tình huống của lệnh `undone` chưa viết) |
| Kiểm hình thức khung | `node ../../bai2/kiem_khung.js YEU_CAU.md 4 6` | Mọi dòng `ĐẠT` (`Hình thức khung ổn.`) |
| Trước khi giao: bản lưu | `node todo.js add "Đặt phòng họp" && node todo.js add "Gửi lịch demo" && node todo.js done 1 && node todo.js list > ../ban_luu.txt` | Lưu thành công 2 dòng: `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Xem agent đã sửa gì | `git status --short` và `git diff --stat` | `M todo.js`; `todo.js \| 16 ++++++++++++++--` (`1 file changed, 14 insertions(+), 2 deletions(-)`) |
| Chạy thật trường hợp đúng | `node todo.js undone 1 && node todo.js list` | `Đã mở lại #1: Đặt phòng họp`, tiếp theo `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Chạy thật trường hợp lỗi | `node todo.js undone 2` | `Việc #2 chưa được đánh dấu xong.` (mã thoát `1`, dữ liệu không đổi) |
| Sau khi agent xong: bản sau | `node todo.js done 1 && node todo.js list > ../ban_sau.txt` | `Đã xong #1: Đặt phòng họp`, ghi lại danh sách vào `../ban_sau.txt` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát `0`, hai bản giống hệt nhau) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` trước và ngay sau khi agent sửa `todo.js` | Tăng từ `5/8` lên `8/8 tình huống đạt`: đạt cả lệnh cũ `add`/`list`/`done`, mở lại đúng việc, không ảnh hưởng việc khác và đủ 4 tình huống lỗi (số không có, không phải số, thiếu số, việc chưa xong) |
| Diff (tệp nào bị đổi) | Chạy `git status --short`, `git diff --stat` và đọc diff trong `todo.js` | Chỉ có duy nhất `todo.js` thay đổi (`+14/-2` dòng): thêm hàm `undone`, thêm `undone` vào `commands` và bổ sung `\| undone <số>` vào chuỗi hướng dẫn; không sửa `HOP_DONG.md`, `kiem_tra.js`, không thêm tệp lạ hay gói ngoài |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 2`, rồi `node todo.js done 1` và so `../ban_luu.txt` với `../ban_sau.txt` | `undone 1` in đúng `Đã mở lại #1: Đặt phòng họp` và đổi `#1` thành `[ ]`; `undone 2` báo đúng 1 dòng `Việc #2 chưa được đánh dấu xong.` với mã thoát `1`; `git diff --no-index ../ban_luu.txt ../ban_sau.txt` không in gì |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng: chỉ sửa đúng `todo.js`, không thêm tệp lạ hay dòng debug, không sửa `HOP_DONG.md` | Giữ | `git status --short` chỉ hiện `M todo.js` và `git diff --stat` chỉ `+14/-2` dòng đúng phạm vi khung `YEU_CAU.md` |
| Hàm `undone(args)` kiểm tra số hợp lệ, tìm việc, kiểm tra `task.done`, đổi `done = false`, lưu `todos.json` và in `Đã mở lại #<số>: <tên việc>` | Giữ | Đạt 8/8 tình huống trong `node kiem_tra.js` và khớp hoàn toàn khi chạy tay (`undone 1`, `undone 2`) |
| Ba lệnh cũ `add`, `list`, `done` và dòng hướng dẫn thêm `\| undone <số>` | Giữ | Tình huống 1 của `kiem_tra.js` đạt và `git diff --no-index ../ban_luu.txt ../ban_sau.txt` không có khác biệt nào |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không

## 5. Kết quả `git log --oneline`

```text
<HEAD> Thêm lệnh undone
4e0e5df Yêu cầu: lệnh undone
7baec6e Điểm xuất phát
```
