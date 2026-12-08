# Báo cáo nhóm Day 22 OMS — Nhóm SongDai

## Seat map và bộ dữ liệu

- **Ca học / Gói đề:** Ca chiều (`class-b`), gói `class-b-student` (20 ảnh work `d22_wb01.jpg`–`d22_wb20.jpg`, trong đó 8 ảnh yêu cầu Pose: `d22_wb01`, `d22_wb03`, `d22_wb04`, `d22_wb05`, `d22_wb08`, `d22_wb09`, `d22_wb13`, `d22_wb20`; manifest tại [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl)).
- **Seat map áp dụng:** `zoe_rear_v1` (hàng ghế sau xe Renault Zoe, nhìn từ camera trước ra sau: **trái ảnh = `S3`**, **giữa = `S4`**, **phải ảnh = `S5`**).
- **Giấy phép dữ liệu:** Bộ ảnh trích từ **SVIRO** (Synthetic Vehicle Interior Rear Seat Occupancy, DFKI) — phát hành theo giấy phép **CC BY-NC-SA 4.0** (chỉ dùng cho mục đích học tập/nghiên cứu phi thương mại; toàn bộ ảnh JPEG gốc và gói ZIP được giữ cục bộ, không commit lên fork công khai).

## Before/after và ca khó

### Tổng hợp kết quả `oms_lab compare` (Before vs After)

| Phiên bản | Ảnh OMS | Tổng box | Ảnh Pose | Tổng skeleton | `ERROR` | `REVIEW` |
|---|---:|---:|---:|---:|---:|---:|
| `exports/before` | 20 | 39 | 8 | 10 | 1 | 6 |
| `exports/after` | 20 | 40 | 8 | 10 | **0** | **8** |

- Khi đối chiếu `before` với `after` bằng `oms_lab metrics`, QC đã phát hiện và sửa **20/40 lỗi ở mức box** (18 lỗi `seat`, 1 lỗi `missed` trẻ em, 1 lỗi `age`), cùng **3 cảnh báo `R_CHILD_REVIEW_FLAG`** và **1 lỗi hình học Pose `E_POSE_GEOM`**.
- **8 mục `REVIEW` còn lại ở `exports/after`** toàn bộ là `R_PENDING` (`can_review=true`) trên 8 box `age=child` (`d22_wb04`, `d22_wb05`, `d22_wb08`, `d22_wb13`, `d22_wb15`, `d22_wb17`, `d22_wb18`, `d22_wb20`), đã được reviewer xác nhận giữ cờ theo đúng guideline Day 22.

### Các bất đồng từ kiểm chéo (Overlap) và ca khó đã xử lý

1. **`d22_wb13.jpg` (Ca khó — Bỏ sót trẻ sơ sinh & đảo ghế):** Lượt gán ban đầu (`P3`) chỉ gắn `child_seat` (`S5`) và `item` (`S3`), bỏ sót bé sơ sinh nằm trong ghế ngược chiều. Lượt overlap độc lập (`P2`) đã phát hiện bé (`person`, `age=child`, `seat=S3`, `can_review=true`) và khớp với skeleton Pose trên cùng ảnh. Reviewer đã bổ sung box `person` (`23f8248a5daf3285-b3`) và chuẩn hóa lại ghế `child_seat=S3`, `item=S5`.
2. **`d22_wb15.jpg` (Ca khó — Gán nhầm trẻ em thành `adult` & đảo ghế):** Lượt gán ban đầu (`P3`) gán bé trong ghế bên phải là `age=adult`, `belt=unknown`, `can_review=false` và `child_seat=S3`. Đối chiếu overlap độc lập (`P1`) xác nhận đây là trẻ nhỏ ngồi trong `child_seat` ở ghế `S5` không thắt dây. Reviewer sửa thành `seat=S5`, `age=child`, `belt=not_fastened`, `can_review=true` (`dea352008ba9a201-b3`).
3. **`d22_wb11.jpg`–`d22_wb20.jpg` (Lỗi hệ thống đảo ngược `S3` ↔ `S5`):** Lượt gán `P3` hiểu ngược chiều nhìn `zoe_rear_v1` (nhầm trái/phải theo góc nhìn người ngồi thay vì góc nhìn ảnh) và thiếu `can_review=true` trên `d22_wb17`, `d22_wb18`, `d22_wb20`. Đối chiếu qua overlap (`wb11`, `wb13`, `wb15`, `wb17`) và kiểm mắt toàn bộ 10 ảnh đã sửa dứt điểm 18 box sai ghế và 3 lỗi `R_CHILD_REVIEW_FLAG`.
4. **`d22_wb08.jpg` (Lỗi Pose `E_POSE_GEOM`):** Trên skeleton `S5` (`af5784b5e7cc4f1c-p1`), khớp số `16` (mắt cá phải ảnh) có tọa độ `y=640.1` vượt biên dưới ảnh (`height=640`) nhưng vẫn để `outside=0`. Reviewer đối chiếu với bản overlap Pose `P1` và sửa thành `outside=1` tại `(756.81, 639.00)`.
5. **Phạm vi Pose & Overlap chưa hoàn thiện ở lượt P3:** Cả 8/8 ảnh yêu cầu Pose trong `exports/after/pose.xml` đều đủ 10/10 skeleton khớp `seat` với `person` box (không thiếu scope bàn giao). Riêng phần overlap phụ của P3 (`wb08` gán nhầm sang Pose thay vì OMS; `wb13` Pose chưa điền) đã được bù bằng kiểm chéo trực tiếp giữa P1 và P2 cùng rà soát toàn bộ 20 ảnh của Host/QC Lead.

## QC và quyết định bàn giao

- **Tệp QC:** [qc/qc_form.csv](../../qc/qc_form.csv) (8/8 mục đạt `yes`) và [qc/review_log.csv](../../qc/review_log.csv) (ghi nhận chi tiết 14 dòng xử lý lỗi/xác nhận).
- **Quyết định bàn giao:** **Release** (sau khi hoàn tất Rework từ bản `before` sang bản `after`).
- **Căn cứ:**
  - Bản `exports/after` đạt **0 `ERROR`** trên `oms_lab check`, đủ 20 ảnh OMS (40 box) và 8 ảnh Pose (10 skeleton), 100% khớp manifest và không còn `<meta>`.
  - Toàn bộ lỗi nghiêm trọng có nguy cơ Auto-Rework (bỏ sót trẻ ở `d22_wb13`, gán nhầm `child` thành `adult` ở `d22_wb15`, đảo ghế `S3/S5` trên `wb11`–`wb20`, và `E_POSE_GEOM` ở `d22_wb08`) đã được sửa triệt để và xác minh bằng mắt.

## Phân công và lệnh chạy lại

- Xem chi tiết phân công thành viên tại [TEAM.md](../../TEAM.md).
- Các lệnh chạy lại quy trình chuẩn hóa, kiểm tra và xác minh bài nộp (từ thư mục gốc fork với `.venv` đã kích hoạt):

```bash
python -m oms_lab strip-metadata
python -m oms_lab normalize --input exports/before --out work/before
python -m oms_lab normalize --input exports/after --out work/after
python -m oms_lab check --in work/before --out reports/before --config config/lab.yaml
python -m oms_lab check --in work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab verify-submission
```
