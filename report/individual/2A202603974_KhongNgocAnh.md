# Báo cáo Day 22 · Nhánh Robot · Nhận thức 3D

Họ tên: Khổng Ngọc Anh  ·  MSSV: 2A202603974  ·  Ngày: 08/12/2026

## 1. Depth và median scaling

| predictor `noisy` | AbsRel | RMSE (m) | δ1 | scale |
|---|---|---|---|---|
| none | 0.2000 | 1.1610 | 0.4993 | 1.0000 |
| median | 0.0419 | 0.2994 | 1.0000 | 1.2671 |

Sai số 3D sau căn chỉnh: `xyz_median_m` = 0.1503, `xyz_p95_m` = 0.6909 (predictor `noisy`). Robot sai tối đa bao nhiêu mét với 95 % điểm? Vì sao phải nhân median khi chấm, và vì sao số sau median scaling không phải là độ chính xác khi chạy thật?

Với 95 % điểm, sai số 3D tối đa của robot là **0.6909 m** (~69.1 cm), lớn hơn gấp 4.6 lần sai số trung vị (`0.1503 m`) do các điểm ở xa và ở rìa ảnh (tia chiếu dài hơn) phóng đại sai số theo khoảng cách. Phải nhân median khi chấm (`scale = 1.2671`, gần bằng `1 / 0.8`) vì bài toán ước lượng depth từ một ảnh đơn vốn bất định về thang đo tuyệt đối; việc chuẩn hóa tỉ lệ toàn cục giúp tách riêng chất lượng hình học tương đối khỏi độ lệch tỉ lệ cố định của dự đoán. Tuy nhiên, số đo sau median scaling không phản ánh độ chính xác khi chạy thật vì phép tính `median(gt) / median(pred)` dùng toàn bộ ground truth của khung hình; khi vận hành thực tế không có GT dày để hiệu chỉnh, nên nếu không có cảm biến phụ trợ đo tỉ lệ (như LiDAR thưa hoặc stereo), sai số thực tế vẫn tương ứng hàng `none` (`AbsRel = 0.2000`, `RMSE = 1.1610 m`).

## 2. Mô hình tương đối và điểm thưa

| predictor `relative` | AbsRel | δ1 |
|---|---|---|
| none | 0.7454 | 0.0000 |
| median | 0.1222 | 0.9434 |
| lsq_depth | 0.0786 | 0.9241 |
| lsq_disparity | 0.0397 | 1.0000 |

Vì sao `lsq_disparity` tốt hơn? Mô hình metric cần căn chỉnh thế nào?

`lsq_disparity` tốt hơn hẳn vì mô hình tương đối (như `relative`, Depth Anything V2 relative, MiDaS) được huấn luyện với loss bất biến theo tỉ lệ và độ dời trên **inverse depth** (disparity `d = a / depth + b`), nên đầu ra của nó chỉ đúng tới một phép biến đổi affine `s · d + t ≈ 1 / gt` trong không gian disparity. Vì `depth = 1 / (s · d + t)` không phải hàm tuyến tính của `d` và không thể rút gọn thành phép nhân tỉ lệ đơn thuần hay phép affine trên depth (`α · d + β`), cả `median` (`AbsRel 0.1222`) lẫn `lsq_depth` (`AbsRel 0.0786`) đều giữ lại sai số hệ thống phi tuyến theo khoảng cách. Khớp bình phương tối thiểu trong không gian disparity khôi phục đúng `s = 0.3297` và `t = -0.0635`, đưa `AbsRel` về `0.0397` và `δ1 = 1.0000`. Ngược lại, mô hình metric đã dự đoán trực tiếp depth theo mét: khi chạy thật không có GT thì dùng trực tiếp đầu ra gốc (`none`), còn khi đánh giá nếu chỉ lệch hệ số tỉ lệ toàn cục thì `median scaling` (một tham số tỉ lệ trên depth) là đủ, không cần khớp affine trên disparity.

**2b.** Căn chỉnh chỉ bằng điểm LiDAR thưa (`sparse_align`, predictor `relative`):

| căn bằng | % pixel | AbsRel | xyz_p95 (m) |
|---|---|---|---|
| gt_dense | 90.98 | 0.0397 | 0.6929 |
| sparse, mỗi 6 hàng | 7.54 | 0.0397 | 0.6933 |
| sparse, mỗi 12 hàng | 3.76 | 0.0398 | 0.6946 |
| sparse, mỗi 24 hàng | 1.88 | 0.0399 | 0.6944 |

Mật độ thấp nhất chấp nhận được? Vì sao kết luận có thể không giữ trên dữ liệu thật?

