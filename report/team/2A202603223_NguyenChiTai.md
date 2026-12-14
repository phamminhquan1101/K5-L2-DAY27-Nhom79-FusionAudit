# Báo cáo cá nhân — NguyenChiTai-2A202603223

## 1. Thông tin thành viên

- Họ tên: Nguyễn Chí Tài
- MSSV: 2A202603223
- Email: 26ai.tainc@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P3 — Trưởng QC (`qc6.csv`, `decision.md`, `check_report.md`, kiểm mỗi nhận định có một con số; giữ máy CVAT `sequence_03`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Đề xuất giữ `calib_deg: 0.5` và tách đuôi phân bố sai số chiếu 2D–3D giữa camera sạch (`1.6–3.1 px`) với camera lệch (`sequence_01/cam03` f8–19 lệch `18.7–20.5 px` / `1.10 deg`, `sequence_03/cam05` f0–9 có hiệu `moving-static = 9.7 px`).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_03` / `cam05` / frame 0–9 (`moving_only`, `9.7 px`) — đúng là lệch đồng bộ vì xe đỗ gần như khớp (`1.9 px`) trong khi xe chạy lệch mạnh (`12.5 px`); các cờ nhãn trên `sequence_03` (`track 2` `yaw_flip` f6–9, `track 4 & 6` `implied_speed = 84 m/s` f11–12) đã dựng task CVAT `seq03.zip` để kiểm chứng trực quan.
- Một lần đổi ý khi thấy số liệu mới: Ban đầu thấy `sequence_03/cam05` lệch trung vị toàn đoạn `9.6 px` ở xe chạy tưởng là lỗi calibration, nhưng khi tách riêng nhóm xe đỗ (`1.9 px`) và xe chạy (`12.5 px`) ở f0–9 thì đổi kết luận sang lỗi đồng bộ thời gian (`PRC`/`SNS`).
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh median sai số chiếu (px) giữa **nhóm xe đỗ** và **nhóm xe chạy** trên cùng camera và cùng đoạn frame — nếu **cả hai lệch như nhau** (như `sequence_01/cam03` f8–19: đỗ `18.7 px`, chạy `20.5 px`) là lỗi **calibration** (`SNS`); nếu **xe đỗ khớp mà chỉ xe chạy lệch** (như `sequence_03/cam05` f0–9: đỗ `1.9 px`, chạy `12.5 px`) là lỗi **đồng bộ thời gian** (`PRC`/`SNS`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `ket-qua/qc6.csv`: toàn bộ 12 dòng `sequence_01..04` × `cam01, cam03, cam05` kèm mã nguyên nhân (`SNS`, `PRC`, `LBL`, `MDL`), quyết định (`Release` / `Hold` / `Rework`) và điều kiện.
  - `ket-qua/decision.md`: bảng quyết định bàn giao theo đơn vị nhỏ nhất (`camXX từ frame k` / `track`) kèm số liệu bằng chứng.
  - `ket-qua/check_report.md`: bảng cờ báo, phân tích `sequence_02` sạch và phần phân biệt calibration vs đồng bộ bằng median px xe đỗ / xe chạy.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nằm ở **đồng bộ thời gian (time-sync offset)** giữa camera và LiDAR (vì vật đứng yên không đổi vị trí theo độ trễ thời gian nên vẫn khớp ảnh, còn vật di chuyển bị lệch tỷ lệ với vận tốc). Mã nguyên nhân: `PRC` (quy trình/xử lý đồng bộ dữ liệu) hoặc `SNS` (cảm biến/timestamp).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: `sequence_05` là tập **holdout** dùng để đánh giá khách quan khả năng tổng quát hóa của bộ ngưỡng. Nếu chỉnh ngưỡng sau khi thấy kết quả `sequence_05` sẽ gây rò rỉ dữ liệu (overfit vào tập kiểm tra), làm mất tính trung thực của đánh giá chất lượng bộ kiểm tra.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân phổ biến là: (1) **đổi ID (ID swap)** giữa hai xe ở gần nhau giữa hai frame liên tiếp (như cặp `track 4` và `track 6` ở `sequence_03` f11–12), hoặc (2) **nhảy vị trí box / mất dấu rồi bắt nhầm** (box 3D bị đặt sai vị trí đột ngột ở một frame). Chỉ cần mở **1 lượt ảnh/LiDAR tại cặp frame liên tiếp `k` và `k+1`** nơi xảy ra cú nhảy: nếu thấy hai xe hoán đổi `track_id` cho nhau thì là ID swap, còn nếu chỉ một chiếc xe bị nhảy box ra vị trí vô lý/trống thì là lỗi vị trí nhãn đơn lẻ.
