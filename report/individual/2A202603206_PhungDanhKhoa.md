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
| Gốc | 18 | 23 | 37 | 46.9 |
| `best_config.json` | 8 | 21 | 36 | 41.4 |

- Tham số đã đổi trong `best_config.json`: `delta_z: 0.0 -> -0.3`, `score_thr: 0.1 -> 0.3`, `thr_car: None -> 0.45` (giữ nguyên `min_points: 0`, `voxel_size: 0.16`, `passes: 4`, `intensity_mode: "clip"`, `ground_mode: "fixed"`). Lưới chính thức trong `d14_2A202603206/sweep.csv` quét 180 cấu hình (`delta_z=-0.3,-0.2,0.0`, `score_thr=0.1,0.2,0.3,0.4,0.5`, `thr_car=none,0.45,0.5,0.55`, `min_points=0,5,10`), bao hàm cả lưới chuẩn 15 cấu hình (tốt nhất riêng lưới chuẩn: `score_thr=0.4, min_points=10 → 44.7`) và cấu hình gốc `(0.0, 0.1, none, 0) → 46.9`.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

```text
s03f12: cấu hình chọn {'delta_z': '-0.3', 'score_thr': '0.3', 'thr_car': '0.45', 'min_points': '0'} → 9.0 (tốt nhất có thể 9.0)
s04f22: cấu hình chọn {'delta_z': '-0.3', 'score_thr': '0.3', 'thr_car': '0.45', 'min_points': '0'} → 21.0 (tốt nhất có thể 21.0)
s05f13: cấu hình chọn {'delta_z': '-0.3', 'score_thr': '0.3', 'thr_car': '0.45', 'min_points': '0'} → 11.4 (tốt nhất có thể 10.6)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình **rất ổn định trên tập A**: cả 3 lượt leave-one-out đều chọn đúng cùng một bộ tham số (`tổng LOO = 41.4`, bằng đúng chi phí trên cả 3 frame), đạt đúng `oracle` trên 2/3 frame (`s03f12 = 9.0`, `s04f22 = 21.0`) và chỉ chênh `0.8` so với `oracle` trên `s05f13` (`11.4` vs `10.6`), đồng thời giảm chi phí trên cả 3 frame so với gốc (`11.5 → 9.0`, `22.0 → 21.0`, `13.4 → 11.4`). Tôi chọn cấu hình này cho tập B vì 3 tham số thay đổi đều có lý do vật lý/dữ liệu rõ ràng (`delta_z=-0.3` căn chiều cao điểm LiDAR VF về gần phân phối KITTI; tách `thr_car=0.45` cao hơn `score_thr=0.3` giúp cắt FP hàng rào nhãn `Car` mà vẫn giữ `Cyclist`/`Pedestrian` điểm tin cậy trung bình), tuy vẫn nhận thức rằng 3 frame là cỡ mẫu nhỏ nên cần kiểm chứng ngoài mẫu trên 12 frame tập B.

## 3. Trước/sau (bước 8)

![so sánh s03f12](../../d14_2A202603206/compare/s03f12.jpg)

![so sánh s05f13](../../d14_2A202603206/compare/s05f13.jpg)

- `scripts/pp_compare.py` báo **giảm 12%** công sửa trên tập A (`46.9 → 41.4`, tức `-5.5` điểm; từng frame: `s03f12: 11.5 → 9.0`, `s04f22: 22.0 → 21.0`, `s05f13: 13.4 → 11.4`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa:
  - **Đúng một phần (về `delta_z`, tách ngưỡng `thr_car`, và `min_points`)**: Đúng như dự đoán, chỉnh độ cao `delta_z=-0.3` kết hợp nâng ngưỡng riêng cho `Car` (`thr_car=0.45`) trong khi giữ `score_thr=0.3` thấp hơn cho `Cyclist`/`Pedestrian` mang lại mức giảm lớn nhất (`46.9 → 41.4`): giảm 10 hộp thừa (`xóa: 18 → 8`, tiết kiệm `3.0` điểm), phục hồi 2 vật thể bị sót (`thêm: 23 → 21`, tiết kiệm `2.0` điểm) và giảm 1 ca sửa (`sửa: 37 → 36`, tiết kiệm `0.5` điểm). Trên ảnh `s03f12.jpg` và `s05f13.jpg` thấy rõ hộp đỏ ở mui xe ego và nhiều hộp đỏ hàng rào/cây bị loại bỏ, trong khi xe van phía sau ở `s03f12` và `Cyclist` bên trái ở `s05f13` chuyển từ xanh dương (sót) sang vàng (khớp). Dự đoán `min_points` ít tác dụng cũng đúng (`min_points = 0, 5, 10` đều cho cùng chi phí `41.4`), và dự đoán rủi ro tăng `score_thr` chung quá cao cũng đúng (ở lưới chuẩn `delta_z=0`, tăng `score_thr` từ `0.4` lên `0.5` làm chi phí tăng ngược `44.7 → 45.2` vì làm rớt thêm 4 hộp thật `+4.0` trong khi chỉ bớt 5–6 FP).
  - **Sai một phần (về `intensity_mode`, `ground_mode=auto`, `size_pad_m` và tỷ trọng tiết kiệm)**:
    1. Trái với dự đoán ở mục 1, thử nghiệm thăm dò cho thấy `intensity_mode=const` làm mất hầu hết dự đoán (`chi phí 82.3`, sót `82/82`), `intensity_mode=log` chỉ cải thiện `s04f22` (`19.0`) nhưng làm tệ hơn trên `s03f12`/`s05f13` (`tổng 47.0`, cao hơn gốc `46.9`), còn `ground_mode=auto` dịch tọa độ `z` **lên** `+0.04…+0.13 m` (vì phân vị 5% mặt đường VF ở `-1.77…-1.86 m` thấp hơn `-1.73 m` của KITTI) khiến chi phí kém hơn (`45.9`), ngược chiều với mức tối ưu `delta_z = -0.3 m`.
    2. Chỉnh `size_pad_m` sang `0.2` làm tăng chi phí (`+1.5` điểm) còn `0.0` không tốt hơn mặc định `0.1`; số hộp cần sửa chỉ giảm 1 hộp (`37 → 36`).
    3. Tôi kỳ vọng giảm `thêm` (FN) sẽ đóng góp chính, nhưng thực tế phần tiết kiệm lớn nhất đến từ **giảm `xóa` (`3.0/5.5` điểm, 55%)**, còn giảm `thêm` chỉ đóng góp `2.0/5.5` điểm (36%).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603206/frames_B.txt --config d14_2A202603206/best_config.json --gt d14_2A202603206/ref_B.json` (`GT = 160`, `dự đoán = 241`, `khớp = 119`):

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 122 | 41 | 89 | 122.1 |

