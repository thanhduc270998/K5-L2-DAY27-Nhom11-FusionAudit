# Báo cáo cá nhân — NguyenPhuongNga-2A202603335

## 1. Thông tin thành viên

- Họ tên: Nguyễn Phương Nga
- MSSV: 2A202603335
- Email: 26ai.nganp@vinuni.edu.vn (GitHub: `Russia-phanng`)
- Bí danh & vai trò trong nhóm: P2 — Trưởng công cụ (chạy `labkit` và `scripts/fusion_checks_l2.py`, quản lý các tệp đầu ra `track_health_01..04.csv` và `flags_01..04.csv`, điền `checked`/`correct` theo kết quả xác nhận của P3, kiểm chuẩn tên và cấu trúc cột CSV, và chạy `sequence_05` đúng một lần sau tag `lock-d27`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Công cụ và đầu ra đã chạy:** Khai báo phân công trong `TEAM.md`, chạy `python -m labkit --health sequence_02` tạo `ket-qua/track_health_02.csv`, và chạy `scripts/fusion_checks_l2.py` với `ket-qua/thresholds.yaml` tạo `ket-qua/flags_01.csv` (2 cờ), `ket-qua/flags_02.csv` (0 cờ), `ket-qua/flags_03.csv` (4 cờ), đồng thời kiểm soát chuẩn cột CSV (`checked`/`correct`) cho cả 4 tệp `flags_01..04.csv`.
- **Ngưỡng đã tham gia đề xuất / rà soát và con số làm căn cứ:**
  - `size_cv: 0.05` — đối chiếu toàn bộ 41 track trong `ket-qua/track_health_01..04.csv`, 40/41 track có `size_cv ≤ 0,021` (riêng 10/10 track của `sequence_02` đều bằng `0,0`), chỉ duy nhất `sequence_01 track 3` đạt `0,1111`; ngưỡng `0,05` nằm giữa khoảng trống phân bố nên bắt đúng lỗi trôi kích thước mà không gây báo nhầm.
  - `no_support_frames: 3` (cùng `min_points: 10`) — 40/41 track tồn tại đủ 20 frame với > 300 điểm LiDAR trong hộp, trong khi `sequence_04 track 90` chỉ xuất hiện 8 frame (`f4–11`) và có `0` điểm LiDAR, nên yêu cầu ≥ 3 frame liên tiếp dưới 10 điểm tách gọn box ma.
  - `calib_min_frames: 3` (giữ nguyên `calib_deg: 0.5` theo tiêu chí lô) — giúp loại bỏ nhiễu đơn lẻ 1–2 frame gần mép ảnh mà vẫn bắt trọn bước nhảy calibration kéo dài 12 frame ở `sequence_01 cam03` (`f8–19`, `1,10 deg`).
- **Một cờ đã kiểm và đối chiếu (seq / frame / track / camera, đúng hay sai, vì sao):**
  - `sequence_01 / frame 10 / track 3 / cam01` (cờ `size_drift`, `+25% vs first frames`, f10–19): **cờ đúng (`correct=yes`)**. Ở các frame `0–9`, cuboid `track 3` giữ `l = 4,35 m`, khớp sát cụm điểm LiDAR (`4,35 × 1,92 m`) và detection 2D (`180 px` so với `181 px`). Từ frame 10 đến 19, chiều dài cuboid đột ngột giãn lên `5,44 m` trong khi cụm điểm LiDAR không đổi và hình chiếu trên `cam01` rộng hơn detection thật tới `20 px` (`201 px` vs `181 px`) → xác nhận lỗi trôi kích thước nhãn (`LBL`).
- **Một lần đổi ý khi thấy số liệu mới:**
  - Khi chạy `fusion_checks_l2.py` trên `sequence_02` thu được `ket-qua/flags_02.csv` có `0` cờ, ban đầu tôi lo ngại bộ ngưỡng của nhóm đặt hơi lỏng nên kiểm tra kỹ lại bảng `track_health_02.csv` và lọc mọi khung hình có residual > 7 px trên `sequence_02`. Số liệu cho thấy cả 10/10 track đều có `size_cv = 0,0`, `max_yaw_jump_deg = 0,0°`, `l_mean = 4,21–4,63 m`, độ lệch trung vị cả 3 camera chỉ `1,6–3,1 px`; các điểm lệch `9–18,7 px` ở `track 8` (f8–10) chỉ xuất hiện khi xe chạy sát mép khung hình (`x = 4,08–5,80 m`) ngay trước khi ra khỏi FOV. Do đó tôi đổi ý, kết luận `sequence_02` sạch thật và giữ nguyên bộ ngưỡng thay vì siết chặt làm tăng cờ sai.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:**
  - So sánh độ lệch hình chiếu (px) giữa hai nhóm **xe đỗ** (`speed_ms ≤ 1,0 m/s`) và **xe chạy** (`speed_ms > 1,0 m/s`) trên cùng một camera:
    - **Calibration (`calib_step`, mã `SNS`):** không phụ thuộc vận tốc — cả xe đỗ lẫn xe chạy lệch cùng hướng và xấp xỉ cùng độ lớn theo dạng bước nhảy kéo dài (như `sequence_01 cam03` f8–19: xe đỗ `18,7 px`, xe chạy `20,5 px`).
    - **Đồng bộ thời gian (`moving_only`, mã `SNS`/`PRC`):** phụ thuộc vận tốc — xe đỗ khớp sát ảnh (`~1,9–2,1 px`) trong khi chỉ xe chạy lệch mạnh theo hướng chuyển động và tăng khi xe chạy nhanh hoặc tiến gần camera (như `sequence_03 cam05`: xe đỗ `1,9 px`, xe chạy `12,5 px` ở f0–9 và `track 8` tới `47,9 px` ở f10).

## 3. Bằng chứng

- Các tệp và dòng đã tạo / phụ trách trong `ket-qua/` và `TEAM.md`:
  - `TEAM.md`: cập nhật thông tin thành viên và phân công vai trò P2.
  - `ket-qua/track_health_02.csv`: bảng sức khỏe track của `sequence_02` (10 track, tất cả ổn định).
  - `ket-qua/flags_01.csv` (2 cờ), `ket-qua/flags_02.csv` (0 cờ), `ket-qua/flags_03.csv` (4 cờ) và rà soát đồng bộ cột `checked`/`correct` trên `ket-qua/flags_01..04.csv` theo kết quả xác nhận trong `ket-qua/audit_log.csv`.
  - `ket-qua/flags_holdout.csv`: phụ trách chạy đúng một lần trên `sequence_05` bằng `ket-qua/thresholds.yaml` sau khi P5 xác nhận đã push tag `lock-d27` *(cập nhật kết quả sau T4)*.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nhiều khả năng là **lệch đồng bộ thời gian (time-sync)** giữa camera và LiDAR/nhãn cuboid 3D. Nếu là lỗi calibration thì mọi vật thể trên ảnh (cả xe đỗ lẫn xe chạy) đều bị dời một góc như nhau; còn khi có độ trễ thời gian `Δt`, xe đỗ không di chuyển nên vẫn khớp ảnh, chỉ xe đang chạy đi thêm quãng đường `v · Δt` mới bị lệch 10 px. Mã nguyên nhân gốc: **`SNS`** (lệch đồng bộ phần cứng/cảm biến) hoặc **`PRC`** (lỗi quy trình đồng bộ/ghép timestamp).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Vì `sequence_05` là tập **hold-out** dùng để kiểm định độc lập xem bộ ngưỡng chọn từ `sequence_01..04` có tổng quát hóa tốt sang dữ liệu mới hay không. Nếu xem kết quả `sequence_05` rồi mới chỉnh lại ngưỡng sẽ xảy ra **rò rỉ dữ liệu / quá khớp (data leakage / overfitting)**, khiến kết quả đo trên hold-out không còn phản ánh đúng năng lực phát hiện lỗi thực tế. Tag `lock-d27` cố định bản ngưỡng trong Git để bảo đảm tính minh bạch trước khi chạy hold-out.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời:
     - **Hai nguyên nhân có thể (cùng mã `LBL`):**
       1. **Hoán đổi ID (`ID swap`):** ở frame nhảy bước, `track_id` của xe con bị gắn nhầm sang một chiếc xe khác cách đó khoảng ~8 m (với chu kỳ `0,1 s/frame`, `8 m / 0,1 s = 80 m/s`).
       2. **Cuboid đặt sai vị trí (`bad box`):** không bị đổi sang xe khác, nhưng cuboid của track đó bị vẽ/trượt sai vị trí đột ngột ra khỏi thân xe thật tại frame bị gắn cờ.
     - **Một lượt mở ảnh để phân biệt:** Mở đúng **frame xảy ra bước nhảy vận tốc** của `track_id` đó trong CVAT trên camera nhìn rõ nhất, quan sát đồng thời ảnh camera và point cloud 3D: nếu cuboid mang `track_id` đó **ôm khít một chiếc xe hợp lệ khác** tại vị trí mới thì là **ID swap**; nếu cuboid **nằm trật khỏi thân xe hoặc rơi vào vùng trống không khớp cụm điểm LiDAR nào** thì là **bad box**.
