# Mobile Game Analytics: A/B Testing & Churn Prediction

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2C2D72?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

## Project Overview
Dự án phân tích hành vi của người chơi Mobile Game thông qua việc xử lý lượng lớn dữ liệu log sự kiện (~9.6 triệu lượt đăng nhập, 1 triệu lượt đăng ký, 400.000 log thanh toán). Dự án tập trung vào hai nghiệp vụ cốt lõi của ngành công nghiệp Game: Đánh giá hiệu quả tính năng mới thông qua **A/B Testing** và giữ chân người chơi bằng mô hình dự đoán rời bỏ **Churn Prediction**.

## Tính năng & Workflow cốt lõi
1. **Data Engineering:** Xử lý và chuyển đổi cấu trúc các file Log thô thành mô hình **Star Schema** (Fact_Revenue, Fact_Daily_Activity, Dim_User...).
2. **A/B Testing Analysis:**
   * Thực hiện **SRM Check (Sample Ratio Mismatch)** bằng Chi-Square để đảm bảo hệ thống phân luồng traffic (50/50) không bị lỗi trước khi phân tích.
   * So sánh tỷ lệ chuyển đổi (Conversion Rate) và Doanh thu trung bình (ARPU) giữa nhóm Control và Treatment.
3. **Churn Prediction:** Xây dựng mô hình **Random Forest** để phân loại rủi ro rời bỏ của người chơi (High/Medium/Low Risk) dựa trên hành vi của họ trong 7 ngày đầu tiên (Feature Window).

## Business Insights
### 1. Phân tích A/B Testing
* **Kết quả:** Tính năng mới làm Tăng ý nghĩa thống kê về Tỷ lệ chuyển đổi (P-value = 0.043) nhưng KHÔNG tạo ra sự khác biệt về Doanh thu trung bình (P-value = 0.07). 
* **Business Insight:** Tính năng thử nghiệm hoạt động rất tốt trong vai trò "mồi nhử" (Low-ticket item) để chuyển đổi người chơi cày chay (Free-to-play) thành người nạp lần đầu (First-time buyers), nhưng chưa đủ sức hút để tăng tổng chi tiêu (ARPU). Cần thiết kế thêm các gói up-sell cho tệp user mới này.

### 2. Dự đoán Churn & Tránh Overfitting
* Tập dữ liệu game bộc lộ rõ tính chất **Day-1 Churn** (hơn 75% user từ bỏ game ngay trong 1-2 ngày đầu). Việc đưa dữ liệu thô vào mô hình dễ gây ra hiện tượng Overfitting (Accuracy giả tạo > 98%).
* **Giải pháp:** Thiết lập ràng buộc cho thuật toán Tree-based (`max_depth=5`, `min_samples_leaf=10`) để mô hình không học vẹt. 
* **Actionable Insight:** Nhận diện tệp **High Risk Users** ngay cuối tuần đầu tiên. Đề xuất hệ thống tự động gửi Push Notification kèm Giftcode trị giá nhỏ (~$1) vào ngày thứ 7 để tăng tỷ lệ Retention, tối ưu hóa vòng đời người chơi (LTV).

## Cấu trúc Repository
```text
├── data/
│   ├── raw/                
│   ├── cleaned/            
│   ├── star_schema/        
│   └── features_and_training/            
├── notebooks/
│   ├── data_preprocessing.ipynb
│   ├── star_schema.ipynb
│   ├── AB_testing.ipynb
│   └── training.ipynb
├── dashboard/
└── README.md