Trên thí nghiệm giả lập, mật độ thấp nhất tested là **1.88 %** (mỗi 24 hàng, mỗi 2 cột) vẫn chấp nhận được vì `AbsRel` (`0.0399`) và `xyz_p95` (`0.6944 m`) gần như trùng khít với `gt_dense` (`0.0397`, `0.6929 m`), do phép khớp chỉ ước lượng 2 ẩn số `(s, t)` từ hơn nghìn điểm neo phân bố đều. Tuy nhiên, kết luận này có thể không giữ trên dữ liệu thật vì: (1) ở đây nhiễu pixel là độc lập (i.i.d.) và mẫu thưa phủ đều toàn khung hình từ gần đến xa, trong khi tia LiDAR thật tập trung vào vài vòng quét (scanlines) ở dải góc hẹp (dễ dồn vào mặt đường gần); (2) dữ liệu thật có sai số đồng bộ thời gian, lệch hiệu chuẩn ngoại tham số camera–LiDAR, mất phản xạ trên bề mặt tối/kính và lệch chiếu tại mép vật (occlusion), dễ làm sai lệch hồi quy `(s, t)` nếu mật độ quá thưa (nên giữ an toàn từ ~3.76–7.54 % trở lên kèm lọc ngoại lai).

## 3. Ngưỡng mặt đường

| threshold | ground_recall | object_points_lost | low_obstacle_points_lost |
|---|---|---|---|
| 0.1 | 0.9665 | 0.0270 | 0.2286 |
| 0.15 | 0.9883 | 0.0505 | 0.4390 |
| 0.2 | 0.9957 | 0.0759 | 0.5866 |
| 0.3 | 0.9999 | 0.1291 | 0.9798 |

Nhận xét đánh đổi. Ngưỡng nào chấp nhận được cho robot phải tránh vật thấp?

Tăng `threshold` giúp RANSAC gom sạch mặt đường hơi dốc/cong (`ground_recall` tăng từ `0.9665` lên `0.9999`), giảm các mảnh mặt đường sót gây box giả. Tuy nhiên, đánh đổi trực tiếp là mất điểm phần chân vật thể (`object_points_lost` tăng từ `0.0270` lên `0.1291`) và đặc biệt nghiêm trọng ở các chướng ngại vật thấp (cao `0.2–0.35 m`): `low_obstacle_points_lost` tăng vọt từ `0.2286` (ở `0.1`) lên `0.4390` (`0.15`), `0.5866` (`0.2`), và tới **`0.9798`** ở `0.3` (gần như xóa hoàn toàn vật cản thấp). Với robot phải né vật thấp, ngưỡng `0.3 m` là không chấp nhận được; mức chấp nhận được nằm trong khoảng **`0.15–0.20 m`** (trong đó `0.15 m` bảo toàn hơn nửa số điểm vật thấp với `ground_recall` đã đạt `0.9883`, còn `0.20 m` là giới hạn trên để giữ lại ~41 % điểm vật thấp thay vì mất 98 %).

## 4. DBSCAN và box

Số box mỗi khung so với số box nhãn. Khi nào DBSCAN gộp hoặc tách vật? `eps` nên đổi theo khoảng cách thế nào?

Trên tập held-out (seed 5–9), trung bình chỉ có **9.2 box nhãn/khung** (ô tô và người đi bộ), nhưng pipeline sinh ra **38.2 box/khung** ở cấu hình mặc định (`0.15, 0.6`), **20.8 box/khung** ở cấu hình chọn (`0.2, 0.8`), và **15.0 box/khung** ở (`0.3, 0.8`). Số box dự đoán lớn hơn nhiều vì cột, tường và chướng ngại thấp cũng được gom cụm thành box nhưng không có nhãn trong tập truth (bị tính là false positive), đồng thời các mảnh mặt đường sót hoặc vật thể bị đứt đoạn (như tường dài) bị tách thành nhiều cụm nhỏ khi `eps` hoặc `threshold` nhỏ.

- **DBSCAN gộp hai vật** khi khoảng cách bề mặt giữa hai vật cạnh nhau (như hai người đứng sát, xe gần cột/tường) nhỏ hơn `eps` và tạo thành cầu nối đủ `min_points`.
- **DBSCAN tách một vật** khi khoảng trống giữa các điểm trên cùng một vật lớn hơn `eps` — thường xảy ra ở xa cảm biến do mật độ tia thưa, tại vùng bị che khuất một phần, hoặc khi phần thân dưới bị bộ lọc mặt đường cắt mất.
- **Điều chỉnh `eps` theo khoảng cách:** Do khoảng cách giữa các tia LiDAR tỉ lệ thuận với cự ly `r` ($\Delta s \propto r$), `eps` nên **tăng dần theo khoảng cách `r`** (ví dụ theo hàm tuyến tính `eps(r) = eps_0 + k · r` hoặc chia theo các vành khoảng cách) để tránh tách vỡ vật ở xa mà vẫn không gộp các vật đứng gần nhau ở cự ly gần.

## 5. Stereo và ảnh thật

| SGBM (chọn trên seed 0–4) | numDisparities | blockSize | độ phủ | AbsRel | xyz_p95 (m) |
|---|---|---|---|---|---|
| seed 5–9, có kết cấu | 32 | 7 | 0.8935 | 0.0428 | 0.6708 |
| seed 5–9, không kết cấu | 32 | 7 | 0.7721 | 0.2884 | 4.7306 |

