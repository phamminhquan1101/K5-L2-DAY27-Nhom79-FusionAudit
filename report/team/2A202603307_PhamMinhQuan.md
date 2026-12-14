# Báo cáo cá nhân — PhamMinhQuan-2A202603307

## 1. Thông tin thành viên

- Họ tên: Phạm Minh Quân
- MSSV: 2A202603307
- Email: phamminhquan11012003@gmail.com
- Bí danh & vai trò trong nhóm: P1 — Trưởng guideline kiêm Điều phối (chốt `thresholds.yaml` từ phân bố, giữ giờ, dựng 5 slide `present.pdf`, quản lý repo và là người commit chính; giữ máy CVAT `sequence_01` và `sequence_04`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Chốt `moving_px: 6.0` từ phân bố thực tế — 11/12 cặp camera×sequence có chênh lệch xe chạy trừ xe đỗ tối đa 1,5–4,5 px; chỉ seq03 cam05 đạt 13,8 px. Ngưỡng 6 nằm giữa 4,5 (cam sạch cao nhất) và 6,3 (đầu đuôi lỗi), tách đúng bất thường mà không cắt vào nhiễu. Tương tự với `v_max_car_ms: 50` — xe thật tối đa 14,1 m/s, track lỗi ID swap 84 m/s, chọn 50 nằm giữa khoảng trống.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_01` / `cam03` / frame 12 / track 7 (xe chạy) — đúng là lệch calibration. Cuboid lệch sang trái ~20 px so với xe; cùng frame, track 4 (xe đỗ) cũng lệch ~16 px. Hai xe lệch cùng chiều, cùng mức → không phải đồng bộ mà là calibration cam03 bị xoay từ frame 8 trở đi (`SNS`).
- Một lần đổi ý khi thấy số liệu mới: Ban đầu dự định chọn `calib_min_frames: 2` cho chặt. Sau khi xem phân bố, nhận ra 11 camera sạch không frame nào vượt 0,5°, còn cam03 vượt liên tục 12 frame. Khoảng trống rộng đến mức chọn 2 hay 3 đều ra cùng kết quả. Giữ lại 3 (mặc định) và ghi rõ lý do để tránh thay đổi không có số liệu chống lưng.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So median px của **xe đỗ** và **xe chạy** trên cùng camera, cùng đoạn frame. Nếu cả hai lệch như nhau (seq01 cam03 f8–19: đỗ 18,7 px, chạy 20,5 px, hiệu chỉ 1,8 px) → calibration. Nếu xe đỗ khớp trong khi xe chạy lệch mạnh (seq03 cam05 f0–9: đỗ 1,9 px, chạy 12,5 px, hiệu 10,6 px) → đồng bộ. Xe càng nhanh lệch càng nhiều là dấu hiệu chắc nhất của đồng bộ.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `ket-qua/thresholds.yaml`: toàn bộ file — 8 ngưỡng kèm `# lý do:` lấy từ phân bố bốn sequence (commit `62ebddd`).
  - `ket-qua/present.pdf`: soạn và xuất 5 slide — ngưỡng và lý do, cờ đúng/sai, biểu đồ calibration vs đồng bộ, holdout seq05, quyết định bàn giao (commit `5ee893f`).
  - `TEAM.md`: khai báo nhóm, vai trò, ghi nhận T1 (commit `65c78a2`, `de53f7d`).
  - `ket-qua/check_report.md`, `ket-qua/decision.md`, `ket-qua/qc6.csv`: dọn dữ liệu seq05 ghi sớm ngoài quy định và sửa `sync_signature` về đúng chuẩn `co`/`khong` (commit `5546004`).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nằm ở **đồng bộ thời gian** giữa ảnh camera và nhãn LiDAR. Xe đỗ không di chuyển nên dù có độ trễ thời gian thì vị trí không đổi, cuboid vẫn khớp. Xe chạy di chuyển trong khoảng thời gian trễ đó nên hộp chiếu bị lùi lại sau thân xe. Lệch tỷ lệ với vận tốc là dấu hiệu chắc nhất. Mã nguyên nhân: `SNS` (đồng hồ cảm biến) hoặc `PRC` (xử lý dữ liệu thiếu bù đồng bộ), cả hai đều được chấp nhận.

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Sequence 05 là tập kiểm tra độc lập, dùng để đo xem ngưỡng có tổng quát hóa được hay không. Nếu chạy seq05 trước rồi mới chốt ngưỡng, nhóm vô tình điều chỉnh để khớp với lỗi của đúng tập đó — giống như nhìn đáp án rồi mới sửa bài. Khi đó precision trên seq05 không còn ý nghĩa đánh giá khách quan nữa. Khóa ngưỡng (tag `lock-d27`) trước khi nhận zip seq05 là cách duy nhất để đảm bảo tính độc lập của tập kiểm tra.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân là (1) **đổi ID** — hai xe gần nhau bị hoán đổi `track_id` giữa hai frame liên tiếp, như seq03 track 4 và 6 ở f11–12 (track 4 nhảy từ x = 23,0 sang 31,5, track 6 nhảy ngược lại); (2) **cuboid bị đặt sai vị trí** ở một frame đơn lẻ, không có vật thật ở đó. Mở **một lượt ảnh tại cặp frame k và k+1** nơi xảy ra cú nhảy, xem cả hai track trên cùng camera: nếu hai hộp hoán đổi vị trí cho nhau là đổi ID (`LBL`); nếu chỉ một hộp nhảy ra vùng trống không có điểm LiDAR là cuboid sai vị trí (`LBL` hoặc `MDL`).
