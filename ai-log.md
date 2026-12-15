# AI Log - Bài 5 (Ex05): Báo "đạt" mà chưa kiểm

## 1. Mục tiêu
Kiểm tra lại sản phẩm `ex05/app` theo từng tiêu chí của `docs/specs/change-room.md` và `AGENTS.md` thay vì tin vào `docs/agent-report.md`.

## 2. Quá trình làm việc với AI
- **Bước 1**: Đọc `docs/agent-report.md` và phát hiện agent chỉ mới kiểm `npm run build` và tiêu chí 1; các tiêu chí **2, 3, 4, 5** chưa được kiểm.
- **Bước 2**: Kiểm tra `server/index.js` (`PATCH /api/bookings/:id/move`), phát hiện 2 lỗi:
  - Tiêu chí 3: thiếu `AND cancelled_at IS NULL` khi kiểm tra trùng giờ.
  - Tiêu chí 4: sửa đè `room_id` thay vì ghi `cancelled_at` cho dòng cũ và `INSERT` dòng mới.
- **Bước 3**: Sửa `server/index.js` theo đúng spec và `AGENTS.md`.
- **Bước 4**: Tự dựng dữ liệu và kiểm thử lại cả **5 tiêu chí** qua API `http://localhost:5191` và `npm run show:bookings` — cả 5 tiêu chí đều đạt.
