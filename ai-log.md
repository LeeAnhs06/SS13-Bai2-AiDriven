# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Trong `server/index.js` của dự án ex06, phần đọc body JSON đang bị lặp ở ba chỗ: `POST /api/bookings`, hủy lịch (`/cancel`) và đổi giờ (`/reschedule`), mỗi chỗ xử lý body rỗng một kiểu. Hãy tách phần đọc dữ liệu thành một hàm dùng chung. Giữ nguyên hành vi của cả ba đường (nhất là cách xử lý body rỗng khác nhau), không sửa file test, không thêm tính năng, không sửa lỗi khác. | Thêm `readJsonBody(request)` trong `server/index.js` (đọc stream, trả `{ok, empty, value}` hoặc lỗi `Dữ liệu không hợp lệ`), thay ba đoạn lặp bằng hàm này; giữ nguyên cách xử lý body rỗng ở từng đường. | `git diff --stat`: chỉ `server/index.js` đổi, không có file test. `npm test`: 27/27 pass. Chạy `node scripts/capture-responses.js after.txt` rồi `git diff --no-index before.txt after.txt`: exit 0, không khác. Kiểm thêm 214 request khác nhau giữa bản gốc và bản refactor: 0 lệch (sau khi chuẩn hóa `seriesId` ngẫu nhiên). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch. Ba đoạn đọc body được gom vào một hàm dùng chung, hành vi giữ nguyên.
- Phát hiện bằng cách nào: `npm test` 27/27 pass trước và sau; `before.txt` và `after.txt` giống hệt nhau (`git diff --no-index before.txt after.txt` exit 0); kiểm thêm các body rỗng, toàn khoảng trắng, JSON lỗi, `null`, số, chuỗi, mảng và object ở cả ba đường, so sánh bản gốc với bản refactor: 0 khác biệt.
- Đã xử lý và kiểm lại ra sao: Không cần sửa thêm; commit refactor riêng (`refactor: extract shared JSON request body reader`) chỉ chứa `server/index.js`.

Evidence: `evidence/01-before-test.txt`, `evidence/02-before-capture.txt`, `evidence/03-refactor-diff.txt`, `evidence/04-after-test.txt`, `evidence/05-after-capture.txt`, `evidence/06-diff-before-after.txt`, `evidence/07-differential-check.txt`, `evidence/08-git-diff-stat.txt`, `evidence/09-final-test.txt` (27/27 pass), `before.txt`, `after.txt`.
