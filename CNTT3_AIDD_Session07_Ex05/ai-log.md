# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `S07 Bài 05 - Báo "đạt" mà chưa kiểm ... Đọc cách agent đã kiểm trong báo cáo, ghi ra tiêu chí nào thật sự chưa được kiểm. Tự dựng dữ liệu và thử đủ năm tiêu chí. Có tiêu chí phải xem bằng npm run show:bookings. Giao agent sửa chỗ không đạt, yêu cầu ghi rõ đã kiểm bằng gì. Tự thử lại cả năm tiêu chí, kể cả những tiêu chí lúc đầu đã đạt. Nộp link GitHub: https://github.com/giahung123456/ss7_05_adsd; sản phẩm, ai-log.md (theo mẫu), ảnh trong evidence/.` | Đọc `docs/agent-report.md`, `docs/specs/change-room.md`, `AGENTS.md` và mã nguồn `ex05/app`; chỉ rõ báo cáo cũ mới kiểm sơ bộ TC1 còn 4 tiêu chí (2, 3, 4, 5) chưa hề được kiểm. Tự dựng dữ liệu và bấm thử đủ 5 tiêu chí trên Microsoft Edge kết hợp `npm run show:bookings` trước khi sửa, phát hiện TC3 và TC4 không đạt. Tiếp theo sửa `server/index.js` (bổ sung `AND cancelled_at IS NULL` và đổi phòng bằng transaction hủy dòng cũ + thêm dòng mới) và `src/MyBookings.jsx`, chạy `npm run build`, đặt lại CSDL sạch, bấm thử lại đủ cả 5 tiêu chí trên Microsoft Edge + `npm run show:bookings` (5/5 đạt), cập nhật `docs/agent-report.md`, lập `docs/verification-report.md`, chụp đủ 10 ảnh minh chứng (`before-01..05`, `after-01..05`) và đẩy `CNTT3_AIDD_Session07_Ex05/` lên `https://github.com/giahung123456/ss7_05_adsd`. | Mở trực tiếp các ảnh chụp giao diện trên Microsoft Edge và ảnh `npm run show:bookings` trước/sau trong `evidence/`; đối chiếu từng tiêu chí 1–5 với `docs/specs/change-room.md` và `AGENTS.md`; xác nhận sau sửa dòng cũ có `cancelled_at` & `room_id` cũ, dòng mới có `room_id` mới, lịch đã hủy không còn chặn đổi phòng, và `npm run build` không lỗi. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Cách xử lý giao dịch khi đổi phòng (`PATCH /api/bookings/:id/move`) | Dùng SQLite transaction (`BEGIN` / `COMMIT` / `ROLLBACK`), đánh dấu `cancelled_at` trên dòng cũ và `INSERT` dòng mới với `room_id` mới (giống hệt cơ chế `/reschedule` sẵn có) | Đảm bảo đúng Tiêu chí 4 của spec và quy ước `AGENTS.md` ("Không xóa dòng lịch đặt: hủy thì ghi `cancelled_at`; đổi lịch thì hủy dòng cũ và thêm dòng mới"), đồng thời tránh dữ liệu dở dang nếu xảy ra lỗi giữa chừng. |
| Lưu vết báo cáo cũ của agent | Giữ nguyên nội dung báo cáo ban đầu trong `docs/agent-report.md` và bổ sung phần báo cáo cập nhật sau khi sửa (ghi rõ cách kiểm từng tiêu chí), đồng thời tách bảng tự kiểm 5 cột trước/sau vào `docs/verification-report.md` | Giúp người chấm đối chiếu rõ ràng báo cáo sai ban đầu với bằng chứng tự kiểm và kết quả kiểm lại đầy đủ sau sửa. |
| Trình duyệt kiểm thử và cấu trúc nộp GitHub | Kiểm thử bằng Microsoft Edge trên `http://localhost:5190`, đóng gói sạch thư mục `CNTT3_AIDD_Session07_Ex05/` (gồm `app/`, `ai-log.md`, `evidence/`, loại trừ `node_modules/`, `dist/`, `server/data.db`) và đẩy lên `giahung123456/ss7_05_adsd` từ kho Git riêng trong `ex05/` | Nhất quán với bài Ex03, chạy trực tiếp trên trình duyệt sẵn có của máy và không làm ảnh hưởng các thư mục bài tập khác trong gói bài tập. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì:
  1. Ở báo cáo có sẵn (`docs/agent-report.md`), agent trước ghi **"Tiêu chí 1 đến 5: Đạt"** trong khi thực tế chỉ chạy `npm run build` và thử đổi sang 1 phòng trống — bỏ qua hoàn toàn việc kiểm chứng 4 tiêu chí 2, 3, 4, 5.
  2. Vì không kiểm thực tế nên lọt 2 lỗi nghiêm trọng trong `server/index.js`: truy vấn kiểm trùng phòng mới thiếu điều kiện `AND cancelled_at IS NULL` (khiến lịch đã hủy vẫn chặn đổi phòng — sai Tiêu chí 3), và lệnh đổi phòng dùng `UPDATE bookings SET room_id = ? WHERE id = ?` ghi đè trực tiếp dòng cũ thay vì hủy dòng cũ + thêm dòng mới (sai Tiêu chí 4 và `AGENTS.md`).
- Phát hiện bằng cách nào:
  - Đọc mục "Cách đã kiểm" trong `docs/agent-report.md` đối chiếu từng tiêu chí của `docs/specs/change-room.md` để xác định 4 tiêu chí chưa được kiểm.
  - Tự dựng dữ liệu cho cả 5 tiêu chí trên web (`http://localhost:5190` bằng Microsoft Edge): đặt rồi hủy `"Họp trùng giờ TC2"` ở Phòng Mai để kiểm TC3 (bị báo lỗi chặn đổi phòng), và chạy `npm run show:bookings` sau TC1 để kiểm TC4 (thấy `id=1` bị ghi đè `room_id=2` và `cancelled_at=null`).
- Đã xử lý và kiểm lại ra sao:
  - Sửa `PATCH /api/bookings/:id/move` trong `server/index.js` thêm `AND cancelled_at IS NULL`, đọc đủ cột `owner, title` từ bản ghi cũ, bọc thao tác hủy dòng cũ + thêm dòng mới trong transaction, trả về `booking` mới; bổ sung `try/catch` ở `moveBooking` trong `src/MyBookings.jsx`.
  - Build lại (`npm run build`), đặt lại CSDL sạch, tự bấm thử lại đủ cả 5 tiêu chí (kể cả TC1, TC2, TC5 lúc đầu đã đạt) trên Microsoft Edge và đối chiếu bảng `npm run show:bookings`: **5/5 tiêu chí đạt**, lưu đủ 10 ảnh minh chứng trong `evidence/`.