- **Đối chiếu ngoài mẫu với cấu hình gốc trên tập B**: Trên cùng 12 frame `ref_B.json`, cấu hình gốc tạo `370` hộp (`khớp 130`, `xóa 240`, `thêm 30`, `sửa 101` → chi phí `152.5`). Cấu hình `best_config.json` giảm **`30.4` điểm (`-19.9%`)** ngoài mẫu (tốt hơn trên 9/12 frame; tăng nhẹ `+0.2` đến `+0.4` trên `s01f24`, `s01f58`, `s03f00`). Mức giảm chủ yếu nhờ cắt gần một nửa số FP (`xóa: 240 → 122`, tiết kiệm `-35.4` điểm, riêng FP `Car` giảm `150 → 57`) và giảm 12 ca sửa (`-6.0` điểm), tuy có đánh đổi làm tăng 11 hộp bị sót (`thêm: 30 → 41`, `+11.0` điểm).
- **Loại box tốn công sửa nhất ở tập B**:
  - **Xét theo tổng chi phí tuyệt đối**: **`Car`** (`63.6/122.1` điểm, ~52%, trên `113` GT) — chủ yếu từ `77` hộp cần chỉnh kích thước/tâm (`38.5` điểm; trên toàn tập B có tới `75/89` ca sửa do lệch `length > 0.2 m`, `40/89` lệch tâm `> 0.3 m`, `24/89` lệch chiều cao `> 0.2 m`), cộng thêm `57` FP `Car` (`17.1` điểm) và `8` FN (`8.0` điểm).
  - **Xét theo chi phí trên mỗi đối tượng (điểm yếu nặng nhất của model)**:
    - **`Cyclist`** (`21` GT): đứng thứ hai về tổng chi phí (**`32.9` điểm** ≈ `1.57`/GT), vừa bị sót cao (`12/21` FN = `12.0` điểm), vừa sinh **`58` FP** trên hàng rào/cây/trạm BRT/biển báo (`17.4` điểm xóa — nhiều hơn cả FP `Car`) và `7` ca sửa (`3.5` điểm).
    - **`Pedestrian`** (`16` GT): tỷ lệ bỏ sót rất cao (**`13/16` FN = 81%**, tổng `16.6` điểm ≈ `1.04`/GT).
    - **`Bus`** (`5` GT: **`5/5` bị sót = 100% FN**, `5.0` điểm) và **`Truck`** (`5` GT: `3` bị sót + `2` cần đổi lớp/kích thước = `4.0` điểm): do trọng số KITTI không có 2 lớp này nên xe buýt 11–12 m và xe tải thùng gần như luôn bị sót hoặc đoán nhầm thành `Car`.
