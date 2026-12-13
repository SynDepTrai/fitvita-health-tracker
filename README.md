# FitVita — Theo dõi Sức khỏe, Lịch tập & Dinh dưỡng Cá nhân hóa

Ứng dụng web tiếng Việt thuần HTML/CSS/JavaScript (không cần cài đặt thư viện hay bước build), hỗ trợ giao diện Sáng/Tối và tối ưu cho cả máy tính lẫn điện thoại.

**Trải nghiệm trực tuyến:** https://syndeptrai.github.io/fitvita-health-tracker/

## Tính năng chính
- **Đánh giá chỉ số cơ thể theo giới tính:** Tính BMI (chuẩn Châu Á phân tách riêng ngưỡng Nam & Nữ), tỷ lệ mỡ cơ thể ước tính (Deurenberg), BMR, TDEE, cân nặng lý tưởng và thước đo màu 4 mức tự động điều chỉnh theo giới tính.
- **Lộ trình tập luyện & Nghỉ ngơi cá nhân hóa:** Phân chia riêng cho Nam & Nữ theo **3, 4, 5 hoặc 6 buổi/tuần**, tự động xen kẽ ngày nghỉ phục hồi kèm gợi ý chăm sóc sức khỏe.
- **Tự chọn nhóm cơ tập hôm nay:** Nếu bạn đã biết hôm nay muốn tập gì (*Ngực & Tay sau, Lưng & Tay trước, Chân & Đùi, Mông & Hông, Vai & Tay, Bụng & Đốt mỡ, Toàn thân, Giãn cơ*), chỉ cần chọn 1 chạm để rải sẵn bài tập chuẩn kèm hướng dẫn (và khôi phục lịch gốc bất cứ lúc nào).
- **Bảng lịch tập & Hướng dẫn kỹ thuật:** Checkbox hoàn thành, thanh tiến độ thời gian thực, hướng dẫn tư thế chuẩn, nhịp thở và lưu ý tránh chấn thương cho từng bài tập.
- **Tự động chốt buổi tập sau 5 tiếng:** Lưu mốc thời gian vào `localStorage`, tự khóa buổi tập quá 5 tiếng, thông báo danh sách bài tập bị bỏ lỡ khi quay lại web và mở sẵn buổi tiếp theo (kèm nút **Mô phỏng qua 5 tiếng** để kiểm thử nhanh).
- **Thực đơn 7 ngày đổi món liên tục:** 2 chế độ **Linh hoạt (Cơm gia đình Việt)** và **Khắt khe (Chuẩn Calo & Macro)**, 4 bữa/ngày, có nút **Đổi món khác** cho từng bữa.
- **Tùy chỉnh giao diện thân thiện:** Hỗ trợ chế độ Sáng/Tối và 5 bảng màu dịu mắt (*Xanh Ngọc, Xanh Biển, Xanh Rừng, Tím Nhẹ, San Hô Ấm*) đổi 1 chạm và lưu tự động.
- **Lưu trữ tự động:** Toàn bộ chỉ số, lịch tập, thực đơn và lịch sử được lưu trên `localStorage`.

## Cách chạy cục bộ hoặc đưa lên GitHub Pages
- **Chạy ngay trên máy:** Mở trực tiếp file `index.html` bằng trình duyệt.
- **Xuất bản miễn phí trên GitHub Pages:** Đẩy toàn bộ thư mục này lên repository GitHub, vào **Settings → Pages**, chọn nhánh `main` và thư mục `/ (root)` rồi bấm **Save**.
