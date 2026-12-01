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
