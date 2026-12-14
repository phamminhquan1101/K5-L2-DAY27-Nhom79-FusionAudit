# Bảng đúng/sai của bộ kiểm tra · Day 27

*(Bản nháp từ ngưỡng mặc định `scripts/thresholds.yaml`; cần cập nhật cột Đã xem / Đúng / Sai / Precision sau khi mở ảnh xác nhận trên CVAT và sau khi Quân chốt `ket-qua/thresholds.yaml`.)*

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | TBD | TBD | TBD | TBD | `cam03` f8–19: `1.10 deg` (static 18.7 px, moving 20.5 px) |
| moving_only | sequence_03 | 1 | TBD | TBD | TBD | TBD | `cam05` f0–9: moving-static `9.7 px` (static 1.9 px, moving 12.5 px) |
| size_plausible | sequence_04 | 1 | TBD | TBD | TBD | TBD | track 5 f0–19: `l=9.50 w=1.77 h=1.50` |
| size_drift | sequence_01 | 1 | TBD | TBD | TBD | TBD | track 3 f10–19: `25% vs first frames` |
| implied_speed | sequence_03 | 2 | TBD | TBD | TBD | TBD | track 4 & 6 f11–12: `84 m/s` (nghi ID swap) |
| no_support | sequence_04 | 1 | TBD | TBD | TBD | TBD | track 90 f4–11: `< 10 pts` (nghi box ma) |
| yaw_flip | sequence_03 | 1 | TBD | TBD | TBD | TBD | track 2 f6–9: `heading jump > threshold` |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó: `sequence_02` có 0 cờ (static med `1.6–2.1 px`, moving med `2.3–3.1 px` trên cả 3 camera `cam01`, `cam03`, `cam05`).

Phân biệt đồng bộ và calibration:
- **Calibration (`sequence_01`, `cam03`, frame 8–19):** cả nhóm xe đỗ và xe chạy đều lệch như nhau — median xe đỗ `18.7 px` (n=48), median xe chạy `20.5 px` (n=37), so với f0–7 chỉ `1.4 px` / `2.9 px`.
- **Đồng bộ (`sequence_03`, `cam05`, frame 0–9):** xe đỗ hầu như không lệch (median `1.9 px`, n=50) trong khi xe chạy lệch mạnh (median `12.5 px`, n=35; hiệu `moving-static = 9.7 px`).

Nhánh C: recall = … / … (mẫu số = số lỗi nhóm đã xác nhận; đây là ước lượng).
