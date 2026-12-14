# Báo cáo cá nhân — PhamDucViet-2A202603265

## 1. Thông tin thành viên

- Họ tên: Phạm Đức Việt
- MSSV: 2A202603265
- Email: 26ai.vietpd@vinuni.edu.vn (GitHub: `phamducviet19`)
- Bí danh & vai trò trong nhóm: P5 — Điều phối và báo cáo (giữ giờ, kiểm mốc `labkit --checkpoint`, quản lý mốc khóa `lock-d27`, tổng hợp `report/team/group_report.md` và điều phối 5 slide `ket-qua/present.pdf`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Điều phối chặng và kiểm mốc bàn giao:** Điều phối nhóm hoàn tất T1 (đối chiếu `TEAM.md`, chạy `python -m labkit --checkpoint team` đạt), theo dõi và kiểm mốc T2 (`python -m labkit --checkpoint thresholds` đạt sau khi chốt `ket-qua/thresholds.yaml`), giữ tiến độ T3 để chuẩn bị khóa tag `lock-d27` trước khi chạy hold-out `sequence_05`.
- **Ngưỡng đã tham gia rà soát và con số làm căn cứ:** Dựa trên `ket-qua/track_health_01..04.csv` (41 track, trong đó 40 track đủ 20 frame):
  - `moving_speed_ms: 1.0` — 24/24 xe đỗ có tốc độ trung vị ≤ 0,75 m/s (cao nhất `seq04 track 3 = 0,75 m/s`) và 16/16 xe chạy ≥ 6,77 m/s (thấp nhất `seq01 track 9 = 6,77 m/s`), nên 1,0 m/s tách dứt khoát hai nhóm.
  - `moving_px: 6.0` — 38/40 track có `median_residual_px` ≤ 4,8 px; ngưỡng 6,0 px tách phần đuôi (`seq03 track 10 = 6,6 px`, `seq04 track 5 = 8,5 px`).
  - `size_cv: 0.05` (40/41 track ≤ 0,021; tách riêng `seq01 track 3 = 0,1111`), `yaw_jump_deg: 120` (40/41 track = 0,0°; tách riêng `seq03 track 2 = 180,0°`), `no_support_frames: 3` (40/41 track đủ 20 frame; tách riêng `seq04 track 90` chỉ có 8 frame và thiếu residual), giữ nguyên `calib_deg: 0.5` theo tiêu chí lô.
- **Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):**
  - `sequence_01 / frame 8 / track 4 / cam03` (cờ `calib_step`, `cam03`, f8–19): **cờ đúng (`correct=yes`)** — xe đỗ `track 4` (`0,36 m/s`) khớp `1,2 px` ở frame 7 nhưng nhảy lên lệch `19,0 px` ngay từ frame 8 (cùng mức với xe chạy `track 7 = 23,6 px`, khớp góc xoay `0,90°` trong `calib_log.json`), xác nhận lỗi calibration (`SNS`).
  - `sequence_04 / frame 5 / track 5 / cam01` (cờ `size_plausible`, `l=9,50 m`): **cờ đúng (`correct=yes`)** — cụm điểm LiDAR và ảnh `cam01` cho thấy đây là xe con dài `4,77 m` (detection rộng `108 px`), nhưng cuboid bị kéo dài gấp đôi `9,50 m` (hình chiếu rộng `156 px`), xác nhận lỗi gán nhãn kích thước (`LBL`).
  - `sequence_05 / frame 12 / track 4 / cam01` & `sequence_05 / frame 15 / track 3 & 8 / cam05` (hold-out T4): **3/3 cờ đúng (`correct=yes`)** — `cam01` nhảy lệch cả xe đỗ (`14,6 px`) lẫn xe chạy (`10,9 px`) từ f12 (`SNS`, xoay `0,70°`), và `track 3 ↔ track 8` hoán đổi ID tại f15 (`95 m/s` & `91 m/s`, `LBL`).
