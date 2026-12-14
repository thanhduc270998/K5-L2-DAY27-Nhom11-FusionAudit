# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): Nhom11
- Lớp / Level: L2
- Nhánh thực hiện: A
- Repo nhóm: `https://github.com/thanhduc270998/K5-L2-DAY27-Nhom11-FusionAudit.git`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên              | MSSV        | Email                      | Bí danh | Vai trò chính                                                                                            |
| --: | ------------------- | ----------- | -------------------------- | ------- | -------------------------------------------------------------------------------------------------------- |
|   1 | Nguyễn Thái Đức     | 2A202603293 | 26ai.ducnt7@vinuni.edu.vn  | P1      | Trưởng phân tích: đọc phân bố track, đề xuất ngưỡng và ghi lý do; cùng nhóm chốt `thresholds.yaml`       |
|   2 | Nguyễn Phương Nga   | 2A202603335 | 26ai.nganp@vinuni.edu.vn   | P2      | Trưởng công cụ: chạy `labkit` và `fusion_checks_l2.py`, quản lý đầu ra health/flags, kiểm tên và cột tệp |
|   3 | Trương Thành Đức    | 2A202603034 | 26ai.ductt2@vinuni.edu.vn  | P3      | Trưởng xác nhận: điều phối lượt CVAT, ghi `audit_log.csv`, theo dõi ngân sách mở ảnh                     |
|   4 | Trần Trọng Hoàng Vũ | 2A202603261 | 26ai.vutth@vinuni.edu.vn   | P4      | Trưởng QC: tổng hợp bằng chứng, điền `qc6.csv` và `decision.md`, kiểm nguyên nhân và điều kiện           |
|   5 | Phạm Đức Việt       | 2A202603265 | 26ai.vietpd@vinuni.edu.vn  | P5      | Điều phối/báo cáo: giữ giờ và mốc khóa, kiểm bàn giao, hoàn thiện báo cáo nhóm và điều phối 5 slide      |

## Phân công theo chặng

| Chặng                            | Người phụ trách                                                          | Người phối hợp                                                                                        | Đầu ra và bàn giao                                                                                           |
| -------------------------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| T1 · Chuẩn bị, ba nhân chứng     | P5 điều phối; P3 ghi nhận quan sát                                       | Cả nhóm                                                                                               | Điền thành viên và quan sát frame 0 vào `TEAM.md`; P5 kiểm checkpoint `team`                                 |
| T2 · Sức khỏe track, chọn ngưỡng | P2 chạy health; P1 phân tích và đề xuất ngưỡng                           | P3, P4 rà các dấu hiệu bất thường                                                                     | `track_health_01..04.csv`, `thresholds.yaml` có lý do; cả nhóm thống nhất trước T3                           |
| T3 · Chạy kiểm tra, xác nhận cờ  | P2 chạy và quản lý flags; P3 chọn lượt, mở CVAT và ghi nhật ký           | P1 rà ngưỡng; P4 ghi số liệu/bằng chứng QC; P5 giữ giờ                                                | `flags_01..04.csv`, `audit_log.csv`, `check_report.md`; P5 kiểm checkpoint và nhắc khóa `lock-d27` ở phút 80 |
| T4 · Hold-out                    | P2 chạy `sequence_05` đúng một lần bằng ngưỡng đã khóa                   | P1 rà việc giữ nguyên ngưỡng; P3 ghi lượt xác nhận nếu có; P5 ghi nhận bàn giao                       | `flags_holdout.csv`; không chỉnh ngưỡng sau khi xem hold-out                                                 |
| T5 · Quyết định, báo cáo         | P4 chủ trì `qc6.csv` và `decision.md`; P5 chủ trì báo cáo nhóm           | P1 đối chiếu ngưỡng/bằng chứng; P2 kiểm tệp; P3 đối chiếu nhật ký; từng người tự viết báo cáo cá nhân | Hồ sơ T5 đầy đủ; P5 kiểm checkpoint `submit`                                                                 |
| T6 · Trình bày                   | P5 điều phối slide và thời gian; mỗi người trình bày phần mình phụ trách | Cả nhóm                                                                                               | 5 slide: ngưỡng, cờ đúng/sai, calib-vs-sync, hold-out, quyết định/điều kiện                                  |

### Quy tắc phối hợp

- P3 là người duy nhất cập nhật `audit_log.csv`; trước mỗi lượt mở ảnh, thống nhất `seq/frame/track/cam` để không vượt 3 lượt/track, 10 lượt/sequence và 30 lượt toàn nhóm.
- P2 chỉ chạy hold-out sau khi P5 xác nhận tag `lock-d27` đã được tạo; không dùng kết quả sequence 05 để chỉnh ngưỡng.
- Người đưa ra kết luận phải chỉ được số liệu và dòng bằng chứng tương ứng. P4 ghi `Hold`/`chua_kiem` khi chưa đủ bằng chứng, kèm điều kiện kiểm tiếp.
- Cả 5 thành viên đều tạo `report/team/<MSSV>_<HoTen>.md` và trả lời đủ Exit ticket; phân công vai trò không thay thế báo cáo cá nhân.

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: `track 4` (tốc độ trung vị 0,36 m/s; độ lệch hình chiếu frame 0: cam01 = 1,6 px, cam03 = 1,3 px, cam05 = 2,9 px — điểm LiDAR, cuboid 3D và ảnh khớp nhau).
- Xe chạy track: `track 8` (tốc độ trung vị 10,74 m/s; độ lệch hình chiếu frame 0: cam01 = 0,3 px, cam03 = 1,2 px, cam05 = 0,9 px — điểm LiDAR, cuboid 3D và ảnh khớp nhau).
- Nhân chứng đang bất đồng (nếu có): Không phát hiện bất đồng tại frame 0 của `sequence_01`; cả ba nhân chứng (điểm LiDAR, cuboid 3D, ảnh cam01/cam03/cam05) đồng thuận trong khoảng 0,3–3,4 px.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
