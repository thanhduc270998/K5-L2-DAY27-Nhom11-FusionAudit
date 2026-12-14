# Bảng đúng/sai của bộ kiểm tra · Day 27

> Quỹ lượt mở ảnh đã dùng ở T3 (seq 01–04): **18 / 30 lượt** (`sequence_01`: 5, `sequence_02`: 2, `sequence_03`: 7, `sequence_04`: 4; tối đa 2 lượt/track — còn lại **12 lượt** cho hold-out `sequence_05`). Chi tiết từng lượt nằm trong `ket-qua/audit_log.csv`.

## 1. Bảng precision theo luật (tất cả 8/8 cờ trên seq 01–04 đều đã xem)

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| `calib_step` | `sequence_01` (`cam03`, f8–19) | 1 | 1 | 1 | 0 | 1/1 | Lệch cả xe đỗ (18,7 px) và xe chạy (20,5 px) từ f8; `calib_log.json` xoay 0,90° (`SNS`) |
| `moving_only` | `sequence_03` (`cam05`, f0–9) | 1 | 1 | 1 | 0 | 1/1 | Xe đỗ khớp 1,9 px, xe chạy lệch 12,5 px (f0–9); thực tế kéo dài qua f9 (`track 8` f10 = 47,9 px; `SNS`/`PRC`) |
| `size_plausible` | `sequence_04` (`track 5`, f0–19) | 1 | 1 | 1 | 0 | 1/1 | Cuboid dài 9,50 m trong khi cụm LiDAR xe con chỉ dài 4,77 m; tạo residual 8,0–9,4 px (`LBL`) |
| `size_drift` | `sequence_01` (`track 3`, f10–19) | 1 | 1 | 1 | 0 | 1/1 | Chiều dài nhảy +25% từ 4,35 m lên 5,44 m tại f10 trong khi cụm LiDAR giữ 4,35 m (`LBL`) |
| `yaw_flip` | `sequence_03` (`track 2`, f6–9) | 1 | 1 | 1 | 0 | 1/1 | Heading lật ngược 180° (`-180° → 0°`) trên f6–9 rồi quay lại `-180°` ở f10 (`LBL`) |
| `implied_speed` | `sequence_03` (`track 4`, `track 6`, f11–12) | 2 | 2 | 2 | 0 | 2/2 | Hai cờ tương ứng cặp hoán đổi ID `track 4 ↔ track 6` tại f12 (bước nhảy 8,45 m / 0,1 s = 84 m/s; `LBL`) |
| `no_support` | `sequence_04` (`track 90`, f4–11) | 1 | 1 | 1 | 0 | 1/1 | 0 điểm LiDAR trong cuboid, không có xe tại vùng chiếu `cam01`/`cam05` — box ma (`LBL`/`MDL`) |
| **Tổng** | **seq 01–04** | **8** | **8** | **8** | **0** | **8/8** | Mỗi luật đều đã xem toàn bộ số cờ hiện có (100% cờ báo) |

## 2. Sequence sạch (`sequence_02`) và kiểm tra độ chặt của ngưỡng

- `ket-qua/flags_02.csv` có **0 cờ**.
- Kiểm tra lại `ket-qua/track_health_02.csv` và số liệu hình chiếu của cả 3 camera trên `sequence_02`:
  - Tất cả 10/10 track đều đủ 20 frame, `l_mean` trong khoảng `4,21–4,63 m`, `size_cv = 0,0`, `max_yaw_jump_deg = 0,0°`, số điểm LiDAR trong hộp ≥ 346 điểm.
  - Độ lệch trung vị hình chiếu ở cả 3 camera đều thấp (`cam01`: xe đỗ 1,7 px / xe chạy 2,3 px; `cam03`: 1,6 / 3,1 px; `cam05`: 2,1 / 2,5 px). Một vài khung hình đơn lẻ ở `track 8` f8–10 (9–18,7 px) xảy ra khi xe đi rất sát mép FOV (`x = 4,08–5,80 m`) ngay trước khi ra khỏi khung hình, không phải lỗi hệ thống.
  - Đã kiểm tra xác suất **2 lượt CVAT** (`sequence_02` f10 `track 4` `cam03` = 1,5 px; f10 `track 9` `cam05` = 2,2 px) đều khớp.
- **Kết luận về ngưỡng:** `sequence_02` là sequence sạch thật; các ngưỡng trong `ket-qua/thresholds.yaml` **không quá lỏng** và **giữ nguyên**, không cần điều chỉnh trước mốc khóa `lock-d27`.

## 3. Phân biệt đồng bộ thời gian và calibration (có số px xe đỗ / xe chạy)

