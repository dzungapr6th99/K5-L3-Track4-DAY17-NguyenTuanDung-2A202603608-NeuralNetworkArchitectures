# Báo cáo Day 17 · Kiến trúc mạng nơ-ron

Thí nghiệm trên MNIST với 55.000 ảnh huấn luyện mỗi lượt, 2 epoch, CPU và PyTorch 2.15.0+cpu. Số liệu lấy từ [results.csv](results.csv). Độ chính xác được trình bày theo phần trăm.

## 1. MLP và CNN

| Model | Cấu hình | Tham số | `val_acc` qua 3 seed |
|---|---|---:|---:|
| `raw_mlp` | `default` | 50 890 | 95.23 ± 0.41% |
| `cnn` | `w8-flatten` | 9 098 | 98.12 ± 0.16% |

CNN gốc dùng khoảng 18% số tham số của MLP và đạt `val_acc` trung bình cao hơn 2.89 điểm phần trăm. CNN dùng cùng một bộ trọng số của mỗi kernel tại mọi vị trí, nên một bộ lọc có thể tìm cùng một nét ở nhiều vùng của ảnh. MLP duỗi ảnh thành vector và học trọng số riêng cho từng vị trí đầu vào.

## 2. Xáo pixel ở seed 0

| Model | `val_acc` ảnh gốc | `val_acc` ảnh xáo | Chênh lệch (điểm %) |
|---|---:|---:|---:|
| `raw_mlp` | 94.82% | 95.28% | +0.46 |
| `cnn` | 98.22% | 94.50% | −3.72 |

Cùng một hoán vị được áp dụng khi train và đánh giá. Hoán vị phá vỡ các quan hệ lân cận mà kernel CNN dùng để phát hiện nét chữ. Với MLP, các pixel chỉ đổi vị trí trong vector đầu vào, nên mạng vẫn có thể học từ thứ tự cố định mới. Mức tăng 0.46 điểm của MLP là quan sát ở seed 0.

## 3. Thử nghiệm ở seed 0

| Model | Cấu hình | `val_acc` | `val_shift4` | Tham số | p95 (ms) | Train (s) |
|---|---|---:|---:|---:|---:|---:|
| `cnn` | `w8-flatten` | 98.22% | 61.52% | 9 098 | 0.440 | 30.8 |
| `cnn` | `w8-flatten-aug2` | 97.88% | 90.50% | 9 098 | 0.324 | 31.5 |
| `cnn` | `w8-flatten-bn` | 98.16% | 63.94% | 9 146 | 0.521 | 35.1 |
| `lstm` | `default` | 96.78% | 46.78% | 24 714 | 0.929 | 11.2 |

LSTM đọc ảnh theo từng hàng. Lượt đo LSTM huấn luyện nhanh hơn CNN gốc (11.2 giây so với 30.8 giây), nhưng có nhiều tham số hơn, p95 cao hơn và độ chính xác thấp hơn với cả ảnh validation gốc và ảnh dịch. Augmentation giữ nguyên số tham số vì chỉ thay đổi ảnh đầu vào lúc train. Mỗi ảnh nhận một độ dịch riêng và phần viền lộ ra dùng màu nền MNIST sau chuẩn hóa.

## 4. Cấu hình đề xuất

Chọn **`cnn` · `w8-flatten-aug2`**. Ở seed 0, ngưỡng `val_acc` là 98.22% − 0.50 điểm phần trăm = 97.72%. Augmentation và BatchNorm đều qua ngưỡng. Augmentation đạt `val_shift4` cao nhất, tăng 28.98 điểm phần trăm so với CNN gốc, đổi lại `val_acc` giảm 0.34 điểm.

Trung bình ± độ lệch chuẩn mẫu qua seed 0, 1 và 2, tính theo %.

| Cấu hình CNN | `val_acc` | `val_shift4` | `test_acc` | `shift4_acc` |
|---|---:|---:|---:|---:|
| `w8-flatten` | 98.12 ± 0.16 | 60.35 ± 1.54 | 98.45 ± 0.09 | 62.95 ± 1.17 |
| `w8-flatten-aug2` | 97.95 ± 0.08 | 89.73 ± 1.37 | 98.49 ± 0.03 | 91.09 ± 1.31 |

Với augmentation, `shift4_acc` ở seed 0, 1 và 2 lần lượt là 92.18%, 91.46% và 89.64%. Trung bình trên ảnh test dịch phải 4 pixel tăng 28.14 điểm phần trăm, trong khi độ chính xác trên ảnh test gốc gần như giữ nguyên.

Một rủi ro khi dùng thực tế là ảnh có chữ số lệch sát mép có thể mất một phần nét. Các phép đo dịch phải 4 pixel trên MNIST chỉ phản ánh một mức độ và một hướng dịch cụ thể.
