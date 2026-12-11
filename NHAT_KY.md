# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: Tô Anh Tuấn
- Lớp: CNTT2
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (xin duyệt từng lệnh terminal và thay đổi tệp)
- Ngày làm: 10/12/2026

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | 9/9 đạt; tình huống hỏng (nếu có): không có |
| Diff | `git status --short`, `git diff --stat` | Agent đã đụng các tệp: chỉ `todo.js` (`M todo.js`; `todo.js \| 19 +++++++++++++++++--`, `1 file changed, 17 insertions(+), 2 deletions(-)`) |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`, `node todo.js list` | `rename` in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`; `list` in `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách` |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Chỉ thay đổi đúng 1 dòng của việc #2 (`-#2 [ ] Gửi lịch demo` thành `+#2 [ ] Gửi lịch demo cho khách`), việc #1 giữ nguyên |

## 2. Quyết định (Chặng 7)

Mỗi điều đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `rename` mới trong `todo.js` đổi tên đúng việc, giữ nguyên số và trạng thái, ghép đủ tên nhiều từ và xử lý đủ 4 trường hợp lỗi | Giữ | Đạt 9/9 tình huống ở `kiem_tra.js`; chạy thật và `git diff --no-index` chỉ đổi đúng tên việc #2 |
| Dòng hướng dẫn cách dùng trong `todo.js` được cập nhật thêm `\| rename <số> <tên mới>` | Giữ | Phản ánh đúng lệnh mới, không ảnh hưởng ba lệnh cũ `add`, `list`, `done` |
| Không thấy chỗ hỏng hay tệp thừa ngoài `todo.js` | Giữ | `git status --short` chỉ hiện `M todo.js`, không có dòng debug thừa hay tệp lạ |

## 3. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 9/9
- Bộ kiểm tra sau khi em xử lý: 9/9
- Agent có sửa tệp nào ngoài `todo.js` không: không
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): không
