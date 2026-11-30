# 6451071088_Lab2 - Khai phá dữ liệu - Báo cáo thực hành buổi 2

- **Sinh viên:** Trần Đình Võ - **MSSV:** 6451071088
- **GVHD:** ThS. Nguyễn Thiện Dương
- **Nội dung:** Phân lớp dữ liệu bằng cây quyết định (ID3, CART) và Naive Bayes, đánh giá bằng ma trận nhầm lẫn, precision, recall, F-measure.

Mỗi câu là một file notebook riêng, đặt tên theo cú pháp `<MSSV>_LAB2_Bai<X>_T<trang>_Cau<n>.ipynb` (số trang tính theo ứng dụng đọc PDF).

## Cấu trúc

| Thư mục | Bài | Nội dung |
|---|---|---|
| `Phan1/` | Bài 1 (Trang 23-25) - `Bai1_T23_Cau1..12` | Dự đoán doanh số đồ chơi: mâu thuẫn, ID3, CART, Naive Bayes + Laplace, ma trận nhầm lẫn (câu a đến l) |
| `Phan1/` | Bài 2 (Trang 25-26) - `Bai2_T25_Cau1..5` | Phân tích cảm xúc: mâu thuẫn, CART, Naive Bayes, so sánh (câu a đến e) |
| `Phan2/` | Bài 3 (Trang 26) - `Bai3_T26_Cau1..10` | Yêu cầu lập trình hoàn chỉnh trên Adult Income |
| `Phan2/` | Bài 4 (Trang 26) - `Bai4_T26_Cau1..9` | Red Wine Quality (chia 70/30) |
| `Phan2/` | Bài 5 (Trang 26-27) - `Bai5_T26_Cau1..9` | Heart Disease (đổi tên cột, tiền xử lý) |
| `Phan2/` | Bài 6 (Trang 27) - `Bai6_T27_Cau1..8` | Mushroom Classification (chia 70/30) |
| `Phan2/` | Bài 7 (Trang 27-31) - `Bai7_T27_Cau1..5` | Nhận dạng chữ số viết tay bằng cây ID3 (sklearn digits + ảnh chụp) |
| `Phan3/` | Bài tập thêm 1 (Trang 31-32) - `BaiThem1_T31_Cau1..2` | Naive Bayes học tăng dần trên dữ liệu vô tận, theo dõi mô hình theo thời gian |
| `Phan3/` | Bài tập thêm 2 (Trang 32) - `BaiThem2_T32_Cau1` | F-measure của các bài tập cơ bản |
| `Dataset/` | | adult.data.csv, adult.test.csv, winequality-red.csv, heart.csv, mushrooms.csv, test_image_Bai7.jpg, test_image_Bai7_2.jpg |
| `Output/` | | Hình cây quyết định được lưu khi chạy notebook |

## Cách chạy

```bash
pip install -r requirements.txt
jupyter notebook
```

Mở notebook trong `Phan1/`, `Phan2/` hoặc `Phan3/` rồi chọn **Kernel → Restart & Run All**.
