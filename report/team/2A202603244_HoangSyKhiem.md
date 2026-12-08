# Báo cáo cá nhân Day 22 OMS — Hoàng Sỹ Khiêm (2A202603244)

## Phần việc phụ trách

- Vai trò: **Trưởng nhóm / Host CVAT & QC Lead**.
- Thiết lập fork public, cài đặt gói `class-b-student` (`qc/pack_manifest.jsonl`), biên soạn tài liệu thống nhất Calibration v1 (`docs/CALIBRATION_V1.md`) và khởi tạo các task CVAT cho nhóm.
- Gán nhãn trực tiếp:
  - **OMS:** `d22_wb01.jpg`–`d22_wb05.jpg` (5 ảnh).
  - **Pose 17 điểm:** `d22_wb01.jpg`, `d22_wb03.jpg`, `d22_wb04.jpg`, `d22_wb05.jpg` (4 ảnh).
  - **Overlap độc lập:** OMS `d22_wb11.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg` và Pose `d22_wb08.jpg`.
- Hợp nhất `exports/before/{oms,pose}.xml`, chủ trì QC và xuất bản `exports/after/{oms,pose}.xml`, hoàn thiện `qc/qc_form.csv`, `qc/review_log.csv` và `report/team/group_report.md`.

## Đóng góp và kiểm chéo

- Kiểm chéo phần OMS `d22_wb11`–`d22_wb20` của Nguyễn Đức Anh và phần Pose `d22_wb08,09,13,20` của Hoàng Thuận Thiên.
- **Ca tiêu biểu đã giải quyết:** Tại `d22_wb15.jpg`, lượt gán `before` gắn nhầm bé ngồi trong ghế trẻ em bên phải là `age=adult`, `belt=unknown`, `can_review=false` và `child_seat` bị gán nhầm `S3`. Nhờ lượt overlap độc lập OMS `wb15`, mình phát hiện và sửa chuẩn theo `zoe_rear_v1` thành `seat=S5`, `age=child`, `belt=not_fastened`, `can_review=true` (tránh lỗi Auto-Rework). Đồng thời sửa toàn bộ 18 lỗi đảo ghế `S3`/`S5` trên `wb11`–`wb20` và lỗi `E_POSE_GEOM` điểm 16 ngoài khung ảnh trên `d22_wb08.jpg`.

## Bằng chứng

- Ảnh/mã annotation liên quan: `d22_wb15.jpg` (`dea352008ba9a201-b3`), `d22_wb08.jpg` (`af5784b5e7cc4f1c-p1`), `d22_wb04.jpg`, `d22_wb05.jpg`, `d22_wb11.jpg`–`d22_wb20.jpg`.
- Tệp liên quan: `exports/before/{oms,pose}.xml`, `exports/after/{oms,pose}.xml`, `qc/qc_form.csv`, `qc/review_log.csv`, `report/team/group_report.md`.
