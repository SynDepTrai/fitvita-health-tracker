<div align="center">

# 💚 FitVita — Theo Dõi Sức Khỏe, Lịch Tập & Dinh Dưỡng Cá Nhân Hóa

**Ứng dụng web tiếng Việt thuần HTML/CSS/JavaScript (không framework, không bước build, lưu cục bộ 100% trên trình duyệt) giúp đánh giá chỉ số cơ thể chuẩn Châu Á theo giới tính, lập lịch tập luyện cá nhân hóa, lên thực đơn 7 ngày và tự động chốt buổi tập sau 5 tiếng.**

![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20%7C%20Vanilla%20JS-F7DF1E?logo=javascript&logoColor=black)
![HTML5 & CSS3](https://img.shields.io/badge/Stack-HTML5%20%7C%20CSS3%20%7C%20ES6-E34F26?logo=html5&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-LocalStorage%20100%25%20Private-10B981)
![Responsive](https://img.shields.io/badge/UI-Desktop%20%26%20Mobile%20%7C%205%20Palettes-0EA5E9)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-2EA44F?logo=githubpages&logoColor=white)](https://syndeptrai.github.io/fitvita-health-tracker/)

[🚀 Mở bản Live Demo](https://syndeptrai.github.io/fitvita-health-tracker/) · [Tính năng chính](#-tính-năng-chính) · [Chỉ số & Công thức](#-chỉ-số-cơ-thể--công-thức) · [Cơ chế chốt buổi 5 tiếng](#-cơ-chế-tự-động-chốt-buổi-tập-sau-5-tiếng) · [Chạy cục bộ](#-chạy-cục-bộ--triển-khai)

</div>

---

## ✨ Tính năng chính

| Phân hệ | Mô tả chi tiết |
| :--- | :--- |
| **📊 Tổng quan & Chỉ số cơ thể** | Tính **BMI chuẩn Châu Á** phân tách ngưỡng Nam/Nữ, tỷ lệ mỡ cơ thể ước tính (**Deurenberg**), **BMR** (**Mifflin-St Jeor**), **TDEE**, khoảng cân nặng lý tưởng và thước đo màu 4 mức tự căn theo giới tính. |
| **🏋️ Lịch tập cá nhân hóa** | Tự động chia lộ trình riêng cho **Nam & Nữ** theo **3, 4, 5 hoặc 6 buổi/tuần**, xen kẽ ngày nghỉ phục hồi kèm gợi ý giãn cơ và chăm sóc sức khỏe. |
| **🎯 Tự chọn nhóm cơ hôm nay** | Chọn nhanh 1 chạm (*Ngực & Tay sau, Lưng & Tay trước, Chân & Đùi, Mông & Hông, Vai & Tay, Bụng & Đốt mỡ, Toàn thân, Giãn cơ*) để rải sẵn bài tập chuẩn và khôi phục lịch gốc bất cứ lúc nào. |
| **📖 Hướng dẫn kỹ thuật chi tiết** | Checkbox hoàn thành từng bài, thanh tiến độ thời gian thực và modal hướng dẫn tư thế chuẩn, nhịp thở, lưu ý tránh chấn thương. |
| **⏱️ Tự động chốt buổi sau 5 tiếng** | Tự khóa buổi tập khi quá 5 giờ kể từ lúc bắt đầu, liệt kê các bài bị bỏ lỡ khi người dùng quay lại và mở sẵn buổi tiếp theo; tích hợp nút **Mô phỏng qua 5 tiếng** để kiểm thử luồng ngay lập tức. |
| **🥗 Thực đơn 7 ngày linh hoạt** | 2 chế độ **Linh hoạt (Cơm gia đình Việt)** và **Khắt khe (Chuẩn Calo & Macro)** với 4 bữa/ngày (`Sáng`, `Trưa`, `Phụ`, `Tối`) và nút **Đổi món khác** cho từng bữa. |
| **🎨 Giao diện thân thiện mắt** | Hỗ trợ chế độ **Sáng / Tối** và **5 bảng màu dịu mắt** (*Xanh Ngọc, Xanh Biển, Xanh Rừng, Tím Nhẹ, San Hô Ấm*), tối ưu cả Desktop lẫn thanh điều hướng đáy cho Mobile. |

---

## 🧮 Chỉ số cơ thể & Công thức

Toàn bộ logic tính toán được tách thuần và xác định (deterministic) trong [`engine.js`](./engine.js):

| Chỉ số | Công thức / Chuẩn áp dụng | Ghi chú |
| :--- | :--- | :--- |
| **BMI (Nam)** | Chuẩn Châu Á (IDI & WPRO) hiệu chỉnh | Thiếu cân `< 18.5` · Cân đối `18.5–23.4` · Thừa cân `23.5–26.9` · Béo phì `≥ 27.0` |
| **BMI (Nữ)** | Chuẩn Châu Á (IDI & WPRO) hiệu chỉnh | Thiếu cân `< 18.5` · Cân đối `18.5–21.9` · Thừa cân `22.0–24.9` · Béo phì `≥ 25.0` |
| **Tỷ lệ mỡ cơ thể** | Công thức **Deurenberg** | Phân tách theo BMI, tuổi và giới tính (`sex = 1` Nam, `0` Nữ) |
| **BMR & TDEE** | Công thức **Mifflin-St Jeor** × hệ số vận động | Tự động đề xuất mục tiêu Calo (tăng cân, giữ dáng hoặc giảm mỡ an toàn) |

---

## ⏱️ Cơ chế tự động chốt buổi tập sau 5 tiếng

```mermaid
flowchart LR
  START["Bắt đầu tập<br/>Lưu timestamp vào localStorage"] --> CHECK{"Quá 5 giờ<br/>chưa hoàn thành?"}
  CHECK -->|"Chưa"| ACTIVE["Tiếp tục tick bài tập<br/>& theo dõi tiến độ"]
  CHECK -->|"Quá 5 tiếng<br/>(hoặc bấm Mô phỏng qua 5h)"| LOCK["Tự động chốt buổi<br/>Ghi vào Lịch sử tập"]
  LOCK --> MODAL["Hiện thông báo bài bỏ lỡ<br/>& mở sẵn buổi kế tiếp"]
```

---

## 📂 Cấu trúc dự án

```text
fitvita-health-tracker/
├── index.html      # Giao diện SPA 4 tab (Chỉ số, Lịch tập, Thực đơn, Lịch sử) & modals
├── styles.css      # Thiết kế responsive, Dark/Light mode & 5 bảng màu tuỳ biến
├── engine.js       # Logic tính chỉ số, lịch tập, thực đơn & quy tắc chốt buổi 5h (UMD)
├── data.js         # Dữ liệu mức vận động, kho bài tập có hướng dẫn & thực đơn Việt 7 ngày
├── app.js          # Điều khiển DOM, sự kiện người dùng & đồng bộ localStorage
├── favicon.svg     # Biểu tượng thương hiệu FitVita dạng SVG
└── README.md
```

---

## 🚀 Chạy cục bộ & Triển khai

### 1. Chạy ngay trên máy (không cần cài đặt)

```bash
git clone https://github.com/SynDepTrai/fitvita-health-tracker.git
cd fitvita-health-tracker
```

Mở trực tiếp file `index.html` bằng bất kỳ trình duyệt hiện đại nào (Chrome, Edge, Safari, Firefox).

### 2. Xuất bản miễn phí lên GitHub Pages

1. Đẩy mã nguồn lên repository GitHub của bạn.
2. Vào **Settings → Pages**.
3. Chọn nhánh `main`, thư mục `/ (root)` rồi bấm **Save**.

> **Quyền riêng tư:** Toàn bộ dữ liệu cá nhân (chiều cao, cân nặng, lịch tập, thực đơn, lịch sử và tông màu) được lưu hoàn toàn trong `localStorage` (`fitvita_state_v1`) ngay trên thiết bị của bạn, không gửi lên máy chủ nào.
