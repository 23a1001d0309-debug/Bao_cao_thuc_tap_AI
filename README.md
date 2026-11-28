# Bao-cao-thuc-tap-AI

Báo cáo thực tập

# BÁO CÁO THỰC TẬP AI

## Phase 2 – Data Annotation

- Gán nhãn hình ảnh quả hồng bằng công cụ CVAT.
- Phương pháp: Bounding Box.
- Số lượng: 3 ảnh.
- Trạng thái: Đã hoàn thành.

## Phase 3.1 – CNN trên CIFAR-10

- Nghiên cứu mạng nơ-ron tích chập CNN.
- Xây dựng và huấn luyện mô hình CNN tự thiết kế bằng PyTorch (3 khối Conv - BatchNorm - ReLU - MaxPool với 32, 64, 128 bộ lọc, Dropout 0.5).
- Phân loại 10 lớp đối tượng.
- Huấn luyện qua 10 Epoch (Adam, learning rate 0.001, batch size 128).
- Training Loss: 0,532 (epoch 10).
- Test Accuracy: 77,88%.
- Trạng thái: Đã hoàn thành.

## Phase 3.2 – Vision Transformer trên CIFAR-100

- Nghiên cứu kiến trúc Vision Transformer (ViT).
- Sử dụng mô hình ViT-Base/16 (google/vit-base-patch16-224-in21k) và Transfer Learning.
- Phân loại 100 lớp đối tượng.
- Huấn luyện qua 3 Epoch trên tập con 10.000 ảnh train, đánh giá trên 2.000 ảnh test (Adam, learning rate 3e-5, batch size 32).
- Training Loss: 2,8713.
- Validation Loss: 3,0046.
- Test Accuracy: 79,05%.
- Trạng thái: Đã hoàn thành.

## Công cụ sử dụng

- CVAT.
- Google Colab.
- Python.
- PyTorch.
- Hugging Face Transformers, Datasets.
- GitHub.

## Kết luận

Đã thực hành thu thập, gán nhãn dữ liệu, nghiên cứu và ứng dụng các kiến trúc học sâu trong bài toán phân loại hình ảnh.
