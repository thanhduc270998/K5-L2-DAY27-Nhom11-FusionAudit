# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `cam03` f8–19 (`1,10 deg`); xe đỗ track 4 lệch `19,0 px`, xe chạy track 7 lệch `23,6 px` (`SNS`) |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `cam05` f0–9 (`moving-static 9,7 px`); xe đỗ track 3 khớp `1,0 px`, xe chạy track 8 lệch `18,6 px` f4 và `47,9 px` f10 (`SNS`/`PRC`) |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | Track 5 f0–19 (`l=9,50 m`) trong khi xe thật/LiDAR dài `~4,77 m` (`LBL`) |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | Track 3 f10–19 giãn `4,35 → 5,44 m` (+25%) trên `cam01` & `cam05` (`LBL`) |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | Track 4 & track 6 f11–12 (`84 m/s`), hoán đổi ID `4 ↔ 6` (`LBL`) |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | Track 90 f4–11 (`0` điểm LiDAR, không có xe trên `cam01`/`cam05`, box ma `LBL`/`MDL`) |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó:
- `sequence_02` có `0` cờ báo trong `ket-qua/flags_02.csv`. Đã kiểm tra xác suất 2 lượt trên CVAT (`track 4` `0,41 m/s` khớp `cam03` f10 `1,5 px`, `388` điểm LiDAR; `track 9` `11,09 m/s` khớp `cam05` f10 `2,2 px`) và đối chiếu `ket-qua/track_health_02.csv` (10/10 track `size_cv = 0,0`, `max_yaw_jump_deg = 0,0°`, trung vị residual `1,6–3,1 px`). Kết luận `sequence_02` sạch thật và **giữ nguyên bộ ngưỡng** (không cần siết thêm).

Phân biệt đồng bộ và calibration:
- **Calibration (`calib_step`)**: `sequence_01` trên `cam03` frame `8–19` — xe đỗ `track 4` lệch `19,0 px` tại f8 (trung vị nhóm xe đỗ f8–19 = `18,7 px`), xe chạy `track 7` lệch `23,6 px` cùng hướng (trung vị nhóm xe chạy f8–19 = `20,5 px`); độ lệch không phụ thuộc vận tốc (`SNS`).
- **Đồng bộ thời gian (`moving_only`)**: `sequence_03` trên `cam05` frame `0–9` (kéo dài qua f10) — xe đỗ `track 3` khớp `1,0 px` tại f4 (trung vị nhóm xe đỗ f0–9 = `1,9 px`), xe chạy `track 8` lệch `18,6 px` tại f4 và `47,9 px` tại f10 (trung vị nhóm xe chạy f0–9 = `12,5 px`); chỉ xe chạy bị lệch (`SNS`/`PRC`).

Nhánh thực hiện: **Nhánh A** (chỉ dùng bộ 6 luật có sẵn và tinh chỉnh ngưỡng; tổng cộng `8/8` cờ đều đúng, `18/30` lượt mở ảnh trong `ket-qua/audit_log.csv`).
