# 🌸 FLOWER SHOP MVC5 - PHÂN CHIA NHÓM (TEAM ROLES)

> Dự án được phát triển theo mô hình **MVC 5**, tối ưu hóa quy trình từ Backend, Frontend đến Database với đội ngũ **4 thành viên**.

---

## 🛡️ THÀNH VIÊN 1: SECURITY & API CORE
![Security](https://img.shields.io/badge/Security-Red?style=for-the-badge&logo=security) ![API](https://img.shields.io/badge/API_RESTful-Blue?style=for-the-badge&logo=postman)

**🎯 Nhiệm vụ chính:** Quản lý định danh, bảo mật hệ thống và cung cấp API nền tảng.

| 🧠 Thuật toán & Logic | 📂 Source Code Phụ trách |
| :--- | :--- |
| **🔐 Authentication:**<br>• Hash mật khẩu an toàn.<br>• Kiểm tra trùng Email, khởi tạo Session. | `Controllers/AccountController.cs`<br>*(Login, Register, Logout)* |
| **🛡️ Security:**<br>• Filter `AdminAuthorization` chặn truy cập trái phép.<br>• Bảo vệ Endpoint quan trọng. | `Filters/AdminAuthorization.cs`<br>*(Middleware phân quyền)* |
| **🌐 API Service:**<br>• Xây dựng API cho Categories.<br>• Chuẩn hóa JSON response (200, 400). | `Controllers/CategoriesApiController.cs`<br>*(API CRUD Danh mục)* |

---

## 🎨 THÀNH VIÊN 2: FRONTEND & SEARCH ENGINE
![Frontend](https://img.shields.io/badge/User_Interface-Green?style=for-the-badge&logo=html5) ![Search](https://img.shields.io/badge/Search_Engine-Teal?style=for-the-badge&logo=google)

**🎯 Nhiệm vụ chính:** Tối ưu trải nghiệm người dùng, hiển thị sản phẩm và bộ lọc tìm kiếm thông minh.

| 🧠 Thuật toán & Logic | 📂 Source Code Phụ trách |
| :--- | :--- |
| **🔍 Advanced Filter:**<br>• Truy vấn **LINQ động** đa điều kiện (Tên, Giá, Hãng).<br>• Sắp xếp dữ liệu (Sort) theo tiêu chí. | `Controllers/ProductController.cs`<br>*(Client Side: List, Detail)* |
| **📄 Pagination:**<br>• Thuật toán phân trang (`Skip`/`Take`).<br>• Tính tổng số trang hiển thị. | `Controllers/HomeController.cs`<br>*(Trang chủ, SP Bán chạy)* |

---

## 🛒 THÀNH VIÊN 3: CART & TRANSACTION
![Cart](https://img.shields.io/badge/E--Commerce-Orange?style=for-the-badge&logo=shopping-cart) ![Payment](https://img.shields.io/badge/Payment_Logic-Yellow?style=for-the-badge&logo=mastercard)

**🎯 Nhiệm vụ chính:** Xử lý luồng nghiệp vụ cốt lõi - Giỏ hàng, Đặt hàng và Thanh toán.

| 🧠 Thuật toán & Logic | 📂 Source Code Phụ trách |
| :--- | :--- |
| **🛍️ Shopping Cart:**<br>• Quản lý Session Giỏ hàng (In-memory).<br>• Tính tổng tiền Real-time. | `Controllers/CartController.cs`<br>*(Thêm, Sửa, Xóa giỏ hàng)* |
| **💳 Checkout:**<br>• Transaction: Tạo đơn hàng -> Trừ kho (Stock).<br>• Lưu lịch sử giao dịch. | `Controllers/OrderController.cs`<br>*(Thanh toán, Lịch sử đơn)* |

---

## 📊 THÀNH VIÊN 4: ADMIN DASHBOARD & ANALYTICS
![Admin](https://img.shields.io/badge/Admin_Panel-Purple?style=for-the-badge&logo=admin) ![Report](https://img.shields.io/badge/Analytics-Pink?style=for-the-badge&logo=google-analytics)

**🎯 Nhiệm vụ chính:** Quản trị nội dung, Xử lý đơn hàng và Báo cáo thống kê.

| 🧠 Thuật toán & Logic | 📂 Source Code Phụ trách |
| :--- | :--- |
| **🛠️ Product CRUD:**<br>• Upload ảnh Server, xử lý tên file.<br>• Check ràng buộc khóa ngoại (Foreign Key) khi xóa. | `Controllers/ProductController.cs`<br>*(Admin Side: Create/Edit/Delete)* |
| **📈 Analytics:**<br>• **LINQ GroupBy** thống kê doanh thu theo ngày/tháng.<br>• Vẽ biểu đồ báo cáo. | `Controllers/ReportController.cs`<br>*(Thống kê doanh thu)* |
| **🚚 Order Workflow:**<br>• Cập nhật trạng thái đơn (Mới -> Giao -> Xong). | `Controllers/AdminOrderController.cs`<br>*(Quản lý đơn hàng)* |

---
<p align="center">
  <i>Dự án FlowerShop MVC5 - Developed with ❤️ by Team</i>
</p>
