# TeeStudio — Nền tảng Thương mại Điện tử & Thiết kế Áo Theo Yêu Cầu

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?logo=node.js&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8%2F9-4479A1?logo=mysql&logoColor=white)
![Ant Design](https://img.shields.io/badge/Ant%20Design-6-0170FE?logo=antdesign&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

> **Đồ án tốt nghiệp** — Nền tảng thương mại điện tử thời trang tích hợp công cụ tự thiết kế áo trực tuyến (Custom Design Studio) và hệ thống quản trị vận hành, sản xuất, tồn kho cho cả khách lẻ (B2C) và đơn đồng phục số lượng lớn (B2B).

---

## Mục lục

- [Giới thiệu dự án](#giới-thiệu-dự-án)
- [Vai trò trong dự án](#vai-trò-trong-dự-án)
- [Tính năng chính](#tính-năng-chính)
- [Công nghệ sử dụng](#công-nghệ-sử-dụng)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Hình ảnh giao diện](#hình-ảnh-giao-diện)
- [Hướng dẫn cài đặt & Chạy local](#hướng-dẫn-cài-đặt--chạy-local)
- [Liên hệ](#liên-hệ)

---

## Giới thiệu dự án

**TeeStudio** giải quyết trọn vẹn quy trình từ lúc khách hàng tự sáng tạo mẫu áo đến khi xưởng kiểm duyệt, sản xuất, quản lý tồn kho và giao hàng:

- **Khách hàng lẻ (B2C):** Mua sản phẩm có sẵn hoặc tự thiết kế áo trực tiếp trên trình duyệt (chọn phôi áo, màu sắc, thêm chữ, sticker, tải ảnh cá nhân) với giá được tính động theo vị trí in và phương pháp in.
- **Khách hàng đặt số lượng lớn / Đồng phục (B2B):** Áp dụng chính sách chiết khấu bậc thang tự động theo số lượng (`BulkPricing`), hỗ trợ theo dõi tiến độ duyệt mẫu và sản xuất theo từng công đoạn.
- **Hệ thống Quản trị & Vận hành (Admin Portal):** Quản lý tập trung toàn bộ vòng đời đơn hàng, kiểm duyệt file thiết kế, điều phối xưởng sản xuất, xuất/nhập kho theo biến thể SKU, đối soát thanh toán và thống kê doanh thu.

---

## Vai trò trong dự án

- **Quy mô nhóm:** 2 thành viên.
- **Phạm vi phụ trách (Nguyễn Thanh Hiếu — Fullstack Admin & Operations):**
  - Thiết kế và xây dựng toàn bộ **Hệ thống Quản trị (Admin Portal)** cả Frontend (Next.js + Ant Design) lẫn Backend RESTful API (Node.js/Express + MySQL).
  - Xây dựng cơ chế xác thực & phân quyền theo vai trò (**RBAC**: `ADMIN`, `WAREHOUSE`, `PRODUCTION`, `CUSTOMER`) với JWT Access/Refresh Token.
  - Phát triển đầy đủ các phân hệ nghiệp vụ lõi: quản lý sản phẩm/biến thể, duyệt thiết kế, quản lý đơn hàng & thanh toán, điều phối sản xuất, quản lý tồn kho & nhà cung cấp, cấu hình giá in/khuyến mãi, xuất báo cáo Excel và thống kê tích hợp AI.
- **Thành viên còn lại:** Xây dựng giao diện và luồng nghiệp vụ phía Khách hàng (Storefront, trình thiết kế áo trực tuyến 2D, giỏ hàng và đặt hàng).

---

## Tính năng chính

### 1. Phân hệ Quản trị & Vận hành (Admin Portal — Trọng tâm)

- **Dashboard & Thống kê kinh doanh:**
  - Tổng quan doanh thu, số lượng đơn hàng, tỷ lệ hoàn thành và top sản phẩm theo khoảng thời gian.
  - Xuất báo cáo thống kê và danh sách thanh toán ra tệp **Excel (`.xlsx`)** bằng `ExcelJS`.
  - Tích hợp **Google Gemini API** hỗ trợ tóm tắt và phân tích xu hướng dữ liệu kinh doanh.
- **Quản lý Đơn hàng & Thanh toán:**
  - Theo dõi, lọc và cập nhật trạng thái đơn hàng kèm lịch sử thay đổi (`OrderHistory`) có ghi nhận người thao tác.
  - Quản lý đối soát thanh toán (COD, VNPay, MoMo) và background job tự động hủy các đơn chưa thanh toán quá hạn.
- **Kiểm duyệt Thiết kế & Quản lý Sản xuất:**
  - Xem trước bản thiết kế tùy chỉnh của khách, tải file in mặt trước/sau, duyệt hoặc gửi ghi chú yêu cầu chỉnh sửa.
  - Theo dõi và cập nhật tiến độ sản xuất (`OrderProduction`) theo từng hạng mục đơn hàng cho bộ phận xưởng (`PRODUCTION`).
- **Quản lý Sản phẩm, Phôi áo & Biến thể:**
  - CRUD danh mục, sản phẩm, phôi áo, kho sticker và các biến thể theo màu sắc/kích cỡ (`ProductVariant`).
  - Upload và quản lý hình ảnh sản phẩm trực tiếp qua **Cloudinary**.
- **Quản lý Kho hàng & Nhà cung cấp:**
  - Theo dõi tồn kho theo từng biến thể (mẫu mã, màu sắc, size), cảnh báo sắp hết hàng.
  - Ghi nhận lịch sử giao dịch nhập/xuất/điều chỉnh kho (`InventoryTransaction`) gắn với nhà cung cấp (`Supplier`) hoặc đơn hàng.
- **Cấu hình Giá in, Chiết khấu & Khuyến mãi:**
  - Cấu hình bảng giá theo phương pháp in (`PrintMethod`), vị trí in (`PrintPosition`) và mức chiết khấu sỉ theo số lượng (`BulkPricing`).
  - Tạo và quản lý mã giảm giá (`Promotion`) theo điều kiện áp dụng và giới hạn lượt sử dụng.
- **Quản lý Tài khoản & Phân quyền (RBAC):**
  - Quản lý người dùng, khóa/mở tài khoản và phân quyền truy cập màn hình/API theo vai trò (`ADMIN`, `WAREHOUSE`, `PRODUCTION`, `CUSTOMER`).

### 2. Phân hệ Khách hàng (Storefront & Design Studio)

- **Trình thiết kế áo 2D trực tuyến:** Chọn phôi áo (áo thun, hoodie, polo...), đổi màu nền, thêm chữ, sticker, tải ảnh cá nhân (hỗ trợ tách nền trực tiếp trên trình duyệt), căn chỉnh trong vùng in an toàn với `React Konva`.
- **Trợ lý AI thiết kế:** Gợi ý câu chữ và bố cục thiết kế bằng Google Gemini API.
- **Tính giá tự động:** Tự cập nhật đơn giá theo số lượng vị trí in, phương pháp in và chiết khấu mua sỉ.
- **Mua sắm & Thanh toán:** Giỏ hàng, quản lý sổ địa chỉ, áp dụng mã giảm giá và thanh toán qua COD, VNPay Sandbox hoặc MoMo Sandbox.

---

## Công nghệ sử dụng

| Nhóm | Công nghệ |
|---|---|
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Ant Design 6, TanStack Query v5, Zustand, Axios, React Hook Form, React Konva |
| **Backend** | Node.js, Express 5, MySQL (`mysql2`), JWT (Access & Refresh Token), Bcryptjs, Multer, Helmet, Express Rate Limit, Morgan |
| **Database** | MySQL 8/9 (InnoDB, thiết kế chuẩn hóa với Foreign Key, Index và Migration scripts) |
| **Tích hợp & Tiện ích** | Cloudinary (lưu trữ ảnh), VNPay & MoMo Sandbox (thanh toán), Google Gemini API (AI), Nodemailer (gửi email xác thực/khôi phục mật khẩu), ExcelJS (xuất báo cáo) |

---

## Cấu trúc thư mục

```text
TeeStudio-project/
├── backend/
│   ├── src/
│   │   ├── config/          # Cấu hình môi trường, Cloudinary, Mailer
│   │   ├── database/        # Kết nối MySQL pool & SQL migrations
│   │   ├── middlewares/     # Xác thực JWT, phân quyền RBAC, xử lý lỗi, upload
│   │   ├── modules/         # Kiến trúc modular theo nghiệp vụ
│   │   │   ├── ai-design/
│   │   │   ├── auth/
│   │   │   ├── cart/
│   │   │   ├── categories/
│   │   │   ├── dashboard/
│   │   │   ├── designs/
│   │   │   ├── inventory/
│   │   │   ├── orders/
│   │   │   ├── payments/
│   │   │   ├── pricing/
│   │   │   ├── products/
│   │   │   ├── promotions/
│   │   │   ├── reports/
│   │   │   ├── statistics/
│   │   │   ├── stickers/
│   │   │   ├── uploads/
│   │   │   └── users/
│   │   ├── app.js
│   │   └── server.js
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── admin/       # Giao diện Admin (đơn hàng, kho, sản xuất, thiết kế, thống kê...)
│   │   │   ├── (auth)/      # Đăng nhập, đăng ký, quên mật khẩu
│   │   │   ├── design-studio/ # Trình thiết kế áo 2D
│   │   │   ├── cart/        # Giỏ hàng
│   │   │   ├── checkout/    # Thanh toán
│   │   │   └── ...
│   │   ├── components/
│   │   ├── services/        # Tầng gọi API (Axios)
│   │   └── store/           # Quản lý state (Zustand)
│   └── package.json
└── README.md
```

---

## Hướng dẫn cài đặt & Chạy local

### Yêu cầu môi trường

- **Node.js** >= 20.x
- **MySQL** >= 8.0
- Tài khoản (tùy chọn để test đầy đủ tính năng): Cloudinary, Gmail App Password, Google Gemini API Key, VNPay/MoMo Sandbox.

### Bước 1: Clone repository

```bash
git clone https://github.com/NguyenThanhHieu0885/teestudio-ecommerce-v1.git
cd teestudio-ecommerce-v1
```

### Bước 2: Khởi tạo cơ sở dữ liệu

1. Tạo database mới trong MySQL với tên `teestudio` (charset `utf8mb4_unicode_ci`).
2. Import file schema CSDL vào database vừa tạo (và chạy các file migration trong `backend/src/database/migrations/` nếu cần).

### Bước 3: Cài đặt và chạy Backend

```bash
cd backend
npm install
```

Tạo file `.env` từ mẫu `.env.example` và điền thông tin kết nối MySQL, JWT secret cũng như các khóa dịch vụ:

```bash
cp .env.example .env
```

Các biến môi trường tối thiểu cần cấu hình trong `backend/.env`:

```env
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:3000

DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=teestudio

JWT_ACCESS_SECRET=your_access_secret_key
JWT_REFRESH_SECRET=your_refresh_secret_key
```

Khởi chạy server backend (mặc định tại `http://localhost:5000`):

```bash
npm run dev
```

### Bước 4: Cài đặt và chạy Frontend

Mở terminal mới tại thư mục gốc dự án:

```bash
cd frontend
npm install
```

Tạo file `frontend/.env.local` với nội dung:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

Khởi chạy ứng dụng frontend (mặc định tại `http://localhost:3000`):

```bash
npm run dev
```

---

## Liên hệ

- **Email:** `thanhhieu2004s@gmail.com`