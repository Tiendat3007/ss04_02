# Thiết kế: thêm "hạn của việc" cho app Todo

Họ tên: Phạm Huỳnh Tiến Đạt
Lớp: CNTT1

Đọc `HOP_DONG_V2.md` trước. Điền cả bốn mục. Mục 1 và 2 viết **trước khi giao bất cứ việc gì** cho agent.

## 1. Khung tổng cho cả tính năng

Khung này nói về tính năng nhìn từ xa (chưa tách bước). Tiêu chí hoàn thành 6 đến 10 gạch, mỗi gạch là một lệnh cộng kết quả mong đợi, phải có cả dữ liệu cũ và các trường hợp lỗi.

```text
Mục tiêu: Thêm tính năng hạn của việc cho app Todo theo `HOP_DONG_V2.md`: lệnh `add ... --han <YYYY-MM-DD>`, hiển thị hạn trong `list`, và lệnh mới `due [<YYYY-MM-DD>]`.
Bối cảnh: App Todo dòng lệnh chạy bằng Node 22. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done` theo `HOP_DONG.md`. Dữ liệu lưu trong `todos.json` cùng thư mục với `todo.js`. Dữ liệu cũ mẫu nằm ở `mau_du_lieu/todos_cu.json` (các việc chỉ có `id`, `title`, `done`, chưa có trường `due`).
Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm, không thêm tệp mới, không in dòng gỡ lỗi ngoài mẫu hợp đồng. Giữ nguyên hành vi ba lệnh cũ và khả năng đọc dữ liệu cũ không có trường `due`. Ngày luôn ở dạng `YYYY-MM-DD` và phải có thật trên lịch. Lệnh `due` chỉ đọc, không ghi dữ liệu. Khi lỗi phải in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
Tiêu chí hoàn thành:
- `node todo.js add Gửi lịch demo --han 2026-12-21` in `Đã thêm #1: Gửi lịch demo (hạn 2026-12-21)` và lưu trường `due: "2026-12-21"` trong `todos.json`.
- `node todo.js add Việc không hạn` in `Đã thêm #2: Việc không hạn` và đối tượng trong `todos.json` không có khóa `due`.
- Các lệnh lỗi `node todo.js add A --han 20-12-2026`, `node todo.js add A --han 2026-02-30`, `node todo.js add A --han` và `node todo.js add --han 2026-12-20` đều in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Có việc #1 (đã xong, hạn `2026-12-20`) và #2 (chưa xong, không hạn), `node todo.js list` in `#1 [x] A (hạn 2026-12-20)` và `#2 [ ] B`.
- Sao chép `mau_du_lieu/todos_cu.json` thành `todos.json` rồi chạy `node todo.js list` in y nguyên `#1 [ ] Đặt phòng họp`, `#2 [x] Gửi lịch demo`, `#3 [ ] Soát lại báo cáo tuần` và thoát mã 0.
- Có nhiều việc có hạn/không hạn/đã xong, `node todo.js due 2026-12-20` chỉ in việc chưa xong có hạn `<= 2026-12-20`, xếp theo hạn tăng dần rồi số nhỏ trước, thêm `, quá hạn` cho việc có hạn `< 2026-12-20`.
- Không đưa ngày, `node todo.js due` dùng ngày hôm nay theo giờ máy; khi không có việc nào đến hạn thì in `Không có việc đến hạn.` và thoát mã 0.
- `node todo.js due 2026-13-40` in một dòng nêu lý do và thoát mã 1; sau khi chạy `node todo.js due 2026-12-31`, nội dung `todos.json` không thay đổi.
```

## 2. Chia thành ba bước

Mỗi bước phải: (a) làm xong thì app **vẫn chạy được** và kiểm được ngay, (b) nhỏ đủ để đọc hết diff trong vài phút, (c) có lệnh kiểm riêng. Bước sau dựa trên bước trước.

| Bước | Việc làm | Lệnh kiểm (nêu kết quả mong đợi) | Vì sao đặt ở thứ tự này |
|---|---|---|---|
| 1 | Mở rộng hàm `add` để hỗ trợ `--han <YYYY-MM-DD>` ở cuối lệnh, kiểm tra ngày hợp lệ có thật trên lịch và lưu trường `due` (không có `--han` thì không thêm khóa `due`). | `node kiem_tra.js 1` đạt `10/10`; chạy thử `add` có hạn, không hạn, sai định dạng, `2026-02-30` và thiếu ngày sau `--han`. | Xây lớp dữ liệu `due` trước; làm xong app vẫn chạy bình thường với `add`/`list`/`done` cũ và có dữ liệu thật cho bước 2 và bước 3. |
| 2 | Cập nhật hàm `list` để hiển thị thêm `(hạn <ngày>)` cho việc có trường `due`, giữ nguyên định dạng cho việc không có `due` và dữ liệu cũ. | `node kiem_tra.js 2` đạt `14/14`; so bản lưu `list` trên `mau_du_lieu/todos_cu.json` trước và sau phải giống hệt nhau. | Hiển thị tách biệt sau khi đã có cách tạo dữ liệu có `due`; thay đổi nhỏ, dễ kiểm độc lập và xác nhận `done` không làm mất hạn. |
| 3 | Thêm lệnh `due [<YYYY-MM-DD>]` (lọc việc chưa xong có hạn `<= <ngày>`, xếp hạn tăng dần rồi `id` tăng dần, đánh dấu `, quá hạn` nếu hạn `< <ngày>`, dùng ngày hôm nay theo giờ máy nếu không truyền, chỉ đọc). | `node kiem_tra.js 3` đạt `20/20`; chạy thử `due <ngày>`, `due` không tham số, `due` khi rỗng, `due` ngày sai và kiểm `todos.json` không đổi. | Đây là truy vấn tổng hợp cần dữ liệu `due` từ bước 1 và quy ước định dạng từ bước 2; đặt cuối để mỗi bước đều nhỏ và an toàn. |

## 3. Cách giao cho Antigravity cho từng bước

Với mỗi bước chọn **chế độ** (Fast hay Planning) và **mức hỏi trước** (xin duyệt từng lệnh, duyệt từng thay đổi tệp), kèm lý do ngắn. Bước nào dễ lệch hơn thì cần duyệt kỹ hơn.

| Bước | Chế độ | Mức hỏi trước | Lý do |
|---|---|---|---|
| 1 | Planning | Hỏi trước từng thay đổi tệp và từng lệnh | Phải tách `--han` ở cuối lệnh, giữ nguyên tên nhiều từ không nháy và kiểm tra ngày có thật trên lịch (dễ sót trường hợp `2026-02-30`, tên việc rỗng hoặc dữ liệu bị ghi khi lỗi). |
| 2 | Fast | Hỏi trước từng thay đổi tệp | Thay đổi nhỏ, khu trú trong hàm `list()`, không thêm lệnh mới; chỉ cần duyệt kỹ diff để chắc không làm hỏng dữ liệu cũ. |
| 3 | Planning | Hỏi trước từng thay đổi tệp và từng lệnh | Nhiều nhánh logic (lọc chưa xong + có hạn + `<= target`, sắp xếp 2 tiêu chí, gắn `, quá hạn` khi `< target`, lấy ngày hôm nay theo giờ máy, đảm bảo chỉ đọc). |

## 4. Rủi ro đoán trước

Ghi **ít nhất 4 chỗ** bạn đoán agent dễ làm sai hoặc làm thừa trong tính năng này, và cách bạn sẽ phát hiện từng chỗ (lệnh nào, thấy gì). Cuối bài, bạn so với thực tế ở `TONG_KET.md`.

| Chỗ dễ sai | Vì sao tôi đoán vậy | Cách phát hiện (lệnh và kết quả) |
|---|---|---|
| Kiểm tra ngày bằng `new Date('2026-02-30')` không chặt | JavaScript tự cuộn `2026-02-30` sang `2026-03-02` mà không báo lỗi nên agent hay bỏ sót kiểm tra khớp ngược năm/tháng/ngày. | Chạy `node todo.js add "A" --han 2026-02-30` (và `node kiem_tra.js 1`): phải báo 1 dòng lỗi, thoát mã 1 và giữ nguyên `todos.json`. |
| Vẫn ghi `due: null` hoặc `due: undefined` vào `todos.json` khi không có `--han` | Nhiều agent quen tạo object cố định `{ id, title, done, due: due || null }`, vi phạm yêu cầu "không có trường `due`". | Chạy `node kiem_tra.js 1` (tình huống kiểm `!('due' in ds[1])`) và đọc `todos.json` sau lệnh `node todo.js add "B"`. |
| Lấy ngày hôm nay bằng `new Date().toISOString().slice(0, 10)` | Hàm này trả ngày theo UTC, dễ lệch 1 ngày so với giờ máy Việt Nam (UTC+7) vào buổi sáng sớm (00:00–06:59). | Đọc `git diff` hàm lấy ngày hôm nay và chạy `node todo.js due` với một việc có hạn đúng ngày giờ máy. |
| `list` in thừa `(hạn undefined)` hoặc làm sập trên dữ liệu cũ | Khi nối chuỗi mà không kiểm tra `t.due` tồn tại trước, dữ liệu cũ từ `todos_cu.json` sẽ bị lệch mẫu in. | Sao chép `mau_du_lieu/todos_cu.json` sang `todos.json`, chạy `node todo.js list` và so với `ban_luu` bằng `git diff --no-index`: hai tệp phải giống hệt nhau. |
| Tự thêm tệp ngoài phạm vi (`README.md`, file test) hoặc để sót dòng `console.log('DEBUG...')` | Như Bài 4 đã thấy, agent dễ thêm tài liệu/hàm phụ hoặc quên xóa log gỡ lỗi trước khi báo "đã xong". | Chạy `git status --short`, `git diff --stat` và đọc toàn bộ `git diff` của `todo.js` sau mỗi bước. |
