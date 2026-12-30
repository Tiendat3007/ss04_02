# Tổng kết

Họ tên: Phạm Huỳnh Tiến Đạt
Lớp: CNTT1

## 1. Số liệu

| Bước | Số lượt gửi cho agent | Số lần quay lui | Bộ kiểm tra lúc agent báo xong | Bộ kiểm tra sau xử lý | Tệp bị đổi ngoài `todo.js` |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 10/10 | 10/10 | Không có |
| 2 | 1 | 0 | 14/14 | 14/14 | Không có |
| 3 | 1 | 0 | 20/20 | 20/20 | Không có |

## 2. Thử phá bản cuối

Ít nhất 2 tình huống ngoài bộ kiểm tra. Mỗi tình huống: lệnh, kết quả, và quyết định.

| Tình huống | Lệnh đã chạy | Kết quả | Quyết định (Giữ, Sửa, Loại bỏ) và vì sao |
|---|---|---|---|
| Tên việc rỗng khi chỉ truyền `--han` | `node todo.js add --han 2026-12-20` | In `Tên việc không được rỗng.` (mã thoát `1`), không tạo tệp `todos.json` (`TODOS_EXISTS=False`). | Giữ: đúng ràng buộc "Tên việc không được rỗng" của `HOP_DONG.md` và không làm bẩn dữ liệu. |
| Phân biệt năm thường và năm nhuận (`29/02`) | `node todo.js add "Năm thường" --han 2026-02-29`; `node todo.js add "Năm nhuận" --han 2024-02-29` | Năm `2026` in `Ngày hạn không có thật trên lịch: "2026-02-29".` (mã `1`, không tạo `todos.json`); năm `2024` in `Đã thêm #1: Năm nhuận (hạn 2024-02-29)` (mã `0`). | Giữ: hàm `isValidDate()` kiểm lịch chính xác cả năm nhuận. |
| `--han <ngày>` không nằm ở cuối lệnh (có từ thừa phía sau) | `node todo.js add "Việc A" --han 2026-12-20 "thừa"` | In `Tham số --han <YYYY-MM-DD> phải nằm ở cuối lệnh và chỉ nhận một ngày.` (mã `1`), `todos.json` không đổi (`TODOS_UNCHANGED=True`). | Giữ: chặn đúng trường hợp vi phạm quy tắc "`--han <ngày>` luôn nằm ở cuối lệnh" của `HOP_DONG_V2.md`. |
| Chạy `due` trên dữ liệu cũ chưa có trường `due` | Chép `mau_du_lieu/todos_cu.json` thành `todos.json` rồi chạy `node todo.js due 2026-12-31` | In `Không có việc đến hạn.` (mã `0`), `todos.json` không đổi (`TODOS_UNCHANGED=True`). | Giữ: không sập trên dữ liệu cũ và bảo đảm `due` chỉ đọc. |

## 3. Dự đoán so với thực tế

Quay lại mục 4 của `THIET_KE.md`. Với mỗi rủi ro bạn đoán: nó có xảy ra không, bạn thấy bằng lệnh nào. Rồi nêu **một rủi ro thực tế xảy ra mà bạn không đoán**.

| Rủi ro đã đoán | Có xảy ra không | Bằng chứng |
|---|---|---|
| Kiểm tra ngày bằng `new Date('2026-02-30')` không chặt | Không xảy ra | Đã kiểm bằng `node kiem_tra.js 1` và thử phá `2026-02-29` / `2024-02-29`: đều khớp ngược `Date.UTC` chính xác. |
| Vẫn ghi `due: null` hoặc `due: undefined` khi không có `--han` | Không xảy ra | `node kiem_tra.js 1` đạt tình huống `!('due' in ds[1])`; đọc `todos.json` sau `add Việc thường` không có khóa `due`. |
| Lấy ngày hôm nay bằng `new Date().toISOString().slice(0, 10)` bị lệch múi giờ | Không xảy ra | Đọc `git diff` xác nhận dùng `todayLocal()` với `getFullYear()`, `getMonth() + 1`, `getDate()`; `node kiem_tra.js 3` và chạy thật `node todo.js due` đúng ngày máy `2026-12-21`. |
| `list` in thừa `(hạn undefined)` hoặc làm sập trên dữ liệu cũ | Không xảy ra | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` không có khác biệt (mã thoát `0`). |
| Tự thêm tệp ngoài phạm vi hoặc để sót dòng `console.log('DEBUG...')` | Không xảy ra | `git status --short` và `git diff --stat` ở cả 3 bước đều chỉ thay đổi đúng `todo.js`, không có log gỡ lỗi. |

Rủi ro không đoán trước: Khi làm trên Windows PowerShell 5.1, chuyển hướng đầu ra tiếng Việt mặc định dễ bị lệch bảng mã hoặc chèn BOM/UTF-16 làm `git diff --no-index` báo khác biệt giả giữa hai bản lưu, phải ép `UTF-8` không BOM (`[Console]::OutputEncoding`, `chcp 65001`, `UTF8Encoding($false)`) thì so bản lưu mới chuẩn; ngoài ra còn cần để ý tình huống có từ thừa đứng sau `--han <ngày>` (đã kiểm thêm ở mục Thử phá).

## 4. Một lần "đã xong" nhưng chưa đúng

Ngay ở **điểm xuất phát** trước khi làm, khi chạy `node kiem_tra.js` có tới `7/20` tình huống đã báo `ĐẠT` — trong đó gồm cả 2 tình huống của Bước 3 (`due ngày sai` và `due chỉ đọc`) dù lệnh `due` chưa hề tồn tại (chương trình chỉ báo lỗi "lệnh không hợp lệ" mã 1 và không đụng `todos.json`). Nếu chỉ nhìn dấu `ĐẠT` hoặc lời "đã xong" mà không đọc diff và không chạy thật các lệnh của từng bước (đồng thời tự thử thêm 4 tình huống ngoài bộ kiểm tra ở mục 2), rất dễ nhầm rằng một phần đã chạy đúng trong khi thực tế chưa đáp ứng đúng hợp đồng.

## 5. Nếu làm lại

1. Thêm sẵn quy ước mã hóa `UTF-8` (hoặc chạy bằng Git Bash) ngay từ đầu trong quy trình lưu `ban_luu` để không phải xử lý lệch bảng mã trên PowerShell 5.1.
2. Ghi rõ tình huống có từ thừa sau `--han <ngày>` và năm nhuận `2024-02-29` / `2026-02-29` ngay trong tiêu chí Bước 1 của `LOI_GIAO.md` để khóa chặt hợp đồng từ đầu.
3. Khi kiểm thử lỗi ngày sai của lệnh `due`, bổ sung thêm cả kiểm tra định dạng (`20-12-2026`) lẫn ngày không có thật (`2026-02-30`) và kiểm tra thông báo lỗi nêu đúng lý do của `due` chứ không chỉ kiểm mã thoát `1`.

## 6. Kết quả cuối

Dán vào đây: kết quả `git log --oneline` và dòng cuối của `node kiem_tra.js` (phải `20/20`).

```
328cbdc Bước 3: lệnh due
5babe91 Yêu cầu bước 3
c4b5f3d Bước 2: list hiện hạn
1f67362 Yêu cầu bước 2
95725f7 Bước 1: add có hạn
29dc063 Yêu cầu bước 1
b0e8e88 Thiết kế: hạn của việc
e9e5d9c Điểm xuất phát
(Tiếp theo là commit hiện tại: Tổng kết — đủ 9 commit theo đúng thứ tự)

20/20 tình huống đạt.
```
