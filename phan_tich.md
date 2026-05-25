# Phân tích: Xác định cấp độ Log cho 3 trường hợp

1. **Thành công (INFO):** Trường hợp mã giảm giá hợp lệ ("VIP"). Mức `INFO` dùng để ghi dấu vết luồng chạy bình thường của ứng dụng (Happy Path). Sếp hoặc vận hành viên nhìn vào để đếm số lượng giao dịch thành công.

2. **Người dùng nhập sai/hết hạn (WARN):** Trường hợp mã là "EXPIRED". Mức `WARN` (Cảnh báo) dùng cho các tình huống lỗi nhưng do tác nhân bên ngoài (khách hàng nhập sai, request thiếu dữ liệu). Hệ thống vẫn đang khỏe mạnh, không bị sập hay lỗi code. Dev không cần thức dậy lúc nửa đêm để sửa lỗi này.

3. **Lỗi logic/Database (ERROR):** Trường hợp mất kết nối DB. Mức `ERROR` chỉ được dùng khi hệ thống thực sự gặp sự cố kỹ thuật (đứt cáp, sập server, null pointer exception). Khi dòng log này xuất hiện, các công cụ giám sát thường sẽ gửi SMS/Email báo động ngay lập tức để lập trình viên vào sửa. Việc lạm dụng ERROR cho cả lỗi khách hàng nhập sai sẽ gây hiện tượng "nhiễu sóng báo động" (ngập rác log).