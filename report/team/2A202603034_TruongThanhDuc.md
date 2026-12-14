# Báo cáo cá nhân — TruongThanhDuc-2A202603034

## 1. Thông tin thành viên

- Họ tên: Trương Thành Đức
- MSSV: 2A202603034
- Email / GitHub: `26ai.ductt2@vinuni.edu.vn`
- Bí danh & vai trò trong nhóm: P3 — Trưởng xác nhận (ghi nhận quan sát T1, điều phối lượt mở CVAT, là người duy nhất quản lý và cập nhật `ket-qua/audit_log.csv`, theo dõi ngân sách 30 lượt mở ảnh)

## 2. Phần việc phụ trách và đóng góp cụ thể

- **T1 & T2:** Ghi nhận quan sát ba nhân chứng tại frame 0 `sequence_01` vào `TEAM.md` (`track 4` xe đỗ lệch 1,3–2,9 px và `track 8` xe chạy lệch 0,3–1,2 px, cả ba nhân chứng đồng thuận); chạy kiểm tra sức khỏe `track_health_03.csv` và rà soát dấu hiệu bất thường cùng nhóm.
- **Ngưỡng đã tham gia rà soát và con số làm căn cứ:**
    - `moving_px: 6.0` và `moving_speed_ms: 1.0` — dựa trên `track_health_01..04.csv`: 24/24 xe đỗ ≤ 0,75 m/s, 16/16 xe chạy ≥ 6,77 m/s và 38/40 track có `median_residual_px` ≤ 4,8 px; ngưỡng 6,0 px tách rõ đuôi bất thường (`seq03 track 10 = 6,6 px`, `seq04 track 5 = 8,5 px`) và bắt chính xác lỗi đồng bộ `cam05` của `sequence_03` (`moving-static = 9,7 px`).
    - `yaw_jump_deg: 120` và `v_max_car_ms: 50` — 40/41 track có `max_yaw_jump_deg = 0,0°` (tách `seq03 track 2 = 180,0°`), 16/16 xe chạy 6,77–13,36 m/s (tách cặp `ID swap` `seq03 track 4/6 = 84 m/s`).
- **Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):**
    - `sequence_03 / frame 4 / track 8 / cam05` (đối chiếu cùng mốc xe đỗ `sequence_03 / frame 4 / track 3 / cam05`) cho cờ `moving_only` (`cam05`, f0–9): **cờ đúng (`correct=yes`)**. Trên cùng camera `cam05` tại frame 4, xe đỗ `track 3` khớp sát ảnh (`1,0 px`) nhưng xe chạy `track 8` (`10,60 m/s`) lệch tới `18,6 px` (và tăng lên `47,9 px` ở frame 10 khi tiến gần camera), khẳng định lỗi đồng bộ thời gian (`SNS`/`PRC`) chứ không phải lệch calibration.
- **Một lần đổi ý khi thấy số liệu mới:**
    - Ban đầu theo cờ `moving_only` trong `flags_03.csv`, tôi nghĩ lỗi đồng bộ trên `sequence_03 cam05` chỉ xảy ra ở đoạn `frame 0–9` rồi tự hết từ `frame 10`. Khi kiểm tra thêm lượt `sequence_03 / frame 10 / track 8 / cam05` và bảng độ lệch theo từng track, thấy `track 8` vẫn lệch `47,9 px` (tăng tới `118,5 px` ở f15) còn lý do cờ tắt sau f09 chỉ vì `track 7` và `track 9` đi ra xa > 30 m nên hình chiếu pixel thu nhỏ dưới ngưỡng 6 px. Do đó tôi cập nhật nhận định sang lỗi đồng bộ `cam05` kéo dài suốt `sequence_03` chứ không chỉ f0–9.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:**
    - So sánh song song **xe đỗ** và **xe chạy** trên cùng một camera và cùng frame: nếu cả xe đỗ lẫn xe chạy đều lệch cùng hướng và cùng mức (như `seq01 cam03` f8–19: xe đỗ 18,7 px, xe chạy 20,5 px) là **calibration (`SNS`)**; nếu xe đỗ khớp (≤ 2 px) còn chỉ xe chạy lệch mạnh và tỷ lệ theo tốc độ/khoảng cách (như `seq03 cam05`: xe đỗ 1,9 px, xe chạy 12,5 px) là **đồng bộ thời gian (`SNS`/`PRC`)**.