- **Một lần đổi ý khi thấy số liệu mới:** Khi xem `track_health_04.csv`, `track 5` (xe đỗ, tốc độ 0,46 m/s) có `median_residual_px = 8,5 px` — ban đầu dễ nghi lệch calibration vì gần mức 0,5° (≈ 9 px ở tâm ảnh). Tuy nhiên khi đối chiếu cột `l_mean = 9,50 m` (vượt xa dải xe con 3,0–6,0 m) và cờ `size_plausible` trong `ket-qua/flags_04.csv`, trong khi các xe đỗ khác của `sequence_04` (`track 1–4, 6`) chỉ lệch 1,7–4,1 px, tôi đổi hướng đánh giá sang lỗi kích thước cuboid (`LBL`) kéo lệch tâm hình chiếu thay vì vội quy kết lỗi calibration của camera.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** So sánh đồng thời độ lệch hình chiếu (px) của **xe đỗ** (`speed_ms ≤ 1,0 m/s`) và **xe chạy** (`speed_ms > 1,0 m/s`) trên cùng camera và cùng khoảng frame:
  - **Lệch calibration (`calib_step`, mã `SNS`):** không phụ thuộc tốc độ — cả xe đỗ lẫn xe chạy đều lệch cùng hướng, cùng độ lớn (≥ 0,5° ≈ 9 px tại tâm ảnh với `fx = fy = 1000 px`), thường xuất hiện dạng bước nhảy từ một frame rồi giữ nguyên.
  - **Lệch đồng bộ thời gian (`moving_only`, mã `SNS`/`PRC`):** phụ thuộc tốc độ — xe đỗ vẫn khớp ảnh, chỉ xe chạy lệch dọc hướng chuyển động và độ lệch tăng theo tốc độ (`v · Δt`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` và `report/team/`:
  - Kiểm mốc `team` trên `TEAM.md` và mốc `thresholds` trên `ket-qua/thresholds.yaml` + `ket-qua/track_health_01..04.csv` bằng `python -m labkit --checkpoint`.
  - Tổng hợp `report/team/group_report.md` (đang cập nhật theo tiến độ nhóm).
  - Kiểm mốc `flags` trên `ket-qua/flags_01..04.csv`, `ket-qua/audit_log.csv` (trực tiếp xác nhận 2 lượt T3 `seq01 f8 t4 cam03`, `seq04 f5 t5 cam01` và 5 lượt hold-out T4 `seq05 f11/f12 t4/t7 cam01`, `f15 t3/t8 cam05`) và `ket-qua/check_report.md`.
  - Quản lý mốc khóa tag `lock-d27` (commit `6f13e64`), đóng gói và đẩy task `D27-NHOM11-seq05` lên CVAT, cập nhật `ket-qua/flags_holdout.csv` (3/3 đúng) và kiểm đạt mốc `python -m labkit --checkpoint holdout`.
  - Hoàn thiện báo cáo nhóm `report/team/group_report.md` và bộ 5 slide thuyết trình `ket-qua/present.pdf` (chỉ dùng bảng/biểu đồ/số liệu, không dán ảnh dữ liệu).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian (time-sync)** giữa ảnh camera và dữ liệu LiDAR/nhãn cuboid 3D. Vì lệch calibration sẽ làm mọi vật thể lệch như nhau không phụ thuộc tốc độ, còn khi lệch thời gian `Δt`, xe đỗ đứng yên nên vẫn khớp ảnh trong khi xe chạy di chuyển thêm quãng đường `v · Δt` tạo độ lệch 10 px. Mã nguyên nhân gốc chấp nhận: **`SNS`** (đồng bộ đồng hồ cảm biến) hoặc **`PRC`** (quy trình ghép timestamp / xử lý dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Vì `sequence_05` là tập **hold-out** dùng để kiểm chứng khách quan khả năng tổng quát hóa của bộ ngưỡng trên dữ liệu chưa thấy. Nếu xem kết quả `sequence_05` rồi mới chỉnh ngưỡng sẽ gây **rò rỉ dữ liệu và quá khớp (data leakage / overfitting)**, khiến kết quả kiểm tra đẹp giả tạo và không phản ánh đúng chất lượng khi áp dụng lên các lô dữ liệu mới. Gắn tag `lock-d27` cố định bản ngưỡng trong lịch sử Git để chứng minh không chỉnh ngưỡng sau khi chạy hold-out.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời:
     - **Hai nguyên nhân có thể (đều mã `LBL`):**
       1. **Nhầm / hoán đổi ID (`ID swap`):** `track_id` của xe con nhảy sang gán nhầm cho một chiếc xe khác cách đó khoảng ~8 m ở frame kế tiếp (với nhịp 10 Hz, `8 m / 0,1 s = 80 m/s`).
       2. **Lỗi vị trí cuboid đơn lẻ (`bad box`):** không đổi sang xe khác, nhưng chính cuboid của track đó bị vẽ/nhảy sai vị trí đột ngột (lệch khỏi thân xe hoặc rơi vào khoảng trống) ở frame xảy ra cờ.
     - **Một lượt mở ảnh để phân biệt:** Mở đúng **frame xảy ra bước nhảy vận tốc** của `track_id` đó trên camera thấy rõ nhất trong CVAT, đối chiếu ảnh camera và point cloud 3D: nếu cuboid mang `track_id` đó đang **ôm khít một chiếc xe khác** ở vị trí mới thì là **ID swap**; còn nếu cuboid **không ôm chiếc xe hợp lệ nào / nằm trật hẳn khỏi xe thật và cụm điểm LiDAR** thì là **bad box**.
