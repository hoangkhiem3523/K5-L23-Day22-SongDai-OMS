# Báo cáo cá nhân Day 22 OMS — Hoàng Thuận Thiên (2A202603270)

## Phần việc phụ trách

- Vai trò: **Annotator & Reviewer (P2)**.
- Gán nhãn trực tiếp:
  - **OMS:** `d22_wb06.jpg`–`d22_wb10.jpg` (5 ảnh, bao gồm các ca `child_seat` trống ở `wb06`, `wb07`, `wb09`, ca trẻ em trong `child_seat` ở `wb08` và ca `item` tối màu ở `wb10`).
  - **Pose 17 điểm:** `d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg` (4 ảnh, 5 skeleton).
  - **Overlap độc lập:** OMS `d22_wb13.jpg`.

## Đóng góp và kiểm chéo

- Hoàn thành toàn bộ phần OMS `wb06`–`wb10` đúng `seat_map` `zoe_rear_v1` (0 lỗi ghế) và 4 ảnh Pose trên nhánh `Tiny`.
- **Ca tiêu biểu đã giải quyết:** Trong lượt kiểm chéo độc lập **Overlap OMS `d22_wb13.jpg`**, mình phát hiện em bé sơ sinh nằm trong `child_seat` ngược chiều ở ghế trái (`S3`) bị bỏ sót ở lượt gán `before` (P3), đồng thời gán đúng ghế `child_seat=S3`, `person=S3` (`age=child`, `can_review=true`), `item=S5` và khớp với skeleton Pose trên `d22_wb13.jpg`. Phát hiện này giúp nhóm tránh lỗi nghiêm trọng Auto-Rework (bỏ sót trẻ em).

## Bằng chứng

- Ảnh/mã annotation liên quan: `d22_wb13.jpg` (`23f8248a5daf3285-b3`), `d22_wb06.jpg`–`d22_wb10.jpg`, `d22_wb20.jpg`.
- Tệp liên quan: `exports/before/{oms,pose}.xml`, `exports/after/{oms,pose}.xml`, `qc/review_log.csv`, `report/team/group_report.md`.