| TUM | 1 % | 5 % | 10 % |
|---|---|---|---|
| nearest: RMSE / xyz_p95 | 0.1455 / 0.1416 | 0.0917 / 0.0537 | 0.0718 / 0.0329 |
| linear: RMSE / xyz_p95 | 0.1268 / 0.2621 | 0.0811 / 0.1179 | 0.0639 / 0.0718 |

Vì sao ảnh không kết cấu hỏng? Vì sao RMSE và p95 xếp hạng `nearest`/`linear` ngược nhau, và robot nên tin chỉ số nào?

Ảnh không kết cấu làm SGBM hỏng vì thuật toán so khớp khối (block matching) dọc theo hàng epipolar dựa vào biến thiên cường độ sáng cục bộ để tìm cực tiểu chi phí duy nhất. Trên mặt phẳng đồng màu, mọi cửa sổ pixel đều giống nhau khiến hàm chi phí bị phẳng: nhiều pixel bị loại bởi kiểm tra `uniquenessRatio` (`độ phủ` giảm từ `0.8935` xuống `0.7721`) và các điểm khớp sai tạo disparity lệch lớn (`AbsRel` tăng từ `0.0428` lên `0.2884`, `xyz_p95` vọt lên `4.7306 m`).

Trên tập TUM, `linear` có `RMSE` nhỏ hơn `nearest` ở cả 3 mức mật độ (`0.0639` vs `0.0718` ở 10 %) vì nội suy tuyến tính làm trơn bề mặt phẳng (tường, bàn). Tuy nhiên tại các **mép nhảy độ sâu**, `linear` nối trung gian giữa tiền cảnh và hậu cảnh, sinh ra các "điểm bay" ở khoảng không trung gian có sai số rất lớn — khiến **`xyz_p95` của `linear` cao gấp ~2 lần `nearest`** (`0.2621 m` vs `0.1416 m` ở 1 %, `0.0718 m` vs `0.0329 m` ở 10 %). Robot nên tin **`xyz_p95`** vì rủi ro va chạm đến từ nhóm điểm sai lớn nhất (đuôi phân phối và mép vật cản), nơi `linear` tạo vật cản ảo hoặc làm nhòe ranh giới nguy hiểm.

## 6. Đề xuất và rủi ro

| Thiết lập | threshold | eps | P | R | F1 | low lost |
|---|---|---|---|---|---|---|
| mặc định, seed 5–9 | 0.15 | 0.6 | 0.1937 | 0.8043 | 0.3122 | 0.4547 |
| chọn trên seed 0–4, báo trên seed 5–9 | 0.2 | 0.8 | 0.3558 | 0.8043 | 0.4933 | 0.6321 |

Lý do chọn, và một rủi ro khi chuyển sang dữ liệu thật.

**Lý do chọn (trên tập tuning seed 0–4):** Cấu hình đạt F1 cao nhất trên seed 0–4 là `(threshold=0.3, eps=0.8)` (`F1 = 0.5045`), nhưng ngưỡng `0.3` làm mất tới `97.98 %` điểm của vật cản thấp (`low_obstacle_points_lost = 0.9798`), thực tế khiến robot mù trước các vật cản cao `0.2–0.35 m` (chỉ tăng F1 giả tạo do xóa bớt cụm không nhãn). Trong các cấu hình giữ lại được vật cản thấp (`threshold <= 0.2`), cặp **`(threshold=0.2, eps=0.8)`** đạt **F1 cao nhất (`0.3333`)**, **Recall cao nhất (`0.7368`)**, **Precision cao nhất (`0.2154`)** và **mean IoU cao nhất (`0.4779`)**, trong khi `ground_recall = 0.9957` và vẫn bảo toàn ~41.3 % điểm vật cản thấp (`low_obstacle_points_lost = 0.5866`). Khi kiểm tra lại trên tập giữ lại **seed 5–9** (lưu ở `src/robot/results/ground_choice.json`), cấu hình này tăng `F1` từ `0.3122` lên **`0.4933`**, giữ nguyên `Recall = 0.8043`, gần gấp đôi `Precision` (`0.1937 → 0.3558`) với `mean_iou = 0.4911`.

**Rủi ro khi chuyển sang dữ liệu thật (KITTI / VinFast):** (1) RANSAC một mặt phẳng duy nhất sẽ gặp khó trên đường có độ dốc thay đổi, đường cong hoặc vỉa hè cao, dễ cắt mất vật thấp gần lề hoặc bỏ sót mặt đường xa (cần phân vùng như Patchwork++); (2) `cluster_boxes` dựng box thẳng trục (`yaw = 0`) nên với xe quay chéo chỉ thấy mặt chữ L sẽ bị phình box và giảm IoU mạnh, đồng thời `eps` cố định dễ tách xe ở xa hoặc gộp vật đứng gần ở cự ly gần.

## Bonus (nếu làm)

Không làm phần bonus.

## Dùng AI

Dùng AI để hỗ trợ sửa code, chạy kiểm thử/lệnh tạo kết quả, tổng hợp bảng số liệu và diễn đạt phân tích đánh đổi trong báo cáo dựa trên các tệp kết quả đã sinh.
