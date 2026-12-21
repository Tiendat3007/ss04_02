# Nhật ký Bài tổng hợp: hạn của việc

- Họ tên: Bùi Tuấn Giang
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

- Chế độ và mức hỏi trước đã dùng: ...

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 2` | ... |
| Diff | ... | ... |
| Chạy thật | ... | ... |
| Bản lưu | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` | ... |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| ... | ... | ... |

Số lượt gửi cho agent: ... | Số lần quay lui: ... | Bộ kiểm tra ngay khi agent báo xong: .../... | Sau khi xử lý: .../...

## Bước 3: lệnh due

- Chế độ và mức hỏi trước đã dùng: ...

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` | ... |
| Diff | ... | ... |
| Chạy thật | ... | ... |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | ... |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| ... | ... | ... |

Số lượt gửi cho agent: ... | Số lần quay lui: ... | Bộ kiểm tra ngay khi agent báo xong: .../... | Sau khi xử lý: .../...
