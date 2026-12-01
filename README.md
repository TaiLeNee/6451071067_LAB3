# Khai phá dữ liệu – Lab 3

Sinh viên: **Lê Công Tài**  
MSSV: **6451071067**  
Lớp: **CQ.CNTT.64**

## Các notebook

| File | Nội dung |
|---|---|
| `6451071067_LAB3_Bai1_Trang1.ipynb` | Iris: phân lớp bằng cây quyết định, Naïve Bayes, KNN, Neural Network; câu a–j |
| `6451071067_LAB3_Bai2_Trang5.ipynb` | MNIST Neural Network: câu a–n |
| `6451071067_LAB3_Bai3_Trang7.ipynb` | MNIST K-Fold: câu d–l, có cell tiền đề a–c |
| `6451071067_LAB3_Bai4_Trang9.ipynb` | Iris K-Fold: câu c–g, có cell tiền đề a–b |
| `6451071067_LAB3_Bai2_Trang18_19.ipynb` | Mall Customers: 9 yêu cầu K-Means |
| `6451071067_LAB3_Bai5_Trang26.ipynb` | MNIST K-Means, đối chiếu nhãn thật |
| `6451071067_LAB3_Bai6_Trang26.ipynb` | Giảm ảnh xuống 32 màu bằng K-Means |
| `6451071067_LAB3_Bai5_Trang29.ipynb` | WDBC: phân cụm khối u lành/ác tính |

Báo cáo: `6451071067_LAB3_BaoCao_TheoFormatLAB1.docx` – có mã nguồn, nhận xét và mục **Kết quả** trống để chèn ảnh Jupyter thực tế.

## Cài đặt và chạy trên Windows

Khuyên dùng **Python 3.11** trong môi trường ảo riêng (đặc biệt cho TensorFlow; Python 3.14 có thể chưa được hỗ trợ bởi bộ thư viện của máy):

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m notebook
```

Mở từng `.ipynb`, chọn **Kernel → Restart Kernel and Run All Cells**. Luôn chạy các cell theo thứ tự.

## Dataset

- Iris có sẵn trong `sklearn.datasets.load_iris`.
- Mall: `data/Mall_Customers.csv` (đã đính kèm, 200 dòng).
- WDBC: `data/wdbc.data`, `data/wdbc.names` (đã đính kèm, 569 dòng, 30 đặc trưng).
- MNIST tải qua `tensorflow.keras.datasets.mnist.load_data()`; lần đầu cần kết nối Internet hoặc bộ dữ liệu Keras đã cache.
- Bài 6: đặt ảnh riêng tại `data/anh_goc.jpg` hoặc `data/anh_goc.png`. Nếu không có, notebook dùng ảnh `china.jpg` đi kèm scikit-learn. Ảnh mẫu và bản PNG 32 màu đã chạy thử cũng được đính kèm trong `data/`.

## Trạng thái kiểm thử

- **Đã chạy thật:** Bài 2 trang 18–19 (toàn bộ), Bài 5 trang 29 (toàn bộ), Bài 6 trang 26 (toàn bộ), Bài 1 trang 1 (câu a–g).
- **Đã kiểm tra cú pháp nhưng chưa huấn luyện được ở môi trường tạo file:** các cell cần TensorFlow/MNIST tại Bài 1 câu h–j, Bài 2 trang 5, Bài 3 trang 7, Bài 4 trang 9 và Bài 5 trang 26. Môi trường tạo file chưa có TensorFlow, nên không có số liệu huấn luyện giả.
- Bài 3 có 10 fold × 5 epoch và Bài 4 có 10 fold × 100 epoch. Bài 5 trang 26 gom 60.000 ảnh MNIST kích thước 784 chiều bằng K-Means. Các bước này khá nặng, máy có thể chạy lâu.

## Yêu cầu nộp

Template Lab 3 quy định mỗi câu một file `.ipynb` và repository GitHub duy nhất. Theo quy ước thực hành người dùng đã chọn ở Lab 1/2, gói này bố trí **mỗi bài một notebook**, mỗi câu một cell. Nếu giảng viên yêu cầu nghiêm ngặt mỗi câu một file, cần tách các cell thành notebook độc lập trước khi nộp. Link GitHub trong Word vẫn là chỗ trống để bạn dán URL thật; ảnh kết quả cũng cần chụp từ máy bạn.

Template gốc in tên repo là `<MSSV>_Lab23`, có vẻ là lỗi gõ, nên nên xác nhận với giảng viên trước khi đặt tên repo. Tên hợp lý tương ứng Lab 3 là `6451071067_Lab3`.