## 3. Bằng chứng

- Các tệp và dòng phụ trách trong `ket-qua/` và `TEAM.md`:
    - `TEAM.md`: cập nhật mục Ghi nhận T1 · Ba nhân chứng (frame 0, `sequence_01`).
    - `ket-qua/track_health_03.csv`: bảng sức khỏe track của `sequence_03`.
    - `ket-qua/audit_log.csv`: 18 lượt xác nhận cho `sequence_01..04` (16 lượt trực tiếp `reviewer=P3`, 2 lượt `reviewer=P5`; trong ngân sách 18/30 lượt, tối đa 7 lượt/sequence và 2 lượt/track, giữ lại 12 lượt cho hold-out `sequence_05`).
    - `ket-qua/flags_01.csv`, `ket-qua/flags_03.csv`, `ket-qua/flags_04.csv`: điền `checked=yes`, `correct=yes` cho toàn bộ 8/8 cờ đã kiểm chứng.
    - `ket-qua/check_report.md`: bảng precision dạng `đúng/đã xem` (8/8), kiểm tra sequence sạch `sequence_02` và bảng tách calibration vs đồng bộ.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
    - Trả lời: Nhiều khả năng là **lệch đồng bộ thời gian (time-sync)** giữa ảnh camera và LiDAR/nhãn 3D, không phải lệch calibration (vì lệch calibration làm cả xe đỗ lẫn xe chạy lệch như nhau; còn khi lệch timestamp `Δt`, xe đỗ đứng yên nên vẫn khớp ảnh, chỉ xe chạy dịch chuyển thêm `v · Δt` gây lệch 10 px). Mã nguyên nhân gốc: **`SNS`** (đồng bộ cảm biến) hoặc **`PRC`** (quy trình ghép timestamp / xử lý dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
    - Trả lời: `sequence_05` là tập **hold-out** để đo khách quan khả năng tổng quát hóa của bộ ngưỡng trên dữ liệu chưa nhìn thấy. Nếu xem kết quả `sequence_05` rồi mới chỉnh ngưỡng thì sẽ bị **rò rỉ dữ liệu / quá khớp (data leakage / overfitting)**, làm kết quả đánh giá không còn trung thực. Khóa ngưỡng bằng tag `lock-d27` trên Git giúp cố định bộ ngưỡng trước khi chạy hold-out.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
    - Trả lời:
        - **Hai nguyên nhân có thể (`LBL`):** (1) **Hoán đổi ID (`ID swap`)**: `track_id` của xe con nhảy sang gán nhầm vào một chiếc xe khác ở cách khoảng ~8 m ở frame sau (`8 m / 0,1 s = 80 m/s`); (2) **Lỗi đặt cuboid (`bad box`)**: cuboid của chính track đó bị vẽ/nhảy lệch vị trí ra chỗ sai hoặc khoảng trống ở frame xảy ra cờ.
        - **Một lượt mở ảnh để phân biệt:** Mở đúng **frame xảy ra bước nhảy vận tốc** của `track_id` đó trên camera thấy rõ nhất trong CVAT, nhìn cả ảnh camera và point cloud 3D: nếu cuboid mang `track_id` đó đang **ôm khít một chiếc xe khác** tại vị trí mới thì là **ID swap** (tương tự `seq03` `track 4 ↔ track 6` tại f12); nếu cuboid **nằm lệch khỏi xe thật / rơi vào khoảng trống không có cụm điểm xe** thì là **bad box**.
