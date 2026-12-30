# Lời giao cho từng bước

Họ tên: Phạm Huỳnh Tiến Đạt
Lớp: CNTT1

Mỗi bước một khung bốn phần, nhỏ hơn khung tổng ở `THIET_KE.md`. Khung bước sau phải nói rõ bước trước đã xong những gì (đó là phần Bối cảnh của nó). Tiêu chí mỗi bước 3 đến 6 gạch. Commit khung của bước **trước khi giao** (`Yêu cầu bước K`); đã commit thì không sửa khối `text` đó nữa, câu sửa gửi thêm cho agent thì ghi vào nhật ký.

## Bước 1

```text
Mục tiêu: Mở rộng lệnh `add` trong `todo.js` để hỗ trợ tùy chọn `--han <YYYY-MM-DD>` nằm ở cuối lệnh và lưu trường `due` vào `todos.json`.
Bối cảnh: App Todo chạy bằng Node 22, tệp chính là `todo.js` ở thư mục gốc với ba lệnh `add`, `list`, `done` theo `HOP_DONG.md`. Dữ liệu lưu tại `todos.json` cùng thư mục. Chưa có thay đổi nào từ các bước trước; mục `list`, `done` và `commands` hiện giữ nguyên.
Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm, không thêm tệp mới, không in dòng gỡ lỗi ngoài mẫu hợp đồng. Chưa sửa `list()`, `done()` hay thêm lệnh `due`. Khi không có `--han`, việc mới không được có khóa `due`. Ngày phải đúng định dạng `YYYY-MM-DD` và có thật trên lịch; khi lỗi phải in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
Tiêu chí hoàn thành:
- `node todo.js add Đặt phòng họp --han 2026-12-20` in `Đã thêm #1: Đặt phòng họp (hạn 2026-12-20)` và lưu `due: "2026-12-20"` trong `todos.json`.
- `node todo.js add Gửi lịch demo --han 2026-12-21` (tên nhiều từ không nháy) in `Đã thêm #2: Gửi lịch demo (hạn 2026-12-21)`.
- `node todo.js add Việc thường` in `Đã thêm #3: Việc thường` và đối tượng trong `todos.json` không có khóa `due`.
- `node todo.js add A --han 20-12-2026` và `node todo.js add A --han 2026-02-30` đều in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- `node todo.js add A --han` và `node todo.js add --han 2026-12-20` đều in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
```

## Bước 2

```text
Mục tiêu: Cập nhật lệnh `list` trong `todo.js` để hiển thị thêm `(hạn <ngày>)` cho việc có trường `due`, giữ nguyên cách in việc không có hạn và dữ liệu cũ.
Bối cảnh: App Todo chạy bằng Node 22 tại `todo.js`. Bước 1 đã hoàn thành: lệnh `add` đã hỗ trợ `--han <YYYY-MM-DD>`, kiểm tra ngày lịch thật và lưu trường `due` vào `todos.json` (việc không có `--han` thì không có khóa `due`). Dữ liệu cũ mẫu nằm ở `mau_du_lieu/todos_cu.json` và không có khóa `due`.
Ràng buộc: Chỉ sửa `todo.js` (khu trú trong hàm `list()`). Không cài gói npm, không thêm tệp mới, không in dòng gỡ lỗi. Không sửa hành vi `add()` và `done()`, chưa thêm lệnh `due`. Việc đã xong khi `done` vẫn phải giữ nguyên trường `due`.
Tiêu chí hoàn thành:
- Có việc #1 có hạn `2026-12-20` và #2 không hạn, `node todo.js list` in đúng `#1 [ ] A (hạn 2026-12-20)` và `#2 [ ] B`.
- Sau khi `node todo.js done 1`, `node todo.js list` in `#1 [x] A (hạn 2026-12-20)` và không làm mất trường `due` trong `todos.json`.
- Chép `mau_du_lieu/todos_cu.json` sang `todos.json` rồi chạy `node todo.js list` in đúng 3 dòng cũ `#1 [ ] Đặt phòng họp`, `#2 [x] Gửi lịch demo`, `#3 [ ] Soát lại báo cáo tuần` và thoát mã 0.
- Khi chưa có việc nào, `node todo.js list` vẫn in `Chưa có việc nào.` và thoát mã 0.
```

## Bước 3

```text
Mục tiêu: Thêm lệnh `due [<YYYY-MM-DD>]` vào `todo.js` để liệt kê các việc chưa xong, có hạn nhỏ hơn hoặc bằng ngày đích (mặc định là ngày hôm nay của máy).
Bối cảnh: App Todo chạy bằng Node 22 tại `todo.js`. Bước 1 đã hoàn thành (`add ... --han <YYYY-MM-DD>`, hàm `isValidDate`, lưu trường `due`). Bước 2 đã hoàn thành (`list` hiện `(hạn <ngày>)` cho việc có `due` và giữ nguyên dữ liệu cũ). `commands` hiện có `{ add, list, done }`.
Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm, không thêm tệp mới, không in dòng gỡ lỗi ngoài mẫu. Lệnh `due` chỉ đọc, không được gọi `save()` hay làm thay đổi `todos.json`. Lấy ngày hôm nay theo giờ máy (`getFullYear`, `getMonth`, `getDate`), không dùng `toISOString()`. Giữ nguyên hành vi `add`, `list`, `done` và dữ liệu cũ. Khi `<ngày>` sai định dạng hoặc không có thật phải in một dòng nêu lý do ra stderr và thoát mã 1.
Tiêu chí hoàn thành:
- Có việc #1 (hạn `2026-12-18`), #2 (hạn `2026-12-20`), #4 (hạn `2026-12-18`), việc không hạn và việc đã xong, `node todo.js due 2026-12-20` in đúng thứ tự `#1 [ ] ... (hạn 2026-12-18, quá hạn)`, `#4 [ ] ... (hạn 2026-12-18, quá hạn)`, `#2 [ ] ... (hạn 2026-12-20)`.
- `node todo.js due 2026-12-31` không in việc đã xong và không in việc không có hạn.
- Khi không có việc nào đến hạn, `node todo.js due 2026-12-01` in `Không có việc đến hạn.` và thoát mã 0.
- Không truyền ngày, `node todo.js due` dùng ngày hôm nay theo giờ máy và chỉ in các việc chưa xong có hạn nhỏ hơn hoặc bằng hôm nay.
- `node todo.js due 2026-13-40` và `node todo.js due abc` đều in một dòng nêu lý do ra stderr và thoát mã 1; sau khi chạy `node todo.js due 2026-12-31`, `todos.json` không đổi.
```
