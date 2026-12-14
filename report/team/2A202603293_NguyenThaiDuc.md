# Báo cáo cá nhân — NguyenThaiDuc-2A202603293

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thái Đức
- MSSV: 2A202603293
- Email: 26ai.ducnt7@vinuni.edu.vn (GitHub: `Theduckyman124`)
- Bí danh & vai trò trong nhóm: P1 · Trưởng phân tích (đọc phân bố track từ `track_health_01..04.csv`, đề xuất ngưỡng và ghi `# lý do:` vào `ket-qua/thresholds.yaml`, rà ngưỡng trước `lock-d27`, kiểm soát giữ nguyên ngưỡng trên hold-out `sequence_05` và đối chiếu bằng chứng cho `qc6.csv`/`decision.md`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và con số làm căn cứ (`ket-qua/thresholds.yaml`):**
  - `calib_deg: 0.5` (giữ nguyên tiêu chí lô, `0,5° ≈ 9 px` ở tâm ảnh `fx = 1000 px`) và `calib_min_frames: 3` để tách nhiễu 1–2 frame khỏi lệch calibration kéo dài.
  - `moving_speed_ms: 1.0` — phân bố tốc độ trên `sequence_01..04` tách làm 2 cụm rõ rệt: `24/24` xe đỗ `≤ 0,75 m/s` (lớn nhất `seq04 track 3 = 0,75 m/s`) và `16/16` xe chạy `≥ 6,77 m/s` (nhỏ nhất `seq01 track 9 = 6,77 m/s`).
  - `moving_px: 6.0` — `38/40` track có residual ghi nhận `≤ 4,8 px` (`seq03 track 1 = 4,8 px`), tách rõ hai ngoại lệ đuôi phân bố là `seq03 track 10 = 6,6 px` và `seq04 track 5 = 8,5 px`.
  - `size_cv: 0.05` — `40/41` track có `size_cv ≤ 0,021` (`seq03 track 6 = 0,021`), tách rõ ngoại lệ duy nhất `seq01 track 3 = 0,1111`.
  - `yaw_jump_deg: 120` — `40/41` track bằng `0,0°`, tách rõ `seq03 track 2 = 180,0°`.
  - `v_max_car_ms: 50` — `16/16` xe chạy thực tế nằm trong `6,77–13,36 m/s`, ngưỡng `50 m/s` bắt an toàn các bước nhảy vị trí bất thường (`84 m/s` ở `seq03 track 4 & 6`).
  - `no_support_frames: 3` — `40/41` track tồn tại đủ `20` frame, chỉ `seq04 track 90` xuất hiện `8` frame (`f4–11`) và thiếu hoàn toàn residual do `0` điểm LiDAR.
- **Một cờ đã xem và đối chiếu (seq / frame / track / camera, đúng hay sai, vì sao):**
  - `sequence_01 / frame 8 / track 4 & 7 / cam03` (cờ `calib_step`, `1,10 deg`, f8–19): **cờ đúng (`correct=yes`)**. Trước frame 8 (`f7`), xe đỗ `track 4` khớp `cam03` (`1,2 px`). Đúng tại frame 8, cả xe đỗ `track 4` nhảy lệch `19,0 px` lẫn xe chạy `track 7` lệch `23,6 px` cùng hướng (trung vị f8–19: xe đỗ `18,7 px`, xe chạy `20,5 px`; `calib_log` xoay `0,90°`), xác nhận lỗi calibration (`SNS`).
- **Một lần đổi ý khi thấy số liệu mới:**
  - Khi thấy `sequence_02` cho `0` cờ trong `ket-qua/flags_02.csv`, tôi từng cân nhắc hạ `moving_px` xuống `4,5 px` để xem có bắt sót lỗi nhỏ nào không. Nhưng khi kiểm lại `track_health_02.csv` (`size_cv = 0,0`, `max_yaw_jump_deg = 0,0°`, toàn bộ residual các cam chỉ `1,6–3,1 px`) và hai lượt xác nhận CVAT trên `track 4` (`1,5 px`, `388` điểm LiDAR) và `track 9` (`2,2 px`), tôi đổi ý và giữ nguyên `moving_px: 6.0` để tránh báo nhầm trên dữ liệu sạch.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:**
  - Dựa vào phản ứng theo vận tốc giữa hai nhóm đã tách bởi `moving_speed_ms = 1.0`: nếu **xe đỗ và xe chạy lệch xấp xỉ nhau theo bước nhảy** (`seq01 cam03`: `18,7 px` vs `20,5 px`) là **calibration (`calib_step`)**; nếu **xe đỗ khớp (`1,9 px`) còn chỉ xe chạy lệch mạnh (`12,5 px`, `track 8` tới `47,9 px`)** là **đồng bộ thời gian (`moving_only`)**.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `ket-qua/thresholds.yaml`: toàn bộ 8 ngưỡng kèm dòng `# lý do:` dẫn chứng số liệu từ `ket-qua/track_health_01..04.csv` (giữ nguyên nguyên bản sau tag `lock-d27` commit `6f13e64`).
  - Đối chiếu số liệu phân bố với `ket-qua/flags_01..04.csv` (`8/8` cờ đúng, `0` cờ sai) và `ket-qua/audit_log.csv` (`23/30` lượt mở ảnh).
  - Rà soát giữ nguyên ngưỡng trên hold-out `ket-qua/flags_holdout.csv` (`sequence_05`): bắt trọn `3/3` cờ đúng (`cam01` f12–19 `calib_step 0.75 deg`, `track 3` `95 m/s` và `track 8` `91 m/s` hoán đổi ID `3 ↔ 8` ở f14–15, `0` cờ sai) mà không chỉnh sửa `thresholds.yaml`.
  - Đối chiếu ngưỡng và bằng chứng cùng P4 cho `ket-qua/check_report.md`, `ket-qua/qc6.csv` và `ket-qua/decision.md`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng ở **đồng bộ thời gian (time-sync)** giữa camera và LiDAR/cuboid 3D. Xe đỗ đứng yên nên sai lệch timestamp không làm lệch hình chiếu, còn xe chạy với vận tốc `v` sẽ dịch thêm `v · Δt` gây lệch `10 px`. Mã nguyên nhân gốc: **`SNS`** hoặc **`PRC`**.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ `sequence_05` là tập **hold-out** độc lập, tránh **rò rỉ dữ liệu (data leakage)** và **quá khớp (overfitting)** khi chỉnh ngưỡng theo lỗi nhìn thấy trên tập kiểm tra.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời:
     - **Hai nguyên nhân có thể (`LBL`):** (1) **Hoán đổi ID (`ID swap`)** sang một xe hợp lệ khác ở frame kế tiếp; (2) **Box đặt sai vị trí (`bad box`)** làm tâm cuboid nhảy đột ngột.
     - **Một lượt mở ảnh để phân biệt:** Mở đúng **frame xảy ra bước nhảy** trong CVAT trên camera rõ nhất: nếu cuboid mới **ôm khít một xe thật khác** thì là **ID swap**, nếu **nằm trật khỏi xe hoặc vào khoảng trống** thì là **bad box**.
