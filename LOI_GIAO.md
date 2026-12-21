# Lời giao cho từng bước

Họ tên: Bùi Tuấn Giang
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
Mục tiêu: ...
Bối cảnh: ...
Ràng buộc: ...
Tiêu chí hoàn thành:
- ...
```

## Bước 3

```text
Mục tiêu: ...
Bối cảnh: ...
Ràng buộc: ...
Tiêu chí hoàn thành:
- ...
```
