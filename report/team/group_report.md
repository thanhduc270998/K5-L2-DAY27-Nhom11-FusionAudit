# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: Nhom11 (Lớp / Level: L2)
- Nhánh thực hiện: A
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã khóa tại tag `lock-d27` (chi tiết lý do từ `ket-qua/track_health_01..04.csv` xem `ket-qua/thresholds.yaml`):
  - `calib_deg: 0.5` (tiêu chí lô, không đổi), `calib_min_frames: 3`
  - `moving_px: 6.0` (38/40 track ≤ 4,8 px; tách đuôi `seq03 track 10 = 6,6 px`, `seq04 track 5 = 8,5 px`)
  - `moving_speed_ms: 1.0` (24/24 xe đỗ ≤ 0,75 m/s; 16/16 xe chạy ≥ 6,77 m/s)
  - `size_cv: 0.05` (40/41 track ≤ 0,021; tách `seq01 track 3 = 0,1111`)
  - `yaw_jump_deg: 120` (40/41 track = 0,0°; tách `seq03 track 2 = 180,0°`)
  - `v_max_car_ms: 50` (16/16 xe chạy 6,77–13,36 m/s)
  - `no_support_frames: 3` (40/41 track đủ 20 frame; tách `seq04 track 90` chỉ 8 frame)
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ: xem `ket-qua/check_report.md` (8/8 cờ đúng trên `sequence_01..04`; `sequence_02` sạch 0 cờ; đã tách rõ `calib_step` trên `seq01 cam03 f8–19` và `moving_only` trên `seq03 cam05`)
- Quỹ lượt mở ảnh đã dùng: `18 / 30` lượt ở T3 (còn `12` lượt cho hold-out `sequence_05`; chi tiết trong `ket-qua/audit_log.csv`)

## 3. Kết quả sequence kiểm tra (sequence 05)

Tóm tắt cờ phát hiện trong `ket-qua/flags_holdout.csv` sau tag `lock-d27`:

...

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

...

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md`.
- Nếu có làm phần cộng điểm Xưởng tính năng CVAT: xem `ket-qua/cvat_features.md` và mã trong `ket-qua/tinh-nang/`.