- **Ghi chú ca ranh giới (GUIDELINE mục 4)**:
  - `UNCERTAIN_CLASS`: `s03f00 #13` & `s03f12 #10` (cùng xe van mui cao trắng không cửa sổ hông → thống nhất gán `Truck`), `s03f00 #2` (van chở hàng Huolala → `Truck`), `s05f13 #16` & `s01f58 #12` (xe van thùng cao Iveco/Transit → `Truck`), `s01f04 #8` & `s02f31 #6` (minivan Wuling/Changan → `Car`), `s04f04 #10` (xe cứu thương thân xe van → `Car`), `s04f33 #9` (xe van chở người có cửa kính hông → `Car`), `s01f24 #22` & `s04f57` (xe ba bánh chở hàng có người lái → `Cyclist`), `s04f22 #37` (người cùng xe đạp ở vạch qua đường 36.6 m → `Cyclist`).
  - `UNCERTAIN_SCOPE` / `LOW_VISIBILITY`: các vật thể bị che khuất `< 15%` thể tích hoặc chỉ có `≤ 5` điểm LiDAR (cụm phía sau Mercedes ở `s03f12`, xe khuất sau `P5` ở `s01f24`, nóc xe sau rào ở `s02f01`, người sau rào vàng ở `s04f57`), xe 2 bánh đỗ không người lái (`s04f22`, `s01f58`) và vật thể có tâm `> 50 m` đều được loại bỏ theo quy tắc.

## 5. Giới hạn

- **Cỡ mẫu tune rất nhỏ (chỉ 3 frame tập A)**: Dù leave-one-out đồng thuận 3/3 và tập B giảm `19.9%` ngoài mẫu, 3 frame vẫn không bao phủ hết đa dạng bối cảnh (ví dụ các cảnh nhiều cây/trạm BRT ở `s01`/`s02` vẫn sinh 58 FP `Cyclist`, đồng thời nâng ngưỡng đã làm tăng số vật bị sót trên tập B từ `30` lên `41`).
- **Lệch miền dữ liệu KITTI → VF không thể xử lý triệt để bằng tinh chỉnh hậu xử lý**: Mô hình được huấn luyện trên KITTI (LiDAR 64 tia hướng trước, chỉ 3 lớp `Car`/`Cyclist`/`Pedestrian`), nên hoàn toàn không có lớp `Truck`/`Bus` (bỏ sót 5/5 `Bus` và 3/5 `Truck` trên tập B), bỏ sót cao với `Pedestrian` (81%) và `Cyclist` (57%), và dễ sinh hộp giả trên hàng rào, bụi cây, trạm chờ và mui xe ego.
- **Công thức chi phí `0.3·xóa + 1.0·thêm + 0.5·sửa` chỉ là thước đo quy ước, chưa phải thời gian sửa thật**: Trọng số được chọn sẵn chứ chưa đo bằng log thao tác thực tế của người gán nhãn, nên không thể diễn giải mức giảm `12%` (tập A) hay `19.9%` (tập B) là "tiết kiệm X% giờ công". Hơn nữa, `needs_edit` so góc `yaw` theo chu kỳ `π` (không phạt hộp ngược đầu đúng 180° — lỗi xảy ra nhiều lần khi kiểm trực quan) và không kiểm sai số độ cao `z` (hộp nổi/chìm so với mặt đường).
- **Tính chủ quan của nhãn tham chiếu và minh bạch công cụ hỗ trợ (theo `RULES.md`)**: `ref_A.json` và `ref_B.json` do học viên tự rà soát đa góc nhìn (không phải nhãn chuẩn của giảng viên), nên các ca ranh giới ở mục 4 vẫn mang độ bất định nhất định. Bên cạnh pre-label PointPillars của bài lab, quá trình kiểm tra và hoàn thiện cuboid có dùng script hỗ trợ chiếu 3D lên 7 camera, cắt lát điểm LiDAR (Top/Side/Front) để căn khít hình hộp và chạy tự kiểm `vf_qa` (mật độ điểm, khoảng hở mặt đường, bảng kích thước 4.3, chồng lấp); toàn bộ 15 frame (82 hộp tập A và 160 hộp tập B) đều được rà soát trực quan theo `docs/GUIDELINE.md`.
