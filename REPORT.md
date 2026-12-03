# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo.** `yolo26n.pt` pretrained trên COCO. Baseline chạy inference trực tiếp, ánh xạ `person` sang `pedestrian`. Các vòng train khởi tạo lại từ cùng weight và dùng tập ảnh tích lũy gồm 20, 35 và 50 ảnh. Cấu hình train giữ nguyên ở 50 epoch, ảnh 640 px, batch 8 và `freeze=23`.
- **Bộ test.** 30 ảnh từ `R04`, `R05`, `R06`, mỗi đoạn ghi 10 ảnh. Bộ test đã chốt có 106 box gồm 79 `car`, 17 `truck` và 10 `pedestrian`. Cả bốn lượt đánh giá dùng cùng SHA-256 của `labels/test.xml`.
- **Chọn 20 ảnh vòng 0.** Giữ danh sách do công cụ tạo bằng seed `42`. Cách này tái lập được và trải ảnh trên 7 đoạn ghi trong pool, với 2–3 ảnh mỗi đoạn và khoảng cách tối thiểu 3 giây giữa các ảnh cùng đoạn.
- **Quy ước gán nhãn thêm.** Không có quy ước bổ sung được ghi nhận. Bộ test và round 0 dùng box nháp YOLO26n rồi được người làm bài soát và đánh dấu duyệt. Round 1 và round 2 dùng pre-label của model vòng trước, với trợ lý hỗ trợ rà và sửa trực tiếp trong editor.

## 2. Kết quả từng phase

AP50 đo chất lượng phát hiện theo từng lớp với ngưỡng IoU 0,50. mAP50 là trung bình AP50 của ba lớp. Precision, recall, F1 và số lỗi dùng ngưỡng confidence 0,25. [Bảng kết quả do pipeline sinh](results/summary.md)

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.891 | 0.949 | 0.877 | 0.912 | 0.931 | 0.796 | 0.945 |
| round0 | 20 | 0.811 | 0.907 | 0.830 | 0.867 | 0.960 | 0.627 | 0.844 |
| round1 | 35 | 0.795 | 0.885 | 0.802 | 0.842 | 0.929 | 0.523 | 0.933 |
| round2 | 50 | 0.778 | 0.851 | 0.811 | 0.831 | 0.932 | 0.490 | 0.914 |

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và giả thuyết |
|---|---:|---|---|
| round1 | 15/15 | 66 / 0 / 0 / 5 / 1 | `d19_051.jpg` có điểm 0,9134. Nhiều xe che nhau ở giao lộ, và phần khung lưới của vật thể lớn giữa ảnh dễ bị nhận là thân xe tải. |
| round2 | 15/15 | 37 / 0 / 0 / 2 / 0 | `d19_129.jpg` có điểm 0,6957. Dãy xe đỗ trong bóng tối, các xe chồng lên nhau và một số xe bị cắt ở mép ảnh, khiến ranh giới giữa các xe khó thấy. |

Điểm bất định lấy từ lượt chạy chọn ảnh cho vòng kế tiếp. Hai box được thêm ở round 2 là `car` ở `d19_032.jpg` và `truck` ở `d19_133.jpg`. [Điểm chọn round 1](results/round0/scores.csv) · [Điểm chọn round 2](results/round1/scores.csv) · [Chỉnh sửa round 1](labels/round1.edits.json) · [Chỉnh sửa round 2](labels/round2.edits.json)

## 4. Phân tích

- **So với baseline COCO.** mAP50 giảm từ 0,891 xuống 0,778 sau round 2, khoảng 11,3 điểm phần trăm. `car` cải thiện nhiều nhất so với baseline ở round 0 (0,931 → 0,960) rồi về gần mức baseline ở round 2 (0,932). `pedestrian` phục hồi rõ nhất từ round 0 đến round 1 (0,844 → 0,933) và kết thúc ở 0,914. `truck` yếu nhất và giảm qua cả ba vòng (0,796 → 0,627 → 0,523 → 0,490). Tập train cuối có 134 box `car`, 15 `truck` và 7 `pedestrian`. Ít ví dụ `truck` và cách phân biệt pickup với xe tải là hai giả thuyết có thể giải thích một phần mức giảm.
- **Bỏ sót.** Ở `d19_042.jpg`, round 2 không có dự đoán `pedestrian` từ ngưỡng 0,25 trong khi nhãn test có một người ở bên phải. Box chỉ rộng khoảng 14 px và người đứng trong vùng bóng cây, nên tương phản thấp có thể làm model bỏ sót.
- **Nhận nhầm lớp.** Ở `d19_084.jpg`, round 2 dự đoán `car` với confidence 0,9166 cho cùng chiếc xe mà bộ test ghi là `truck` (IoU khoảng 0,98). Ảnh cho thấy một chiếc pickup nhìn từ phía sau. Guideline xếp pickup thùng thấp vào `car`, nên ví dụ này cũng cho thấy nhãn tham chiếu có thể góp phần vào lỗi `car`/`truck` được ghi nhận. Bộ test đã chốt được giữ nguyên. [Guideline](docs/GUIDELINE.md) · [Nhãn test](labels/test.xml) · [Dự đoán round 2](results/round2/test_predictions.csv)
- **Ảnh chọn bằng active learning.** Round 0 trải 20 ảnh trên 7 đoạn ghi. Model chọn ảnh theo điểm bất định nên 15 ảnh round 1 tập trung vào 4 đoạn, trong đó riêng `R07` chiếm 6 ảnh. Round 2 trải trên 6 đoạn. Các ca như giao lộ có xe che nhau và xe đỗ trong bóng tối giúp tìm nhãn bị sót, nhưng trong lần chạy này điểm mAP50 không tăng khi bổ sung các ảnh đó.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn ghi, nên kết quả có thể thay đổi trên các đoạn đường, thời tiết hoặc góc nhìn khác. `truck` và `pedestrian` chỉ có 17 và 10 box test, nên vài lỗi có thể làm AP theo lớp thay đổi đáng kể. Box nháp của bộ test xuất phát từ YOLO26n, cùng weight với baseline. Việc soát nhãn có thể vẫn giữ lại một số thiên lệch từ gợi ý ban đầu.
- Báo cáo dừng ở round 2, khi đã hoàn thành các vòng bắt buộc. Pipeline đã sinh danh sách ứng viên round 3. Nếu có thêm hai giờ, nên ưu tiên soát kỹ các ảnh có `truck`, thống nhất cách gán pickup và bổ sung ảnh xe tải từ dữ liệu train. Sau đó có thể so sánh trên một tập đánh giá độc lập với nhãn rà thủ công để kiểm tra xem mức giảm có lặp lại hay không.
