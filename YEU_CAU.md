# Yêu cầu cho lệnh `rename`

Họ tên: Tô Anh Tuấn
Lớp: CNTT2

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` vào app Todo để đổi tên một việc đã có, giữ nguyên số và trạng thái xong/chưa xong, rồi in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`.

Bối cảnh: App Todo dòng lệnh chạy bằng Node 22 (JavaScript, chỉ dùng mô-đun có sẵn của Node). Tệp chạy chính là `todo.js` ở thư mục gốc, hiện có ba lệnh `add "<tên việc>"`, `list`, và `done <số>`. Dữ liệu lưu trong `todos.json` cùng thư mục với `todo.js`. Khi chạy `list`, mỗi việc in dạng `#<số> [ ] <tên việc>` (chưa xong) hoặc `#<số> [x] <tên việc>` (đã xong). Khi lệnh lỗi, app in một dòng nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi tên tệp hay cấu trúc lưu của `todos.json`. Chỉ đổi tên đúng việc được chỉ định, giữ nguyên số, trạng thái xong/chưa xong và các việc khác. Tên mới nhiều từ không có dấu nháy vẫn phải ghép đủ. Không làm thay đổi hành vi của ba lệnh cũ `add`, `list`, `done`.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp" đã xong (`[x]`) và #2 "Gửi lịch demo" chưa xong (`[ ]`): chạy `node todo.js rename 1 "Đặt phòng họp lớn"` in `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp lớn` (mã thoát 0); chạy `node todo.js list` hiện `#1 [x] Đặt phòng họp lớn` và `#2 [ ] Gửi lịch demo` (giữ nguyên số, trạng thái và việc #2).
- Tên mới nhiều từ không có dấu nháy: chạy `node todo.js rename 2 Gửi lịch demo cho khách` in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách` và `node todo.js list` hiện `#2 [ ] Gửi lịch demo cho khách`.
- Số không hợp lệ: chạy `node todo.js rename abc "Tên mới"` in một dòng nêu lý do, thoát mã 1, nội dung `todos.json` không đổi.
- Số không có trong danh sách: với danh sách chỉ có việc #1 và #2, chạy `node todo.js rename 99 "Tên mới"` in một dòng nêu lý do, thoát mã 1, nội dung `todos.json` không đổi.
- Thiếu tên mới: chạy `node todo.js rename 1` in một dòng nêu lý do, thoát mã 1, nội dung `todos.json` không đổi.
- Tên mới rỗng: chạy `node todo.js rename 1 "   "` in một dòng nêu lý do, thoát mã 1, nội dung `todos.json` không đổi.
- Ba lệnh cũ giữ nguyên: chạy `node todo.js add "Viết báo cáo"`, `node todo.js done 3`, `node todo.js list` in đúng mẫu và cập nhật đúng như hợp đồng hiện tại.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng với kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
