# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: **Nhom11** (Lớp / Level: **L2**)
- Nhánh thực hiện: **A** *(có bổ sung bảng độ lệch trung vị xe đỗ / xe chạy theo từng camera × sequence)*
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định (T2–T3, seq 01–04)

- **Bảng ngưỡng đã khóa tại tag `lock-d27`** (commit `6f13e64`, chi tiết lý do từ `ket-qua/track_health_01..04.csv` xem `ket-qua/thresholds.yaml`; không thay đổi sau khi chạy hold-out):
  - `calib_deg: 0.5` (tiêu chí lô ≈ 9 px tại tâm ảnh `fx = fy = 1000 px`, giữ nguyên), `calib_min_frames: 3` (tách nhiễu 1–2 frame khỏi lỗi kéo dài)
  - `moving_px: 6.0` (38/40 track đủ 20 frame có `median_residual_px ≤ 4,8 px`; tách đuôi `seq03 track 10 = 6,6 px`, `seq04 track 5 = 8,5 px`)
  - `moving_speed_ms: 1.0` (24/24 xe đỗ `≤ 0,75 m/s`; 16/16 xe chạy `≥ 6,77 m/s` — tách sạch hai nhóm)
  - `size_cv: 0.05` (40/41 track `≤ 0,021`; tách riêng `seq01 track 3 = 0,1111`)
  - `yaw_jump_deg: 120` (40/41 track `= 0,0°`; tách riêng `seq03 track 2 = 180,0°`)
  - `v_max_car_ms: 50` (16/16 xe chạy `6,77–13,36 m/s`; tách bước nhảy vị trí / hoán đổi ID)
  - `no_support_frames: 3` (`min_points: 10`; 40/41 track đủ 20 frame, tách riêng `seq04 track 90` chỉ 8 frame và 0 điểm LiDAR)
- **Kết quả kiểm định T3 (`sequence_01..04`):** chi tiết trong `ket-qua/check_report.md` và `ket-qua/flags_01..04.csv`:
  - Tổng cờ phát hiện: **8 cờ**, đã xác nhận **8/8 cờ đúng** (precision theo luật: `calib_step` 1/1, `moving_only` 1/1, `size_plausible` 1/1, `size_drift` 1/1, `yaw_flip` 1/1, `implied_speed` 2/2, `no_support` 1/1).
  - Sequence sạch `sequence_02` báo **0 cờ**; đã kiểm lại phân bố `track_health_02.csv` và kiểm xác suất 2 lượt CVAT (`f10 t4 cam03 = 1,5 px`, `f10 t9 cam05 = 2,2 px`) → xác nhận sạch thật, giữ nguyên ngưỡng.
  - Tách calibration vs đồng bộ: `sequence_01 cam03` (f8–19) lệch cả xe đỗ (`18,7 px`) lẫn xe chạy (`20,5 px`) → **calibration (`SNS`)**; `sequence_03 cam05` khớp xe đỗ (`1,9–2,1 px`) nhưng lệch mạnh xe chạy (`12,5 px` ở f0–9; `track 8` tăng tới `47,9 px` ở f10) → **đồng bộ thời gian (`SNS`/`PRC`)**.
- **Quỹ lượt mở ảnh đã dùng:** **`23 / 30` lượt** (`sequence_01`: 5, `sequence_02`: 2, `sequence_03`: 7, `sequence_04`: 4, `sequence_05`: 5; tối đa 2 lượt/track, đúng giới hạn ≤ 10/sequence và ≤ 3/track; chi tiết trong `ket-qua/audit_log.csv`).

## 3. Kết quả sequence kiểm tra (`sequence_05` — Hold-out T4)

Chạy đúng **một lần** sau tag `lock-d27` bằng nguyên bản `ket-qua/thresholds.yaml`, thu được **3 cờ** trong `ket-qua/flags_holdout.csv` và xác nhận bằng **5 lượt mở ảnh** trong `ket-qua/audit_log.csv` (**3/3 cờ đúng**, không chỉnh lại ngưỡng):

