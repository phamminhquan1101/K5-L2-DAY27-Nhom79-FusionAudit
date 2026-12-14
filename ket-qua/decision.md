# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | cam03 từ frame 8–19 | Rework | `calib_step = 1.10 deg`; f8–19 static med `18.7 px`, moving med `20.5 px` (so với f0–7: `1.4 px` / `2.9 px`) | Hiệu chuẩn lại ngoại tham số `cam03` từ frame 8 trở đi (`SNS`) rồi chiếu lại kiểm chứng < 0.5 deg |
| sequence_01 | track 3 từ frame 10–19 | Rework | `size_drift = 25%` so với các frame đầu | Chỉnh lại kích thước cuboid track 3 về nhất quán với f0–9 (`LBL`) |
| sequence_01 | cam01, cam05 (toàn đoạn) | Release | cam01 static `2.4 px` / moving `2.0 px`; cam05 static `2.4 px` / moving `2.2 px` | Đạt chuẩn sau khi xử lý track 3 |
| sequence_02 | Toàn bộ (cam01, cam03, cam05) | Release | 0 cờ; static med `1.6–2.1 px`, moving med `2.3–3.1 px` | Không cần sửa thêm |
| sequence_03 | cam05 từ frame 0–9 | Rework | `moving_only`: moving-static `9.7 px`; f0–9 static med `1.9 px` vs moving med `12.5 px` | Sửa lệch đồng bộ thời gian `cam05` (`PRC`/`SNS`) và kiểm lại đoạn f10–19 (moving med `5.0 px`) |
| sequence_03 | track 2 (f6–9), track 4 & 6 (f11–12) | Rework | track 2 `yaw_flip` f6–9; track 4 & 6 `implied_speed = 84 m/s` f11–12 | Sửa hướng (yaw) track 2 và tách/sửa đổi ID (ID swap) giữa track 4 và 6 (`LBL`) |
| sequence_04 | track 5 (f0–19), track 90 (f4–11) | Hold | track 5 `size_plausible` (`l=9.50, w=1.77, h=1.50`); track 90 `no_support` (`< 10 pts`) | Xác nhận trên CVAT: xóa box ma track 90 (`MDL`/`LBL`) và sửa chiều dài/nhãn loại xe track 5 (`LBL`) |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm. *(Cần bổ sung `sequence_05` holdout sau khi chạy ở T4 và cập nhật số `flags_confirmed`/`flags_false` sau khi mở CVAT xác nhận ở T3.)*
