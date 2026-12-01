# Báo cáo Day 17

Số ảnh train (`n_train`): **55.000** cho mọi lượt; validation 5.000 ảnh, test 10.000 ảnh. Máy chạy Windows, CPU Intel64 Family 6 Model 141, PyTorch 2.15.0+cpu, tối đa 4 luồng. Các cấu hình phân loại train 2 epoch. Số liệu phân loại lấy từ `results.csv`; accuracy dưới đây dùng %, ± là độ lệch chuẩn mẫu qua seed 0, 1, 2.

## 1. MLP và CNN

| Model | Tham số | val_acc qua 3 seed |
|---|---:|---:|
| raw_mlp | 50.890 | 95,23 ± 0,41 |
| cnn w8-flatten | 9.098 | 98,09 ± 0,16 |

CNN dùng ít tham số hơn khoảng 5,59 lần và đạt val_acc cao hơn 2,86 điểm phần trăm. Cùng một kernel được áp dụng ở mọi vị trí nên có thể nhận ra nét cục bộ ở nhiều nơi mà không cần trọng số riêng cho từng vị trí như MLP. Tuy nhiên, pooling và head flatten vẫn phụ thuộc vị trí: CNN seed 0 giảm từ 98,20% xuống 61,26% khi dịch phải 4 pixel. Thời gian train trung bình MLP/CNN là 1,4/14,7 giây; trung vị p95 qua các seed là 0,042/0,225 ms, nên ít tham số chưa đồng nghĩa chạy nhanh hơn.

## 2. Xáo pixel ở seed 0

| Model | val_acc ảnh gốc | val_acc ảnh xáo | Chênh lệch (điểm phần trăm) |
|---|---:|---:|---:|
| raw_mlp | 94,82 | 95,28 | +0,46 |
| cnn | 98,20 | 94,52 | −3,68 |

Một hoán vị cố định được dùng cho cả train, val và test; mỗi model được train lại. MLP vẫn tiếp cận toàn bộ pixel qua các kết nối đầy đủ nên có thể học cách ánh xạ mới. Mức tăng nhỏ ở một seed chưa đủ chứng minh xáo pixel có lợi. CNN mất quan hệ lân cận giữa các nét nên kernel cục bộ kém hiệu quả; lợi thế so với MLP không còn trong lượt này.

## 3. Thử nghiệm ở seed 0

| Model | Config | val_acc | val_shift4 | params | p95_ms | train_s |
|---|---|---:|---:|---:|---:|---:|
| cnn | w8-flatten | 98,20 | 61,26 | 9.098 | 0.241 | 15.0 |
| cnn | w8-flatten-aug2 | 97,88 | 90,68 | 9.098 | 0.227 | 15.5 |
| cnn | w8-flatten-bn | 98,16 | 63,86 | 9.146 | 0.257 | 15.8 |
| lstm | default | 96,82 | 47,62 | 24.714 | 0.222 | 4.8 |
| mamba | default | 96,26 | 39,96 | 18.474 | 4.228 | 124.3 |

Bốn thay đổi được đo riêng: augmentation, BatchNorm, LSTM và Mamba; không ghép thay đổi. Augmentation dịch mỗi ảnh train theo một (dx, dy) riêng trong [−2, 2], tô phần trống bằng nền đã chuẩn hóa; val/test không được augmentation. Cách này tăng val_shift4 thêm 29,42 điểm phần trăm, đổi lại val_acc giảm 0,32 điểm. BatchNorm chỉ tăng khả năng chịu dịch 2,60 điểm. LSTM đọc 28 hàng tuần tự, train nhanh hơn CNN trong phép đo này nhưng cần khoảng 2,72 lần tham số, val_acc thấp hơn 1,38 điểm và chịu dịch kém hơn; p95 gần CNN và chỉ là số đo của máy chạy. Mamba dùng selective scan qua từng hàng; vòng lặp Python khiến train và dự đoán chậm hơn CNN, trong khi cả val_acc và val_shift4 đều thấp hơn ở lượt này.

## 4. Cấu hình đề xuất

- Chọn **model `cnn`, config `w8-flatten-aug2`**. Ngưỡng seed 0 là 0.9820 − 0.0050 = **0.9770**. Augmentation (0.9788) và BatchNorm (0.9816) đạt ngưỡng; LSTM (0.9682) bị loại. Trong các cấu hình đạt ngưỡng, augmentation có val_shift4 cao nhất (0.9068). Việc chọn chỉ dựa trên validation, trước khi tổng hợp kết quả test cuối. Lượt Mamba bổ sung cũng dưới ngưỡng (0.9626), nên không thay đổi lựa chọn.
- Kết quả qua ba seed:

| Model / config | val_acc (%) | val_shift4 (%) | test_acc (%) | shift2_acc (%) | shift4_acc (%) |
|---|---:|---:|---:|---:|---:|
| cnn / w8-flatten | 98,09 ± 0,16 | 60,55 ± 1,12 | 98,48 ± 0,10 | 95,30 ± 0,68 | 63,06 ± 1,25 |
| cnn / w8-flatten-aug2 | 97,95 ± 0,09 | 89,71 ± 1,47 | 98,51 ± 0,03 | 97,76 ± 0,19 | 91,10 ± 1,41 |

Ở seed 0/1/2, augmentation thay đổi val_acc lần lượt −0,32/+0,16/−0,24 điểm và tăng val_shift4 +29,42/+31,16/+26,88 điểm. Khả năng chịu dịch cải thiện ở cả ba seed; chênh lệch test_acc ảnh gốc chỉ +0,03 điểm, chưa đủ kết luận tốt hơn. Train trung bình tăng từ 14,7 lên 19,3 giây; trung vị p95 tăng từ 0,225 lên 0,280 ms, có dao động theo tải máy. Rủi ro thực tế: ảnh xoay, nhiễu hoặc nét viết khác MNIST chưa được kiểm chứng; dịch xa có thể cắt mất nét dù đã augmentation.

### Bonus diffusion

Đã hoàn thành TODO-A, TODO-M, TODO-D1/D2; cả 7 test mở rộng PASS. U-Net có 349.633 tham số, train 3 epoch trên 55.000 ảnh với seed 0, CPU 4 luồng, mất 732,9 giây; loss trung bình từng epoch: 0.1323 → 0.0422 → 0.0364. Dùng cùng model, seed và DDIM `eta=1`, `T=200` để sinh 64 ảnh mỗi lượt; số đo do `diffuse.py` ghi vào `diffusion.csv`.

| Lần gọi mạng | Thời gian cho 64 ảnh (s) | ms/lần gọi | Ảnh mẫu |
|---:|---:|---:|---|
| 200 | 21.72 | 108.6 | [samples_200.png](samples_200.png) |
| 20 | 1.88 | 93.8 | [samples_20.png](samples_20.png) |
| 5 | 0.42 | 83.5 | [samples_5.png](samples_5.png) |

Quan sát ảnh: ở 200 và 20 lần gọi, nhiều chữ số có nét tương đối rõ nhưng vẫn có mẫu méo, khó đọc. Với 5 lần gọi, nét nhòe, nhiều vệt và hình chưa hoàn chỉnh hơn. Giảm xuống 20/5 lần gọi nhanh hơn khoảng 11,55/51,71 lần so với 200. Thời gian giảm gần theo số lần gọi vì mỗi bước cần một lần chạy U-Net; chi phí mỗi lần vẫn dao động theo tải CPU. Đây là đánh giá trực quan trên một seed, chưa phải số đo định lượng chất lượng ảnh.
