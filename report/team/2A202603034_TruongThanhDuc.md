# Báo cáo cá nhân — TruongThanhDuc-2A202603034

## 1. Thông tin thành viên

- Họ tên: Trương Thành Đức
- MSSV: 2A202603034
- Email: thanhduc270998
- Bí danh & vai trò trong nhóm: P3 — Trưởng xác nhận (điều phối lượt mở ảnh CVAT, phụ trách `sequence_03`, ghi `ket-qua/audit_log.csv`, giữ quỹ 30 lượt mở ảnh)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ:
  - Đề xuất giữ `moving_px: 6.0` dựa trên phân bố toàn bộ 4 sequence thực hành: trên 11 camera sạch, hiệu trung vị độ lệch `moving − static` đạt tối đa 4,5 px (bách phân vị 95% là 2,8 px), trong khi `sequence_03 / cam05` ở đoạn `frame 0–9` vọt lên `6,3–13,8 px` (trung vị 9,7 px).
  - Đề xuất giữ `v_max_car_ms: 50` và `yaw_jump_deg: 120`: trong 41 track của 4 sequence, 39/41 track có tốc độ tức thời tối đa ≤ 14,1 m/s (chỉ `track 4` và `track 6` của `sequence_03` nhảy vọt lên 84,5 và 84,4 m/s tại `frame 11–12`), và 40/41 track có `max_yaw_jump_deg = 0,0°` (chỉ `track 2` của `sequence_03` nhảy 180,0° tại `frame 6–9`).
- Một cờ đã xem trên CVAT (`seq / frame / track / camera`, đúng hay sai, vì sao):
  - `sequence_03 / frame 3 / track 10 (đối chiếu xe đỗ track 3) / cam05` (cờ `moving_only`, `frame 0–9`): **cờ đúng**, vì trên cùng ảnh `cam05`, xe đỗ `track 3` khớp sát thân xe (đo 3,3 px; trung vị nhóm xe đỗ cả chuỗi là 2,1 px) trong khi xe đang chạy `track 10` lệch rất mạnh khỏi thân xe (đo 92,3 px; nhóm xe chạy trung vị 9,6 px) — đúng chữ ký lệch đồng bộ thời gian (`SNS`/`PRC`), không phải lệch calibration. *(Cần đối chiếu trực tiếp trên CVAT `D27-N11-seq03` và cập nhật thêm chi tiết nếu khác.)*
- Một lần đổi ý khi thấy số liệu mới:
  - Ban đầu khi đọc `track_health_03.csv` thấy `track 4` (`size_cv = 0,0208`) và `track 6` (`size_cv = 0,0210`) có độ biến thiên kích thước nhỏ, dễ tưởng là nhiễu nhẹ hoặc `size_drift` nhẹ; nhưng khi kiểm tra bước nhảy tốc độ (`84,5 m/s` và `84,4 m/s` đúng tại chuyển tiếp `frame 11→12`) và tọa độ/kích thước hai xe tráo đúng cho nhau (`(23,03; 5,38) ↔ (31,54; 5,33)` và `(4,42; 1,93; 1,46) ↔ (4,48; 1,85; 1,49)`), đã đổi kết luận thành lỗi **tráo ID (`ID swap`, mã `LBL`) từ frame 12–19**. Ngoài ra, trên `cam05` của `sequence_03`, luật `moving_only` chỉ báo `frame 0–9`, nhưng soi số liệu theo từng track cho thấy `track 8` ở `frame 10–15` vẫn lệch `47,9–118,5 px`, chứng tỏ lỗi đồng bộ kéo dài cả chuỗi chứ không dừng ở frame 9.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:
  - So sánh **đồng thời xe đỗ và xe chạy trên cùng một camera và cùng frame**: nếu **cả xe đỗ lẫn xe chạy đều lệch giống nhau** và nhảy bậc từ một frame rồi giữ nguyên thì là lệch **calibration (`SNS`)**; ngược lại nếu **xe đỗ khớp sát** còn **chỉ xe chạy bị lệch dọc theo hướng chuyển động** và lệch mạnh hơn khi xe chạy nhanh hoặc gần camera thì là lệch **đồng bộ thời gian (`SNS`/`PRC`)**.

## 3. Bằng chứng

- Phụ trách đóng gói và đẩy task 3D `D27-N11-seq03` lên CVAT v2.85.0 (`build_cvat_task.py` + `push_cvat_labels.py create`).
- Cập nhật quan sát T1 trong `TEAM.md` (mục `Ghi nhận T1 · Ba nhân chứng`).
- Chạy và nộp bảng sức khỏe `ket-qua/track_health_03.csv`.
- Điều phối và ghi nhật ký xác nhận cờ `ket-qua/audit_log.csv` (tuân thủ quỹ ≤ 30 lượt toàn nhóm, ≤ 10 lượt/sequence, ≤ 3 lượt/track) và đối chiếu kết quả xác nhận `checked`/`correct` trên `ket-qua/flags_03.csv` cùng các tệp cờ của nhóm.
- Ghi chú kiểm chứng công cụ hỗ trợ: chỉ dùng script trên số liệu JSON/PCD để tổng hợp phân bố track và chọn ứng viên frame cần mở; mọi xác nhận hình ảnh thực hiện trực tiếp bằng mắt trên CVAT local.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian (time-sync)** giữa camera và LiDAR/nhãn cuboid, vì xe đỗ có vận tốc ≈ 0 nên độ lệch thời gian Δt không làm dịch chuyển vị trí, trong khi xe đang chạy dịch chuyển một đoạn tỉ lệ với vận tốc v · Δt nên khung chiếu trượt khỏi thân xe trên ảnh. Mã nguyên nhân gốc: **`SNS`** (lệch đồng bộ timestamp cảm biến) hoặc **`PRC`** (lỗi quy trình ghép cặp đồng bộ frame/dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ `sequence_05` đúng vai trò tập kiểm tra độc lập (**hold-out**), đo khách quan khả năng phát hiện lỗi và tỉ lệ cờ sai của bộ ngưỡng đã chọn trên dữ liệu chưa từng thấy. Nếu xem kết quả `sequence_05` rồi mới chỉnh lại ngưỡng thì sẽ gây **rò dữ liệu (data leakage) / khớp quá mức (overfitting)** vào tập kiểm tra, làm kết quả đánh giá không còn đáng tin cậy cho lô dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là: (1) **Tráo/nhầm ID (`ID swap`, mã `LBL`)** — `track_id` nhảy từ xe này sang một chiếc xe thật khác ở cách khoảng 8 m trong 0,1 s; (2) **Box nhảy sai vị trí / nối sai track qua khoảng mất dữ liệu (`LBL` hoặc `PRC`)** — cuboid bị đặt lệch ra khoảng trống hoặc gộp nhầm hai đoạn không cùng một xe. **Một lượt mở ảnh để phân biệt:** mở ảnh camera nhìn rõ track đó tại **frame xảy ra bước nhảy** (kèm đối chiếu vị trí 3D với frame liền trước): nếu cuboid vẫn ôm khít đúng một chiếc xe thật khác có mặt trong ảnh (chỉ đổi ID sang xe kia) thì là **ID swap (`LBL`)**; nếu cuboid rơi vào khoảng trống hoặc không khớp xe thật nào thì là **box lỗi vị trí / nối sai track**.

