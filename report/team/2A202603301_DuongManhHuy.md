# Báo cáo cá nhân — DuongManhHuy-2A202603301

## 1. Thông tin thành viên

- Họ tên: Dương Mạnh Huy
- MSSV: 2A202603301
- Email: manhhuy2104@gmail.com
- Bí danh & vai trò trong nhóm: P2, người chạy lệnh kiêm trưởng nhật ký (`labkit`, `fusion_checks_l2.py`, giữ tên tệp; duy nhất ghi `audit_log.csv`, giữ quỹ 30 lượt)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng và con số làm căn cứ: các ngưỡng do Quân (P1) chốt từ bốn bảng `track_health_01..04.csv` mà tôi xuất bằng `labkit --health`; tôi chạy bộ kiểm tra với đúng các ngưỡng đó và không chỉnh lại. Con số căn cứ trong `ket-qua/thresholds.yaml`: `calib_min_frames` 3 (cam03 sequence 01 vượt 0,5° liên tục 12 frame, 11 camera khác tối đa 0,38°); `moving_px` 6,0 (chênh xe chạy trừ xe đỗ 1,5–4,5 px ở 11/12 cặp camera×sequence, ngoại lệ `sequence_03` cam05 13,8 px); `moving_speed_ms` 1,0 (xe đỗ 0,36–0,75 m/s, xe chạy 6,8–13,4 m/s); `size_cv` 0,05 (38/41 track không đổi kích thước, track 3 sequence 01 đổi 25%); `yaw_jump_deg` 120 (40/41 track nhảy 0°, track 2 sequence 03 nhảy 180°); `v_max_car_ms` 50 (xe thật tối đa 14,1 m/s, hai track lỗi 84,4 m/s); `no_support_frames` 3 (box thật 336–375 điểm LiDAR, track 90 sequence 04 có 0 điểm ở f4–11).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_01` f12 track 7 cam03, thuộc cờ `calib_step` cam03 f8–19 (1,10°). Cờ **đúng** (`correct=yes`, lượt thứ 2 trong `audit_log.csv`): ở f12 cuboid track 7 lệch khoảng 20 px sang trái so với xe (sai số hình chiếu 21,5 px), trong khi ở f4 chỉ 2,2 px. Các cuboid khác trên cam03 lệch cùng chiều và cả xe đỗ (18,7 px) lẫn xe chạy (20,5 px) đều lệch như nhau, nên nguyên nhân là calibration của cam03 chứ không phải nhãn của một track riêng lẻ.
- Một lần đổi ý khi thấy số liệu mới: tôi tưởng task CVAT `D27-NHOM79-seq02` đã đúng vì có đủ 10 track nhãn, nhưng khi kiểm lại tôi thấy task đó được tạo từ nhầm `seq01.zip` (nhãn của seq02 nằm trên point cloud và ảnh của seq01). Tôi xóa task cũ và nạp lại bằng `seq02.zip`, rồi xác minh bằng MD5 của `000000.pcd`, `000005.pcd` và `cam01.jpg` trong task mới trùng với `seq02.zip` (khác `seq01.zip`), và vị trí cuboid frame 0 khớp `data/sequence_02/labels.json`. Cũng khi kiểm, tôi phát hiện task `seq01` có 10 track nhưng toàn bộ 142 tệp dữ liệu rỗng nên tạo lại. Việc này không ảnh hưởng `audit_log.csv` vì các lượt xem seq02 dùng dữ liệu trong `data/sequence_02`, không dùng task bị nhầm.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so median px của xe đỗ và xe chạy trên cùng một camera. Calibration thì cả hai nhóm lệch như nhau (`sequence_01` cam03 f8–19: 18,7 px và 20,5 px); đồng bộ thì xe đỗ khớp còn xe chạy lệch (`sequence_03` cam05 f0–9: 1,9 px và 12,5 px).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: `track_health_01..04.csv` (từ `labkit --health`); `flags_01..04.csv` và `audit_log.csv` (14 lượt, reviewer P2, commit `dd2a0b6`); `flags_holdout.csv` (đã chạy); tổng hợp `report/team/group_report.md`.
- Việc kỹ thuật khác: dựng task CVAT `seq01`, `seq02` trên máy cá nhân; xử lý `labkit` yêu cầu 4–5 người bằng wrapper ngoài repo (`labkit3.py`), không sửa mã của đề.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi ở đồng bộ thời gian giữa camera và LiDAR, không phải calibration: nếu extrinsic sai thì xe đỗ cũng lệch, còn ở đây chỉ xe chạy lệch và lệch tăng theo tốc độ (như `sequence_03` cam05 f0–9: 1,9 px so với 12,5 px). Mã nguyên nhân `PRC` (hoặc `SNS`, đều được chấp nhận cho đồng bộ).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Sequence 05 là dữ liệu giữ lại để đo bộ ngưỡng có tổng quát hóa không. Nếu chỉnh ngưỡng sau khi thấy cờ của sequence 05 thì ngưỡng đã khớp với chính dữ liệu kiểm, precision đo được là lạc quan và không nói được gì về dữ liệu mới. Tag `lock-d27` là bằng chứng ngưỡng có trước kết quả.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Một là đổi ID (hai track hoán đổi vị trí, như track 4 và 6 ở `sequence_03` f12 với 84 m/s); hai là một cuboid bị đặt sai vị trí ở đúng frame đó. Mở ảnh ở frame ngay sau bước nhảy: nếu cả hai cuboid vẫn nằm trên hai xe thật nhưng nhãn `track_id` đã hoán đổi thì là đổi ID; nếu một cuboid nằm trên mặt đường trống thì là cuboid đặt sai.
