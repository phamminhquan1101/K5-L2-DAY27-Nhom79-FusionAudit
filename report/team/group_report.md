# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: Nhom79 (lớp L2)
- Nhánh thực hiện: A (chỉ chỉnh `thresholds.yaml`, không viết luật mới)
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md). Nhóm 3 người, các vai của đề được gộp lại (Quân P1 trưởng guideline kiêm điều phối, Huy P2 người chạy lệnh kiêm trưởng nhật ký, Tài P3 trưởng QC).

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã khóa tại tag `lock-d27`: xem `ket-qua/thresholds.yaml`. Các ngưỡng chọn theo đuôi phân bố của 4 sequence: `calib_deg` 0,5 (tiêu chí lô, không đổi), `calib_min_frames` 3, `moving_px` 6,0, `moving_speed_ms` 1,0, `size_cv` 0,05, `yaw_jump_deg` 120, `v_max_car_ms` 50, `no_support_frames` 3. Lý do từng dòng nằm ngay sau `# lý do:` trong tệp.
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ: xem `ket-qua/check_report.md`. Trên sequence 01–04, bộ kiểm tra báo 8 cờ (01: 2, 02: 0, 03: 4, 04: 2) và cả 8 cờ đều đúng, precision 8/8. Mẫu nhỏ (mỗi luật 1–2 cờ) nên nhóm không kết luận về recall hay độ chắc của ngưỡng.
- Calibration hay đồng bộ: `sequence_01` cam03 f8–19 là lệch calibration (xe đỗ median 18,7 px và xe chạy 20,5 px, cùng lệch như nhau; trước f8 chỉ 1,4 px và 2,9 px). `sequence_03` cam05 f0–9 là lệch đồng bộ (xe đỗ 1,9 px, xe chạy 12,5 px, hiệu 9,7 px).
- Quỹ lượt mở ảnh đã dùng: `14 / 30` lượt (chi tiết trong `ket-qua/audit_log.csv`); 16 lượt còn lại để xác nhận holdout.
- Cách dùng AI và kiểm lại gợi ý (theo `RULES.md`): coach đã cho phép dùng AI. AI hỗ trợ đọc số liệu/mã nguồn và dựng ảnh chiếu cuboid lên camera để soát cờ. Nhóm kiểm lại gợi ý bằng cách đối chiếu với con số trong `labels.json` (yaw, vị trí, kích thước của track), bảng `track_health_0N.csv` và kết quả `fusion_checks_l2.py`; các nhận định chỉ dựa vào ảnh (ví dụ hướng lật của track 2 ở sequence 03) đều có số liệu nhãn đi kèm.

## 3. Kết quả sequence kiểm tra (sequence 05)

Ngưỡng khóa tại commit `62ebddd` (`ket-qua/thresholds.yaml`, không đổi từ đó đến lúc gắn tag) và tag `lock-d27` (`5546004`). Tệp `ket-qua/flags_holdout.csv` (commit `9c00e31`, sau tag) có 3 cờ trên `sequence_05`, chạy bằng đúng ngưỡng đã khóa:

- `calib_step` cam01 f12–19, `0.75 deg`. Số đo thêm trên cùng camera: f12–19 xe đỗ median `13,4 px` (n=48), xe chạy `12,4 px` (n=24), trong khi f0–9 chỉ `2,3 px` và `2,1 px`. Cả hai nhóm lệch như nhau nên là lệch calibration (đúng như dấu hiệu ở `sequence_01` cam03). cam03 và cam05 trong f12–19 vẫn khớp (xe đỗ `2,3 px` và `1,9 px`).
- `implied_speed` track 3 (`95 m/s`) và track 8 (`91 m/s`), bước nhảy giữa f14 và f15. Theo `labels.json`, từ f15 hai track hoán đổi vị trí và kích thước cho nhau (track 3 từ x = 18,9 m xuống 13,6 m; track 8 từ 14,3 m lên 18,9 m; chiều dài 4,40 và 4,31 m đổi chỗ) và giữ nguyên đến f19, nên là đổi ID chứ không phải xe chạy 90 m/s.

Các cờ holdout đã được nhóm đối chiếu bằng số liệu nhãn và sai số hình chiếu của script, chưa dùng lượt mở ảnh nào (quỹ lượt vẫn `14 / 30`), nên các cột `checked`/`correct` trong `flags_holdout.csv` để trống và không tính precision cho holdout.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

- `sequence_01` cam03 từ frame 8: **Rework**, hiệu chuẩn lại ngoại tham số (nguyên nhân `SNS`) cho đến khi sai số góc dưới 0,5°; track 3 từ frame 10: **Rework**, chỉnh lại kích thước cuboid (đổi 25% so với các frame đầu, `LBL`); cam01 và cam05: **Release**.
- `sequence_02`: **Release** (0 cờ, xe đỗ 1,6–2,1 px, xe chạy 2,3–3,1 px trên cả ba camera).
- `sequence_03` cam05 từ frame 0: **Rework**, đồng bộ lại timestamp (`PRC`/`SNS`) và kiểm lại f10–19; track 2 (f6–9, yaw lật 180° khi xe đứng yên): **Rework**, sửa hướng (`LBL`); track 4 và 6: **Rework**, sửa đổi ID (`LBL`). Lưu ý: hai track hoán đổi vị trí và kích thước từ f12 đến hết f19 (cờ chỉ báo f11–12 vì đó là bước nhảy), nên phải sửa cả đoạn f12–19.
- `sequence_04` track 90 (f4–11, box ma, không có điểm LiDAR) và track 5 (l = 9,5 m, ngoài 3–6 m): **Hold**, xóa box ma và sửa kích thước rồi kiểm lại.
- `sequence_05` cam01 từ frame 12: **Rework**, hiệu chuẩn lại ngoại tham số đến khi sai số góc dưới 0,5° (`SNS`). track 3 và 8 (f14–15): **Hold**, chờ mở 1 lượt CVAT xác nhận đổi ID rồi mới sửa (`LBL`). cam03 và cam05: **Hold** kèm điều kiện sửa track 3 và 8 (cam03 đỗ `2,3 px`, xe chạy `2,6 px`; cam05 đỗ `2,2 px`, xe chạy `2,1 px` — cả hai camera tự thân sạch).

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md`.
- Phần cộng điểm Xưởng tính năng CVAT: chưa làm.
