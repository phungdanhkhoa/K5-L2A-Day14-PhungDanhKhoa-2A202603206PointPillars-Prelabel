# Báo cáo Day 14 — Phùng Danh Khoa — 2A202603206

- Mã học viên dùng với `--student`: `2A202603206`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất:
  - Ở nhóm đầu vào (Group A): `intensity_mode` (`log` hoặc `const` thay cho `clip`) kết hợp `ground_mode=auto` (hoặc chỉnh `delta_z`), vì đây là các tham số duy nhất có khả năng cải thiện trực tiếp lỗi bỏ sót vật thể (`add`) và giảm FP hàng rào/lệch độ cao mặt đường do lệch miền dữ liệu KITTI → VF.
  - Ở nhóm ngưỡng tin cậy & hậu xử lý (Group B/C): ngưỡng theo lớp `thr_car` (khoảng `0.50–0.55`, giữ `thr_cyc`/`thr_ped` thấp hơn ở mức `0.30–0.40`), hoặc `score_thr` mức vừa (`0.40–0.50`) trong lưới chuẩn, cùng với điều chỉnh `size_pad_m` (`0.0` hoặc `0.2`) để giảm số hộp phải sửa chiều dài. Ngược lại, tôi dự đoán `min_points` cao (`≥ 10`) và thu hẹp `range_m < 50` sẽ ít tác dụng hoặc làm tăng chi phí.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?):
  - Kết quả đo cấu hình gốc trên 3 frame tập A (`s03f12`, `s04f22`, `s05f13`) là `GT = 82`, `pred = 77`, `match = 59`, `xóa = 18`, `thêm = 23`, `sửa = 37` → tổng chi phí **`46.9`**. Trong đó, **box sót** chiếm tỷ trọng chi phí lớn nhất (`23 × 1.0 = 23.0`, ~49%), tiếp theo là **box cần sửa** (`37 × 0.5 = 18.5`, ~39%), còn **box thừa** chỉ chiếm `18 × 0.3 = 5.4` (~12%).
  - Quan sát 7 camera và ảnh BEV `png_A/` cho thấy:
    1. **Sót nhiều ở `Cyclist`/`Pedestrian`, xe bị che khuất và `Truck` cỡ lớn** (ví dụ xe tải lớn sau xe ở `s05f13`, xe tải trắng ở `s03f12`, nhiều `Cyclist`/`Pedestrian` ở làn xe đạp và vạch qua đường của `s04f22`). Cường độ phản xạ LiDAR VF nằm trong khoảng `0–200` nên mặc định `intensity_mode=clip` làm bão hòa hầu hết điểm về `1.0` (khác phân phối `[0, 1]` của KITTI), còn `ground_mode=fixed` (`delta_z=0`) khiến một số hộp bị nổi `+0.36–0.52 m` so với mặt đường.
    2. **Box thừa tập trung mạnh ở hàng rào cây/tường lề đường và mui xe ego** (`s03f12` có 10 FP, `s05f13` có 8 FP, trong khi `s04f22` có 0 FP). Phần lớn (15/18 FP) là nhãn `Car` có `score ≤ 0.51` (`0.26–0.51`), nhưng lại chứa rất nhiều điểm LiDAR (`215–1479` điểm trên hàng rào/ego) trong khi nhiều xe/người thật ở xa chỉ có `13–35` điểm — do đó lọc bằng `min_points` sẽ không loại được FP hàng rào mà còn có nguy cơ xóa nhầm vật thể thật ở xa.
    3. Do chi phí `thêm = 1.0` gấp hơn 3 lần `xóa = 0.3`, nếu tăng `score_thr` chung quá cao làm rớt các `Cyclist`/`Pedestrian` thật (thường có `score 0.35–0.58`), mỗi 1 hộp thật bị mất sẽ xóa sạch lợi ích của 3 hộp thừa lọc được. Vì vậy, tách ngưỡng `thr_car` cao hơn (`0.50–0.55`) trong khi giữ ngưỡng cho `Cyclist`/`Pedestrian` thấp hơn (hoặc dùng `score_thr` mức vừa) và thử `intensity_mode`/`ground_mode`/`size_pad_m` được kỳ vọng giảm công sửa hiệu quả nhất.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603206/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603206/frames_B.txt --config d14_2A202603206/best_config.json --gt d14_2A202603206/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
