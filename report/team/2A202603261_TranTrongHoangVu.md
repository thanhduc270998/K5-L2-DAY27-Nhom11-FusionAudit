# Báo cáo cá nhân — TranTrongHoangVu-2A202603261

## 1. Thông tin thành viên

- Họ tên: Trần Trọng Hoàng Vũ
- MSSV: 2A202603261
- Email: 26ai.vutth@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P4 · Trưởng QC (tổng hợp bằng chứng, điền `ket-qua/qc6.csv` và `ket-qua/decision.md`, kiểm nguyên nhân gốc và điều kiện bàn giao; phụ trách `sequence_04`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và con số làm căn cứ:**
  - Chạy sức khỏe `sequence_04` (`ket-qua/track_health_04.csv`, 11 track), phát hiện sớm hai ngoại lệ làm căn cứ rà ngưỡng cùng P1: `track 5` có `l_mean = 9,5 m` (`median_residual_px = 8,5 px`) vượt xa giới hạn trên `car_size_range.l = 6,0 m`, và `track 90` chỉ tồn tại `8` frame (`f4–11`), `speed_ms = 0,0`, thiếu residual (`no_support_frames: 3`, `min_points: 10`).
  - Đối chiếu `moving_px: 6.0` và `moving_speed_ms: 1.0` trên toàn bộ 41 track của `sequence_01..04`: toàn bộ `24/24` xe đỗ đều `≤ 0,75 m/s` (cao nhất `seq04 track 3 = 0,75 m/s`) và `16/16` xe chạy `≥ 6,77 m/s`, giúp tách rõ nhóm xe đỗ và xe chạy khi phân biệt calibration với đồng bộ thời gian.
- **Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):**
  - `sequence_04 / frame 5 / track 5 / cam01 & cam05` (cờ `size_plausible`, `l=9,50 w=1,77 h=1,50`, f0–19): **cờ đúng (`correct=yes`)**. Trên ảnh `cam01`/`cam05` và cụm điểm LiDAR, đối tượng thực tế chỉ là xe con dài `~4,77 m` (detection 2D rộng `108–111 px` trong khi hình chiếu cuboid dài tới `156 px`, lệch tâm `8,0 px` do đầu/đuôi hộp kéo dài gấp đôi); xác nhận lỗi vẽ quá kích thước (`LBL`).
  - Ngoài ra ở `sequence_04`, cờ `no_support` ở `track 90` (`f4–11`) cũng được xác nhận đúng (`correct=yes`) trên `cam01` f6 và `cam05` f8: `0` điểm LiDAR bên trong cuboid `(22,0; -9,0)` và cách detection gần nhất `149–157 px` (box ma `LBL`/`MDL`).
- **Một lần đổi ý khi thấy số liệu mới:**
  - Ban đầu khi thấy `track 5` của `sequence_04` có `l_mean = 9,5 m` và `median_residual_px = 8,5 px` trong `track_health_04.csv`, tôi dự đoán có thể đây là xe buýt/xe tải dài nên rule `size_plausible` báo nhầm hoặc camera `cam05` bị lệch nhẹ. Nhưng khi đối chiếu trên `cam01` f5 và `cam05` f5 trong `audit_log.csv`, các xe khác vẫn khớp `~2 px` và cụm điểm LiDAR chỉ dài `~4,77 m` (`det = 108 px` vs `proj = 156 px`), nên tôi đổi ý từ nghi ngờ xe tải/calib sang kết luận chắc chắn lỗi nhãn `LBL` trên `track 5`.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:**
  - So sánh độ lệch hình chiếu (px) của **xe đỗ** và **xe chạy** trên cùng camera và cùng khoảng frame:
    - **Lỗi calibration (`calib_step`, mã `SNS`):** cả xe đỗ lẫn xe chạy đều dịch cùng hướng với độ lớn tương đương nhau theo bước nhảy theo frame (ví dụ `sequence_01 cam03` f8–19: xe đỗ `18,7 px`, xe chạy `20,5 px`).
    - **Lỗi đồng bộ thời gian (`moving_only`, mã `SNS`/`PRC`):** xe đỗ vẫn khớp sát ảnh còn chỉ xe chạy bị lệch tăng theo tốc độ và khoảng cách tới camera (ví dụ `sequence_03 cam05` f0–9: xe đỗ `1,9 px`, xe chạy `12,5 px`, riêng `track 8` tới `47,9 px` ở f10).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` và `report/team/`:
  - `ket-qua/track_health_04.csv`: bảng sức khỏe 11 track của `sequence_04`.
  - `ket-qua/flags_04.csv`: 2 cờ (`track 5` `size_plausible`, `track 90` `no_support`), đều `checked=yes, correct=yes`.
  - `ket-qua/check_report.md`: tổng hợp bảng đúng/sai `8/8` cờ (`precision = 1/1` hoặc `2/2`), ghi chú `sequence_02` sạch (`0` cờ, 2 lượt kiểm CVAT) và số liệu tách `calib_step` vs `moving_only`.
  - `ket-qua/qc6.csv`: toàn bộ 15 dòng `sequence_01..05 × cam01/cam03/cam05` (`Release` cho `sequence_02` và các cam sạch ở `seq03/04/05`, `Rework` kèm `LBL`/`SNS` và `condition` cụ thể cho từng lỗi đã xác nhận ở cả `seq01..05`).
  - `ket-qua/decision.md`: bảng quyết định theo đơn vị nhỏ nhất (`seq01 cam03` f8–19, `seq01 track 3` f10–19, `seq03 cam05` f0–13, `seq03 track 2` f6–9, `seq03 track 4 & 6` f11–12, `seq04 track 5` f0–19, `seq04 track 90` f4–11, `seq05 cam01` f12–19, `seq05 track 3 & 8` f15–19) kèm con số bằng chứng và điều kiện mở lại.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng nằm ở **đồng bộ thời gian (time-sync)** giữa camera và LiDAR/nhãn 3D, không phải lỗi calibration (vì nếu lệch góc camera thì xe đỗ và xe chạy phải lệch như nhau). Khi lệch thời gian `Δt`, xe đỗ đứng yên nên vẫn khớp, chỉ xe đang chạy đi thêm đoạn `v · Δt` gây lệch 10 px. Mã nguyên nhân: **`SNS`** hoặc **`PRC`**.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: `sequence_05` là tập **hold-out** để kiểm tra khả năng tổng quát hóa của bộ ngưỡng trên dữ liệu chưa từng thấy. Nếu xem kết quả `sequence_05` rồi mới sửa ngưỡng sẽ gây **rò rỉ dữ liệu / quá khớp (data leakage / overfitting)**, làm mất giá trị kiểm định độc lập. Tag `lock-d27` giúp cố định lịch sử Git trước khi chạy hold-out.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời:
     - **Hai nguyên nhân có thể (`LBL`):** (1) **Hoán đổi ID (`ID swap`)** — `track_id` nhảy sang ôm một xe hợp lệ khác cách ~8 m trong `0,1 s`; (2) **Hộp đặt sai vị trí (`bad box`)** — cuboid trượt khỏi thân xe thật sang vị trí trống hoặc sai lệch đột ngột ở frame đó.
     - **Một lượt mở ảnh để phân biệt:** Mở đúng **frame xảy ra bước nhảy vận tốc** của `track_id` đó trên camera nhìn rõ nhất trong CVAT: nếu cuboid mới **ôm khít một chiếc xe thật khác** thì là **ID swap** (như `sequence_03` `track 4 ↔ 6` tại f12), còn nếu **nằm lệch khỏi xe hoặc giữa khoảng trống không có cụm LiDAR** thì là **bad box**.
