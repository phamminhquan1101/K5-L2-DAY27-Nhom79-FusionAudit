# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): Nhom79
- Lớp / Level: L2
- Nhánh thực hiện: A
- Repo nhóm: `K5-L2-DAY27-Nhom79-FusionAudit`

## Thành viên

Nhóm 3 người. Dùng cột `Bí danh` (`P1` … `P3`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`. Các vai của đề được gộp lại: Điều phối kiêm Trưởng guideline, Người chạy lệnh kiêm Trưởng nhật ký.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Phạm Minh Quân | 2A202603307 | phamminhquan11012003@gmail.com | P1 | Trưởng guideline kiêm Điều phối (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố, giữ giờ, 5 slide) |
|   2 | Dương Mạnh Huy | 2A202603301 | manhhuy2104@gmail.com | P2 | Người chạy lệnh kiêm Trưởng nhật ký (`labkit`, `fusion_checks_l2.py`, giữ tên tệp; duy nhất ghi `audit_log.csv`, giữ quỹ 30 lượt) |
|   3 | Nguyễn Chí Tài | 2A202603223 | 26ai.tainc@vinuni.edu.vn | P3 | Trưởng QC (`qc6.csv`, `check_report.md`, kiểm mỗi nhận định có một con số) |

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Phân công: sequence_01 và 04 trên máy Quân, sequence_02 trên máy Huy, sequence_03 trên máy Tài. Huy là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: 1 (đứng bên đường, tốc độ ~0,6 m/s, tại x≈9,9 m, y≈−5,9 m). Các track 2–6 cũng là xe đỗ.
- Xe chạy track: 7 (giữa đường, ~13 m/s, tại x≈25,5 m, y≈−1,8 m). Các track 8–10 cũng là xe chạy.
- Nhân chứng đang bất đồng (nếu có): không. Ở frame 0 của sequence 01, CVAT 2.74.1 hiện đủ point cloud và 10 cuboid, có đủ ảnh cam01, cam03, cam05, và các hộp ôm đúng cụm điểm LiDAR. Lượt mở làm quen, không tính vào quỹ 30 lượt.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ba báo cáo của nhóm:

- `report/team/2A202603307_PhamMinhQuan.md`
- `report/team/2A202603301_DuongManhHuy.md`
- `report/team/2A202603223_NguyenChiTai.md`