| Cờ trong `flags_holdout.csv` | Phạm vi | Giá trị đo | Xác nhận CVAT & dữ liệu | Kết luận & mã gốc |
| --- | --- | --- | --- | --- |
| `calib_step` | `cam01`, f12–19 | `0.75 deg` | Trước f12: xe đỗ `2,3 px`, xe chạy `2,1 px` (`t4` f11 = `2,9 px`). Từ f12–19: xe đỗ nhảy lên `13,4 px` (`t4` f12 = `14,6 px`), xe chạy `12,4 px` (`t7` f12 = `10,9 px`); `calib_log.json` xoay `0,70°`; `cam03`/`cam05` vẫn khớp `1,7–2,3 px`. | **Đúng (`yes`)** — Lệch calibration `cam01` từ f12 (`SNS`) |
| `implied_speed` | `track 3`, f14–15 | `95 m/s` | Trên `cam05` (camera sạch) tại f15, `track 3` nhảy `9,46 m` từ xe đỗ `(18,91; -6,07)` sang ôm khít xe chạy `(13,63; 1,77)` (vị trí cũ của `track 8`). | **Đúng (`yes`)** — Hoán đổi ID `3 ↔ 8` từ f15 (`LBL`) |
| `implied_speed` | `track 8`, f14–15 | `91 m/s` | Trên `cam05` tại f15, `track 8` nhảy ngược `9,09 m` từ xe chạy sang ôm khít xe đỗ `(18,88; -6,05)` (vị trí cũ của `track 3`). | **Đúng (`yes`)** — Hoán đổi ID `3 ↔ 8` từ f15 (`LBL`) |

- Kết quả hold-out chứng minh bộ ngưỡng khóa tại `lock-d27` tổng quát hóa tốt sang dữ liệu mới: bắt trọn cả lỗi cảm biến (`cam01` calib f12–19) lẫn lỗi gán nhãn (`ID swap` `3 ↔ 8` f15), đạt **precision 3/3** và **0 cờ sai**, đồng thời `cam03` và `cam05` sạch hoàn toàn.

## 4. Quyết định bàn giao và điều kiện (theo đơn vị nhỏ nhất)

