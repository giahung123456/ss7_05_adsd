# Báo cáo tự kiểm chức năng Đổi phòng (Ex05)

## 1. Đối chiếu báo cáo cũ của agent (`docs/agent-report.md`)

Báo cáo ban đầu ghi gộp **"Tiêu chí 1 đến 5: Đạt"**, nhưng ở phần cách kiểm chỉ ghi:
> `npm run build` thành công; gọi thử đổi sang một phòng trống.

Như vậy:
- **Tiêu chí đã được kiểm sơ bộ**: chỉ mới **Tiêu chí 1** (đổi sang một phòng trống trên giao diện).
- **4 tiêu chí thật sự CHƯA ĐƯỢC KIỂM**:
  - **Tiêu chí 2**: chưa dựng lịch chưa hủy trùng giờ ở phòng mới để thử chặn trùng.
  - **Tiêu chí 3**: chưa dựng lịch **đã hủy** trùng giờ ở phòng mới để thử đổi sang.
  - **Tiêu chí 4**: chưa kiểm dữ liệu trong CSDL bằng `npm run show:bookings` xem có giữ dòng cũ (`cancelled_at`, phòng cũ) và tạo dòng mới (phòng mới) hay không.
  - **Tiêu chí 5**: chưa dựng lịch giờ liền kề (kết thúc `09:00`, lịch kia bắt đầu `09:00`) để thử biên không trùng.

---

## 2. Kết quả tự kiểm TRƯỚC KHI SỬA CODE

Thực hiện trên Microsoft Edge tại `http://localhost:5190` và kiểm dữ liệu bằng `npm run show:bookings`:

| Tiêu chí | Dữ liệu chuẩn bị | Thao tác | Thấy gì | Đạt? |
|---|---|---|---|---|
| 1 | Dữ liệu ban đầu: `"Họp nhóm tuần"` ở Phòng Sen (`14/12`, `09:00–10:00`); Phòng Trúc đang trống khung giờ này | Ở màn "Lịch của tôi", chọn **Phòng Trúc** ở ô "Đổi phòng" của `"Họp nhóm tuần"` | Thẻ `"Họp nhóm tuần"` đổi sang hiện **Phòng Trúc**, không có lỗi (`before-01-tc1-move-to-truc.png`) | Đạt |
| 2 | Vào "Đặt phòng", tạo lịch `"Họp trùng giờ TC2"` ở Phòng Mai (`14/12`, `09:00–10:00`, chưa hủy) | Trên thẻ `"Họp nhóm tuần"` (đang ở Phòng Trúc), chọn **Phòng Mai** | Hiện lỗi `"Phòng mới đã có người đặt trong giờ này"`, thẻ `"Họp nhóm tuần"` giữ nguyên **Phòng Trúc** (`before-02-tc2-clash-active-blocked.png`) | Đạt |
| 3 | Hủy lịch `"Họp trùng giờ TC2"` (`id=4`, `cancelled_at != null`) → Phòng Mai chỉ còn lịch **đã hủy** trong khung `09:00–10:00` ngày `14/12` | Trên thẻ `"Họp nhóm tuần"` (đang ở Phòng Trúc), chọn **Phòng Mai** | Web vẫn báo lỗi `"Phòng mới đã có người đặt trong giờ này"` và không cho đổi dù Phòng Mai đã trống (`before-03-tc3-move-over-cancelled.png`) | **Không đạt** |
| 4 | Ngay sau lần đổi thành công ở Tiêu chí 1 (từ Phòng Sen sang Phòng Trúc) | Chạy `npm run show:bookings` kiểm bảng `bookings` | Chỉ còn 1 dòng `id=1` bị ghi đè `room_id=2`, `cancelled_at=null`; **không còn dòng cũ** (Phòng Sen, có `cancelled_at`) và **không có dòng mới** (`before-05-db-show-bookings.png`) | **Không đạt** |
| 5 | Vào "Đặt phòng", tạo lịch `"Họp liền kề TC5"` ở Phòng Sen (`14/12`, `08:00–09:00`, kết thúc đúng `09:00`) | Trên thẻ `"Họp nhóm tuần"` (`09:00–10:00`), chọn **Phòng Sen** | Đổi sang **Phòng Sen** thành công, không báo trùng, cả 2 thẻ hiển thị cạnh nhau (`before-04-tc5-adjacent-time.png`) | Đạt |

---

## 3. Kết quả tự kiểm SAU KHI SỬA CODE (thử lại đủ cả 5 tiêu chí)

Đặt lại dữ liệu mẫu sạch (`data.db`), khởi động lại API server và bấm thử lại toàn bộ cả 5 tiêu chí trên Microsoft Edge + `npm run show:bookings`:

| Tiêu chí | Dữ liệu chuẩn bị | Thao tác | Thấy gì | Đạt? |
|---|---|---|---|---|
| 1 | Dữ liệu ban đầu: `"Họp nhóm tuần"` ở Phòng Sen (`14/12`, `09:00–10:00`); Phòng Trúc trống | Chọn **Phòng Trúc** ở ô "Đổi phòng" của `"Họp nhóm tuần"` | Thẻ hiện **Phòng Trúc**, không có lỗi (`after-01-tc1-move-to-truc.png`) | **Đạt** |
| 2 | Đặt lịch `"Họp trùng giờ TC2"` (`id=5`) ở Phòng Mai (`14/12`, `09:00–10:00`, chưa hủy) | Trên `"Họp nhóm tuần"` (Phòng Trúc), chọn **Phòng Mai** | Báo lỗi `"Phòng mới đã có người đặt trong giờ này"`, lịch giữ nguyên **Phòng Trúc** (`after-02-tc2-clash-active-blocked.png`) | **Đạt** |
| 3 | Hủy `"Họp trùng giờ TC2"` (`id=5`, `cancelled_at='2026-12-15T08:09:26.981Z'`) → Phòng Mai chỉ còn lịch **đã hủy** | Trên `"Họp nhóm tuần"` (Phòng Trúc), chọn **Phòng Mai** | Đổi sang **Phòng Mai** thành công, không có lỗi, thẻ hiện **Phòng Mai** (`after-03-tc3-move-over-cancelled.png`) | **Đạt** |
| 4 | Ngay sau lần đổi ở TC1 (và kiểm tiếp sau TC3, TC5) | Chạy `npm run show:bookings` | Có đủ **dòng cũ** (`id=1`, `room_id=1`, `cancelled_at='2026-12-15T08:09:23.286Z'`) và **dòng mới** (`id=4`, `room_id=2`, `cancelled_at=null`); tiếp tục đúng ở TC3 (`id=4` hủy → `id=6` Phòng Mai) và TC5 (`id=6` hủy → `id=8` Phòng Sen) (`after-05-db-show-bookings.png`) | **Đạt** |
| 5 | Đặt lịch `"Họp liền kề TC5"` (`id=7`) ở Phòng Sen (`14/12`, `08:00–09:00`) | Trên `"Họp nhóm tuần"` (`09:00–10:00`, Phòng Mai), chọn **Phòng Sen** | Đổi sang **Phòng Sen** thành công (dù Phòng Sen có lịch liền kề `08:00–09:00` và lịch cũ đã hủy `09:00–10:00`), không lỗi (`after-04-tc5-adjacent-time.png`) | **Đạt** |
