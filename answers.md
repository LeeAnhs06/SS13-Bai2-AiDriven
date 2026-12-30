# Bài 06 - Gom đoạn đọc dữ liệu bị chép ba lần

## 1. Trước khi đổi

| Lệnh | Kết quả |
|---|---|
| `npm test` | exit 0; tests 27, pass 27, fail 0 (`evidence/01-before-test.txt`) |
| `node scripts/capture-responses.js before.txt` | exit 0; `Recorded 15 responses to before.txt` (`evidence/02-before-capture.txt`) |

`before.txt` ghi lại 15 phản hồi của API, trong đó có các body đặc biệt: rỗng, `{bad`, `null`, JSON hợp lệ và các request hủy/đổi giờ.

## 2. Hàm dùng chung

- Thêm `readJsonBody(request)` trong `server/index.js` (gần `send`) để đọc stream và parse JSON một lần cho cả ba đường.
- Kết quả trả về: `{ok: true, empty: true, value: undefined}` khi body rỗng/toàn khoảng trắng; `{ok: true, empty: false, value: <JSON đã parse>}` khi JSON hợp lệ; `{ok: false, error: 'Dữ liệu không hợp lệ'}` khi JSON lỗi.
- Ba đường gọi chung hàm nhưng vẫn giữ đúng cách xử lý body rỗng cũ:
  - `POST /api/bookings`: body rỗng vẫn trả `400 {"error":"Dữ liệu không hợp lệ"}` (như trước đây `JSON.parse('')` ném lỗi); `null` vẫn trả `400 {"error":"Thông tin chưa hợp lệ"}`.
  - `PATCH|POST /api/bookings/:id/cancel`: body rỗng vẫn mặc định `scope = 'single'`.
  - `PATCH /api/bookings/:id/reschedule`: body rỗng vẫn thành `payload = {}` nên trả `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}`.

## 3. Sau khi đổi và kiểm chứng

| Kiểm tra | Kết quả |
|---|---|
| `npm test` | exit 0; tests 27, pass 27, fail 0 (`evidence/04-after-test.txt`) |
| `node scripts/capture-responses.js after.txt` | exit 0; `Recorded 15 responses to after.txt` (`evidence/05-after-capture.txt`) |
| `git diff --no-index before.txt after.txt` | exit 0; không có dòng khác nhau (`evidence/06-diff-before-after.txt`) |
| Kiểm thêm ngoài `before.txt`/`after.txt` | 214 request (body rỗng, khoảng trắng, JSON lỗi, `null`, số, chuỗi, mảng, object; đủ 3 đường, cả `POST` hủy) so bản gốc với bản refactor: 0 lệch (`evidence/07-differential-check.txt`; chỉ chuẩn hóa `seriesId` ngẫu nhiên) |
| `git diff --stat` của commit refactor | chỉ `server/index.js`: 22 dòng thêm, 27 dòng bớt; không có file test nào đổi (`evidence/08-git-diff-stat.txt`, `evidence/03-refactor-diff.txt`) |

## 4. Commit

- `test: capture baseline responses before refactor` — chỉ thêm `before.txt` và evidence trước khi đổi.
- `refactor: extract shared JSON request body reader` — commit riêng, chỉ sửa `server/index.js`.
- Không sửa file test, không thêm tính năng, không sửa lỗi khác.
