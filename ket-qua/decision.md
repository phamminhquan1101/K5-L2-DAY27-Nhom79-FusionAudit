# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | cam03 từ frame 8–19 | Rework | `calib_step = 1.10 deg`; f8–19 static med `18.7 px`, moving med `20.5 px` (so với f0–7: `1.4 px` / `2.9 px`) | Hiệu chuẩn lại ngoại tham số `cam03` từ frame 8 trở đi (`SNS`) rồi chiếu lại kiểm chứng < 0.5 deg |
| sequence_01 | track 3 từ frame 10–19 | Rework | `size_drift = 25%` so với các frame đầu (đã xác nhận `correct=yes`) | Chỉnh lại kích thước cuboid track 3 về nhất quán với f0–9 (`LBL`) |
| sequence_01 | cam01, cam05 (toàn đoạn) | Release | cam01 static `2.4 px` / moving `2.0 px`; cam05 static `2.4 px` / moving `2.2 px` | Đạt chuẩn sau khi xử lý track 3 |
| sequence_02 | Toàn bộ (cam01, cam03, cam05) | Release | 0 cờ; static med `1.6–2.1 px`, moving med `2.3–3.1 px` | Không cần sửa thêm |
| sequence_03 | cam05 từ frame 0–9 | Rework | `moving_only`: moving-static `9.7 px`; f0–9 static med `1.9 px` vs moving med `12.5 px` (đã xác nhận `correct=yes`) | Sửa lệch đồng bộ thời gian `cam05` (`PRC`/`SNS`) và kiểm lại đoạn f10–19 (moving med `5.0 px`) |
| sequence_03 | track 2 (f6–9), track 4 & 6 (f11–12) | Rework | track 2 `yaw_flip` f6–9; track 4 & 6 `implied_speed = 84 m/s` f11–12 (đều `correct=yes`) | Sửa hướng (yaw) track 2 và tách/sửa đổi ID (ID swap) giữa track 4 và 6 (`LBL`) |
| sequence_04 | track 5 (f0–19), track 90 (f4–11) | Hold | track 5 `size_plausible` (`l=9.50, w=1.77, h=1.50`); track 90 `no_support` (`< 10 pts`, đều `correct=yes`) | Xóa box ma track 90 (`MDL`/`LBL`) và sửa chiều dài/nhãn loại xe track 5 (`LBL`) rồi kiểm lại |
| sequence_05 | cam01 từ frame 12–19 | Rework | `calib_step = 0.75 deg`; f10–19 static med `12.9 px`, moving med `11.6 px` (so với f0–9: `2.3 px` / `2.1 px`) | Hiệu chuẩn lại `cam01` từ frame 12 trở đi (`SNS`) đến khi sai số góc < 0.5 deg |
| sequence_05 | track 3 & track 8 từ frame 14–15 | Hold | `implied_speed`: track 3 = `95 m/s`, track 8 = `91 m/s` | Mở 1 lượt CVAT tại f14–15 để xác nhận ID swap và tách lại đúng `track_id` (`LBL`) |
| sequence_05 | cam03, cam05 (toàn đoạn) | Release | cam03 static `2.3 px` / moving `2.6 px`; cam05 static `2.2 px` / moving `2.1 px` | Đạt chuẩn camera sau khi xử lý track 3 & 8 |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
