# Báo cáo Day 14 — Trần Hữu Thủy — 2A202604042

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202604042`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tăng `score_thr` để lọc bớt các box có điểm tin cậy thấp.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Nhìn ảnh BEV tập A, tôi thấy có vẻ box thừa nhiều hơn box sót, nên tăng `score_thr` có thể giảm số box phải xóa.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`, theo sweep) | 92 | 5 | 3 | 34.1 |
| `best_config.json` | 17 | 8 | 3 | 14.6 |

Tôi tăng `score_thr` từ `0.1` lên `0.5` và giữ `min_points=0`. Trong Top 10, ba cấu hình đứng đầu đều dùng `score_thr=0.5` và có cùng chi phí `14.6` với `min_points` lần lượt là `0`, `5` và `10`. Chi phí của cấu hình hạng tư là `19.7`. Tôi giữ `min_points=0` vì hai giá trị còn lại cho cùng kết quả trên cả ba frame.

Kết quả leave-one-out được tính lại từ chi phí từng frame trong `sweep.csv` theo cách chọn của `scripts/pp_sweep.py`.

| Frame giữ lại để chấm | Cấu hình chọn trên hai frame còn lại | Chi phí trên frame giữ lại | Chi phí thấp nhất trong grid |
|---|---|---:|---:|
| `s01f34` | `score_thr=0.5`, `min_points=0` | 5.4 | 5.4 |
| `s02f25` | `score_thr=0.5`, `min_points=0` | 4.9 | 4.9 |
| `s05f48` | `score_thr=0.5`, `min_points=0` | 4.3 | 4.3 |

Tôi chọn cấu hình này vì cả ba lượt đều chọn cùng một cấu hình và đạt chi phí thấp nhất trong grid trên frame giữ lại. So với cấu hình gốc trong sweep, số box cần xóa giảm từ 92 xuống 17, số box cần thêm tăng từ 5 lên 8 và số box cần sửa vẫn là 3. Tổng chi phí giảm khoảng 57.2%. Kết quả cho thấy cấu hình ổn định trên ba frame tập A.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604042/compare/s01f34.jpg)

- `scripts/pp_compare.py` báo giảm 57% công sửa trên tập A (chi phí từ 34.1 xuống 14.6).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng. Trên tập A, số box cần xóa giảm từ 92 xuống 17, số box cần thêm tăng từ 5 lên 8 và số box cần sửa vẫn là 3. Trong ảnh `s01f34`, số box cần xóa giảm từ 33 xuống 3.

## 4. Tập B

Số đo trên 12 frame tập B, tính lại từ `pred_B.json` và `ref_B.json` theo công thức của `scripts/pp_prelabel.py`.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 64 | 7 | 10 | 31.2 |

- Loại box tốn công sửa nhất ở tập B: `Car`, với 37 box cần xóa, 1 box cần thêm và 8 box cần sửa, tương ứng chi phí 16.1.

## 5. Giới hạn

- Cấu hình được tinh chỉnh trên 3 frame tập A nên kết quả có thể thay đổi ở những cảnh khác.
- Chi phí sửa dùng trọng số cố định cho thao tác xóa, thêm và sửa box. Thời gian thao tác thực tế trên CVAT chưa được đo.