- **Calibration (`sequence_01`, `cam03`, frame 8–19 — mã `SNS`):**
  - Trước bước nhảy (`f00–07`): xe đỗ trung vị `1,4 px`, xe chạy trung vị `2,9 px` (khớp; ví dụ xe đỗ `track 4` f07 = `1,2 px`).
  - Từ `f08–19`: xe đỗ `track 4` lệch `19,0 px` tại f08 (trung vị xe đỗ toàn đoạn f08–19 = `18,7 px`), xe chạy `track 7` (13,05 m/s) lệch `23,6 px` tại f08 (trung vị xe chạy f08–19 = `20,5 px`). Cả xe đỗ lẫn xe chạy lệch cùng bậc (~19–21 px ≈ 1,10°, khớp mức xoay ngoại tham số `0,90°` trong `calib_log.json` từ f8), trong khi `cam01` và `cam05` vẫn ~2–3 px → **lỗi calibration**.
- **Đồng bộ thời gian (`sequence_03`, `cam05`, frame 0–19 — mã `SNS`/`PRC`):**
  - Trên `cam05` đoạn cờ báo `f00–09`: xe đỗ `track 3` lệch `1,0 px` tại f04 (trung vị nhóm xe đỗ = `1,9 px`), trong khi xe chạy `track 8` (10,60 m/s) lệch `18,6 px` tại f04 và `track 10` (12,88 m/s) lệch `58,3 px` tại f00 (trung vị nhóm xe chạy = `12,5 px`; chênh lệch trung vị theo frame `9,7 px`).
  - Kiểm mở rộng sau f09 (`track 8` f10 trên `cam05`): độ lệch tăng lên `47,9 px` (tiếp tục tăng tới `118,5 px` ở f15 khi xe tiến gần camera) trong khi xe đỗ vẫn giữ `2,1 px`. Lý do luật `moving_only` dừng cờ ở f09 là vì hai xe chạy `track 7` và `track 9` đi xa dần (> 30 m) làm hình chiếu px nhỏ xuống 4–7 px kéo trung vị nhóm dưới ngưỡng 6,0 px. Vì xe đỗ khớp toàn sequence và chỉ xe chạy lệch mạnh theo vận tốc/khoảng cách trên duy nhất `cam05` → **lỗi đồng bộ thời gian** kéo dài toàn `sequence_03` trên `cam05`.

### Bảng độ lệch trung vị (px) xe đỗ vs xe chạy theo từng camera × sequence

| Sequence | Camera | Đoạn frame | Xe đỗ trung vị (px) | Xe chạy trung vị (px) | Chênh chạy − đỗ (px) | Nhận định |
| --- | --- | --- | ---: | ---: | ---: | --- |
| `sequence_01` | `cam01` | 0–19 | 2,4 | 2,1 | −0,3 | Khớp |
| `sequence_01` | `cam03` | 0–7 | 1,4 | 2,9 | +1,5 | Khớp trước f8 |
| `sequence_01` | `cam03` | **8–19** | **18,7** | **20,5** | +1,8 | **Lệch calibration (`calib_step`, `SNS`)** |
| `sequence_01` | `cam05` | 0–19 | 2,5 | 2,3 | −0,2 | Khớp |
| `sequence_02` | `cam01` | 0–19 | 1,7 | 2,3 | +0,6 | Khớp (sạch) |
| `sequence_02` | `cam03` | 0–19 | 1,6 | 3,1 | +1,5 | Khớp (sạch) |
| `sequence_02` | `cam05` | 0–19 | 2,1 | 2,5 | +0,4 | Khớp (sạch) |
| `sequence_03` | `cam01` | 0–19 | 2,2 | 1,5 | −0,7 | Khớp |
| `sequence_03` | `cam03` | 0–19 | 2,0 | 2,1 | +0,1 | Khớp |
| `sequence_03` | `cam05` | **0–9** | **1,9** | **12,5** | **+10,6** | **Lệch đồng bộ (`moving_only`, `SNS`/`PRC`)** |
| `sequence_03` | `cam05` | **10–19** | **2,1** | **5,0** (`t8`: 48–119) | +2,9 | Đồng bộ vẫn lệch mạnh ở xe gần (`track 8`) |
| `sequence_04` | `cam01` | 0–19 | 2,5 | 2,3 | −0,2 | Khớp (riêng `track 5` lệch 9,4 px do `size_plausible`) |
| `sequence_04` | `cam03` | 0–19 | 1,8 | 2,8 | +1,0 | Khớp |
| `sequence_04` | `cam05` | 0–19 | 3,1 | 2,4 | −0,7 | Khớp (riêng `track 5` lệch 7,8 px do `size_plausible`) |

> **Lưu ý kiểm chứng (theo `RULES.md`):** Các số liệu định lượng (px, góc xoay, số điểm LiDAR, kích thước cụm điểm) được đối chiếu bằng script từ `labels.json`, `calib_log.json`, `detections_2d.json`, `lidar/*.pcd`; P3 và nhóm xác nhận lại trực tiếp từng lượt `(seq, frame, track_id, cam)` trên CVAT local trước khi chốt khóa `lock-d27`.