Tổng hợp quyết định cho cả 5 sequence × 3 camera (chi tiết đối chiếu trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

| Sequence | Đơn vị (camera / track / đoạn) | Quyết định | Mã gốc | Con số bằng chứng | Điều kiện mở lại (Rework) |
| --- | --- | --- | --- | --- | --- |
| `sequence_01` | `cam03` đoạn `f8–19` | **Rework** | `SNS` | Xe đỗ `18,7 px`, xe chạy `20,5 px` (`1,10°`; `calib_log` xoay `0,90°`) | Hiệu chuẩn lại ngoại tham số `cam03` từ f8 sao cho trung vị xe đỗ & xe chạy ≤ `0,5°` (≈ 9 px) và kiểm lại bằng script + 1 lượt CVAT |
| `sequence_01` | `track 3` đoạn `f10–19` | **Rework** | `LBL` | `l` tăng `+25%` (`4,35 → 5,44 m`), LiDAR thực `4,35 m`, `size_cv = 0,1111` | Chỉnh lại chiều dài cuboid `track 3` khớp cụm LiDAR (`~4,35 m`), chạy lại hết cờ `size_drift` (`size_cv ≤ 0,05`) |
| `sequence_01` | `cam03` (`f0–7`); `cam01`, `cam05` (trừ `track 3` f10–19) | **Release** | — | Độ lệch trung vị `1,4–2,9 px`, không có cờ lỗi khác | — |
| `sequence_02` | Toàn bộ `cam01`, `cam03`, `cam05` (`f0–19`) | **Release** | — | `0` cờ (`flags_02.csv`), xe đỗ `1,6–2,1 px`, xe chạy `2,3–3,1 px`, 2 lượt CVAT khớp `1,5–2,2 px` | — |
| `sequence_03` | `cam05` toàn bộ `f0–19` | **Rework** | `SNS`/`PRC` | Xe đỗ khớp `1,9–2,1 px`, xe chạy lệch `12,5 px` (f0–9, gap `9,7 px`) và `track 8` tới `47,9 px` (f10) | Đồng bộ lại timestamp `cam05` sao cho `moving − static ≤ 6,0 px` và kiểm lại xe chạy gần (`track 8`, `track 10`) khớp ảnh trên CVAT |
| `sequence_03` | `track 2` đoạn `f6–9` | **Rework** | `LBL` | `yaw_flip` `180,0°` (`-180° → 0°` trên f6–9) | Chỉnh lại hướng đầu xe `track 2` về `-180°` trên f6–9, đảm bảo `max_yaw_jump_deg ≤ 120°` |
| `sequence_03` | `track 4` & `track 6` đoạn `f12–19` | **Rework** | `LBL` | `ID swap` `4 ↔ 6` tại f12 (`implied_speed = 84 m/s`, bước nhảy `8,45 m / 0,1 s`) | Khôi phục ID liên tục đúng cho `track 4` và `track 6` từ f12–19, chạy lại `implied_speed ≤ 50 m/s` |
| `sequence_03` | `cam01`, `cam03` (phần ngoài nhãn `track 2, 4, 6`) | **Release** | — | Xe đỗ `2,0–2,2 px`, xe chạy `1,5–2,1 px`, không lệch calib/sync | — |
| `sequence_04` | `track 5` đoạn `f0–19` | **Rework** | `LBL` | `size_plausible`: cuboid `l = 9,50 m` trên cụm LiDAR xe con chỉ `4,77 m` (lệch tâm `7,8–9,4 px`) | Co chiều dài cuboid `track 5` khớp cụm LiDAR (`~4,77 m`, trong `[3,0; 6,0] m`), hết cờ `size_plausible` |
| `sequence_04` | `track 90` đoạn `f4–11` | **Rework** | `LBL`/`MDL` | `no_support`: `0` điểm LiDAR trong hộp, không có xe trên `cam01`/`cam05` (box ma) | Xóa bỏ box ma `track 90` trên f4–11, chạy lại hết cờ `no_support` |
| `sequence_04` | `cam01`, `cam03`, `cam05` (các track `1–4, 6–10`) | **Release** | — | Xe đỗ `1,8–3,1 px`, xe chạy `2,3–2,8 px`, không lệch calib/sync | — |
| `sequence_05` | `cam01` đoạn `f12–19` | **Rework** | `SNS` | `calib_step`: xe đỗ `13,4 px`, xe chạy `12,4 px` (`0,75°`; `calib_log` xoay `0,70°`) | Hiệu chuẩn lại ngoại tham số `cam01` từ f12 sao cho trung vị xe đỗ & xe chạy ≤ `0,5°` (≈ 9 px) và kiểm lại CVAT |
| `sequence_05` | `track 3` & `track 8` đoạn `f15–19` | **Rework** | `LBL` | `ID swap` `3 ↔ 8` tại f15 (`implied_speed` `95 m/s` & `91 m/s`, bước nhảy `9,1–9,5 m`) | Khôi phục ID liên tục đúng cho `track 3` (xe đỗ) và `track 8` (xe chạy) từ f15–19, `implied_speed ≤ 50 m/s` |
| `sequence_05` | `cam01` (`f0–11`); `cam03`, `cam05` (ngoài cặp `3`/`8` từ f15) | **Release** | — | Độ lệch trung vị `1,7–2,9 px`, không có cờ lỗi khác | — |

## 5. Tổng hợp đóng góp và trình bày

- Chi tiết đóng góp cá nhân và 3 câu Exit ticket của từng thành viên nằm trong `report/team/<MSSV>_<HoTen>.md`.
- Bộ 5 slide trình bày (bảng số liệu, biểu đồ và sơ đồ — không dán ảnh dữ liệu): xem `ket-qua/present.pdf`.
- Ghi chú minh bạch: nhóm không làm phần cộng điểm Xưởng tính năng CVAT (`ket-qua/cvat_features.md`), tập trung hoàn thiện trọn vẹn quy trình kiểm định T1–T6 và đối chiếu bằng chứng từng lượt trên CVAT local.
