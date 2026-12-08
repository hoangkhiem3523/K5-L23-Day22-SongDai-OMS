# Báo cáo cá nhân Day 22 OMS — Nguyễn Đức Anh (2A202603209)

## Phần việc phụ trách

- Vai trò: **Annotator (P3)**.
- Rà soát và chỉnh sửa bộ prelabel nhiễu (`work_noisy.xml`) cho **OMS `d22_wb11.jpg`–`d22_wb20.jpg`** (10 ảnh).
- Thực hiện gán nhãn đối chiếu **Overlap Pose** cho `d22_wb08.jpg` và `d22_wb20.jpg`.

## Đóng góp và kiểm chéo

- Xử lý toàn bộ 3 lỗi schema/layout gốc từ `work_noisy.xml` trước khi bàn giao vào `exports/before/oms.xml`: sửa ghế không hợp lệ `S1` ở `d22_wb11.jpg` (`E_SEAT_LAYOUT`), bổ sung thuộc tính `belt` bị thiếu ở `d22_wb12.jpg` và `d22_wb19.jpg` (`E_SCHEMA`), và loại bỏ box trùng ghế thừa ở `d22_wb14.jpg` (`R_DUP_SEAT`).
- **Ca tiêu biểu đã giải quyết & bài học rút ra:** Đã xử lý lỗi thiếu thuộc tính `belt` và loại trùng ghế trên `d22_wb12`, `d22_wb14`, `d22_wb19` từ prelabel nhiễu. Qua bước kiểm chéo QC với P1 và P2, phát hiện nhầm chiều ghế `S3`/`S5` theo góc nhìn người ngồi thay vì góc nhìn ảnh `zoe_rear_v1`, thiếu cờ `can_review=true` ở `wb17,18,20`, bỏ sót trẻ ở `wb13` và nhầm `age` ở `wb15` — toàn bộ đã được cập nhật vào `exports/after/oms.xml` và ghi nhận đầy đủ trong `qc/review_log.csv`.

## Bằng chứng

- Ảnh liên quan: `d22_wb11.jpg`–`d22_wb20.jpg` (OMS), `d22_wb08.jpg`, `d22_wb20.jpg` (Overlap Pose).
- Tệp liên quan: `exports/before/oms.xml`, `exports/after/oms.xml`, `qc/review_log.csv`, `report/team/group_report.md`.
