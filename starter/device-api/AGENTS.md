# AGENTS.md — device-api

## Lệnh

- `npm start`: chạy API mượn thiết bị tại http://localhost:3000 (chỉ kiểm có trong package.json khi tự kiểm).
- `npm test`: chạy toàn bộ kiểm thử tự động trong thư mục test.
- `node scripts/check_names.js`: kiểm tra quy ước đặt tên tệp, đường dẫn route và tên hàm xử lý.
- `npm run check`: lệnh kiểm đầy đủ (chạy test và kiểm tên); bắt buộc phải qua lệnh này trước khi báo xong.

## Cấu trúc thư mục

- `src/server.js`: khởi tạo HTTP server và khai báo bảng `routes`.
- `src/routes/devices.js`: các hàm xử lý route của thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị (`readDevices`, `writeDevices`).
- `src/lib/text.js`: hàm xử lý mã và tên dùng chung (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả JSON và đọc thân yêu cầu (`reply`, `replyError`, `readBody`).
- `scripts/check_names.js`: script kiểm tra quy ước đặt tên của nhóm.
- `data/devices.json`: sổ mượn thiết bị thật của nhóm.
- `test/`: các tệp kiểm thử (`test/devices.test.js`, `test/text.test.js`, `test/start_server.js`).

## Quy ước code

- Tên tệp nguồn và tệp test viết chữ thường, nối bằng dấu gạch dưới (`_`), ví dụ `device_store.js`, `devices.test.js`; không viết hoa giữa chừng hay dùng dấu gạch ngang.
- Đường dẫn route viết chữ thường, nối bằng dấu gạch ngang (`-`), ví dụ `/devices/:code/borrow`; không viết hoa giữa chừng.
- Hàm xử lý route đặt tên bắt đầu bằng `on`, ví dụ `onListDevices`; các hàm xử lý route của thiết bị viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Chuẩn hóa mã, xếp mã và so tên người phải dùng hàm có sẵn `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết lại hàm mới.
- Trả kết quả gọi `reply` với dạng JSON `{ "ok": true, "data": ... }`; trả lỗi gọi `replyError` với dạng JSON `{ "ok": false, "code": "...", "message": "..." }` từ `src/lib/reply.js`.

## Không được làm

- Không sửa tay `data/devices.json` và không để code ghi vào tệp này khi chạy thử, vì đây là sổ mượn thiết bị thật của nhóm (test đã tự chép dữ liệu ra thư mục tạm).
- Không sửa `scripts/check_names.js` để làm kiểm tra đạt, vì đây là luật đặt tên chung của nhóm; nếu báo sai phải sửa lại tên trong mã.
- Không cài thêm gói npm, vì dự án chỉ dùng thư viện chuẩn của Node và không dùng gói ngoài.
- Không tự `git commit`, vì Nam cần đọc diff rồi mới commit.
