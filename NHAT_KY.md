# Nhật ký Bài tổng hợp: hạn của việc

- Họ tên: Phạm Huỳnh Tiến Đạt
- Lớp: CNTT1
- Ngày làm: 21/12/2026

Mỗi bước điền một khối. Cột "Quyết định" chỉ ghi Giữ, Sửa hoặc Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

## Bước 1: add có hạn

- Chế độ và mức hỏi trước đã dùng: Planning; hỏi trước từng thay đổi tệp và từng lệnh (đúng theo `THIET_KE.md`).

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 1` | 10/10 đạt; hỏng (nếu có): không có. |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ `M todo.js` (`1 file changed, 34 insertions(+)`). |
| Chạy thật | `node todo.js add Đặt phòng họp --han 2026-12-20`; `node todo.js add Việc thường`; `node todo.js add Sai ngày --han 2026-02-30` | Lần 1 in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` (mã 0, có `due`); lần 2 in `Đã thêm #2: Việc thường` (mã 0, không có `due`); lần 3 in `Ngày hạn không có thật trên lịch: "2026-02-30".` (mã 1, `todos.json` giữ nguyên). |
| Bản lưu | `git diff --no-index ../ban_luu_b1.txt ../ban_sau_b1.txt` | Không có khác biệt (mã thoát 0). |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `isValidDate(str)` kiểm định dạng `YYYY-MM-DD` và khớp ngược năm/tháng/ngày qua `Date.UTC` | Giữ | Tránh lỗi JavaScript tự cuộn ngày `2026-02-30` sang tháng 3. |
| `add(args)` tách `--han` bằng `lastIndexOf('--han')`, báo lỗi khi thiếu/thừa tham số sau `--han` hoặc tên rỗng | Giữ | Đảm bảo `--han <ngày>` ở cuối lệnh, tên nhiều từ không nháy vẫn đủ tên và không ghi dữ liệu khi lỗi. |
| Không có `--han` vẫn tạo `{ id, title, done: false }` không chứa khóa `due` | Giữ | Khớp đúng hợp đồng và `node kiem_tra.js 1` (`!('due' in ds[1])`). |
| Chỉ sửa `todo.js`, không chạm `list()`, `done()` hay thêm tệp/log thừa | Giữ | Đúng phạm vi Bước 1 và bản lưu `todos_cu.json` không đổi. |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 10/10 | Sau khi xử lý: 10/10

## Bước 2: list hiện hạn

- Chế độ và mức hỏi trước đã dùng: Fast; hỏi trước từng thay đổi tệp (đúng theo `THIET_KE.md`).

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 2` | 14/14 đạt; hỏng (nếu có): không có. |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ `M todo.js` (`1 file changed, 2 insertions(+), 1 deletion(-)`). |
| Chạy thật | `node todo.js add "Nộp slide" --han 2026-12-20`; `node todo.js add "Đọc tài liệu"`; `node todo.js done 1`; `node todo.js list` | `list` in `#1 [x] Nộp slide (hạn 2026-12-20)` và `#2 [ ] Đọc tài liệu` (mã 0); trường `"due": "2026-12-20"` vẫn còn trong `todos.json`. |
| Bản lưu | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` | Không có khác biệt (mã thoát 0). |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ nối ` (hạn ${t.due})` khi `t.due` có giá trị | Giữ | Dữ liệu cũ không có trường `due` in y nguyên như trước, không bị `(hạn undefined)`. |
| Thay đổi khu trú đúng trong hàm `list()`, không chạm `add()`/`done()` | Giữ | Đúng phạm vi Bước 2, `done` giữ nguyên trường `due` và diff cực gọn (2 dòng thêm, 1 dòng sửa). |
| Không phát sinh tệp lạ hay dòng gỡ lỗi | Giữ | `git status --short` chỉ hiện `M todo.js`. |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 14/14 | Sau khi xử lý: 14/14

## Bước 3: lệnh due

- Chế độ và mức hỏi trước đã dùng: Planning; hỏi trước từng thay đổi tệp và từng lệnh (đúng theo `THIET_KE.md`).

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` | 20/20 đạt; hỏng (nếu có): không có. |
| Diff | `git status --short`, `git diff --stat` | Agent đụng các tệp: chỉ `M todo.js` (`1 file changed, 35 insertions(+), 2 deletions(-)`). |
| Chạy thật | `node todo.js due 2026-12-20`; `node todo.js due`; `node todo.js due 2026-13-40` | `due 2026-12-20` in `#1 [ ] Nộp báo cáo (hạn 2026-12-18, quá hạn)` và `#2 [ ] Họp nhóm (hạn 2026-12-20)`; `due` (hôm nay `2026-12-21`) in thêm `#4 [ ] Đặt vé (hạn 2026-12-21)` và đổi `#2` thành `, quá hạn`; `due 2026-13-40` in `Ngày không có thật trên lịch: "2026-13-40".` (mã 1); `todos.json` không đổi (`TODOS_UNCHANGED=True`). |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | Không có khác biệt (mã thoát 0). |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Dùng `todayLocal()` với `getFullYear()`, `getMonth() + 1`, `getDate()` | Giữ | Đúng giờ máy cục bộ, tránh lệch ngày do UTC của `toISOString()`. |
| Lọc `!t.done && typeof t.due === 'string' && t.due !== '' && t.due <= target` và sắp xếp `due` tăng dần rồi `id` tăng dần | Giữ | Loại đúng việc đã xong/không hạn và tuân thủ đúng thứ tự sắp xếp hợp đồng. |
| Dùng lại hàm `isValidDate()` từ Bước 1 cho `<ngày>` của `due`, không gọi `save()` | Giữ | Không lặp logic kiểm ngày và bảo đảm `due` chỉ đọc. |
| Đăng ký `due` vào `commands` và cập nhật dòng hướng dẫn cách dùng | Giữ | Đồng nhất với cấu trúc hiện có của `todo.js`, không thêm tệp hay log thừa. |

Số lượt gửi cho agent: 1 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: 20/20 | Sau khi xử lý: 20/20
