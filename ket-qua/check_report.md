# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 (100%) | `cam03` f8–19: `1.10 deg` (static 18.7 px, moving 20.5 px) |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 (100%) | `cam05` f0–9: moving-static `9.7 px` (static 1.9 px, moving 12.5 px) |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 (100%) | track 5 f0–19: `l=9.50 w=1.77 h=1.50` |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 (100%) | track 3 f10–19: `25% vs first frames` |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 (100%) | track 4 & 6 f11–12: `84 m/s` (ID swap) |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 (100%) | track 90 f4–11: `< 10 pts` (box ma) |
| yaw_flip | sequence_03 | 1 | 1 | 1 | 0 | 1/1 (100%) | track 2 f6–9: `heading jump > threshold` |
| **Tổng (seq 01–04)** | **01–04** | **8** | **8** | **8** | **0** | **8/8 (100%)** | Toàn bộ 8 cờ đã xác nhận `checked=yes, correct=yes` |
| calib_step (holdout) | sequence_05 | 1 | 0 | — | — | — | `cam01` f12–19: `0.75 deg` (f10–19 static 12.9 px, moving 11.6 px) |
| implied_speed (holdout) | sequence_05 | 2 | 0 | — | — | — | track 3 (`95 m/s`) & track 8 (`91 m/s`) f14–15 (nghi ID swap) |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó: `sequence_02` có 0 cờ (static med `1.6–2.1 px`, moving med `2.3–3.1 px` trên cả 3 camera `cam01`, `cam03`, `cam05`); bộ ngưỡng trong `ket-qua/thresholds.yaml` giữ sạch không báo giả.

Phân biệt đồng bộ và calibration:
- **Calibration (`sequence_01`, `cam03`, frame 8–19):** cả nhóm xe đỗ và xe chạy đều lệch như nhau — median xe đỗ `18.7 px` (n=48), median xe chạy `20.5 px` (n=37), so với f0–7 chỉ `1.4 px` / `2.9 px`. (Tương tự trên holdout `sequence_05`, `cam01`, f10–19: xe đỗ `12.9 px`, xe chạy `11.6 px`.)
- **Đồng bộ (`sequence_03`, `cam05`, frame 0–9):** xe đỗ hầu như không lệch (median `1.9 px`, n=50) trong khi xe chạy lệch mạnh (median `12.5 px`, n=35; hiệu `moving-static = 9.7 px`).

Nhánh C: không áp dụng (nhóm thực hiện Nhánh A).
