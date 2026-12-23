# Canteen Order App (Đặt đồ ăn tại chỗ trong canteen)

Thư mục khởi tạo dự án ứng dụng nhỏ nhận đơn đặt hàng tại chỗ trong canteen.

> **Lưu ý về cấu trúc repo:** `itsc-solutions-template` đã có sẵn bộ khung **Next.js 15 (App Router) + TypeScript + Tailwind CSS + shadcn/ui + Supabase** ở thư mục gốc (`src/`, `supabase/`, `docs/`). Trước khi code tính năng chính, đội nên thống nhất triển khai trực tiếp vào `src/` (theo đúng quy ước của template) hay giữ thành app độc lập trong thư mục `canteen-order/`.

## Mục tiêu MVP

- **Khách hàng (`/` hoặc `/?table=XX`):** Quét mã QR tại bàn hoặc đặt tại quầy, xem thực đơn theo danh mục, chọn món/số lượng/ghi chú và gửi đơn không cần đăng nhập.
- **Theo dõi đơn (`/orders/[code]`):** Hiển thị mã đơn, trạng thái realtime (`Chờ xác nhận` → `Đang làm` → `Sẵn sàng` → `Hoàn tất`), tổng tiền và QR chuyển khoản tĩnh (nếu chọn chuyển khoản).
- **Nhân viên quầy/bếp (`/staff`):** Bảng Kanban nhận đơn mới realtime, chuyển trạng thái 1 chạm, bật/tắt món hết hàng.
- **Quản lý (`/admin`):** CRUD danh mục & món ăn, tạo mã QR theo từng bàn, thống kê doanh thu/số đơn trong ngày.

## Lược đồ dữ liệu đề xuất

- `categories`: Danh mục món (Cơm, Mì/Phở, Đồ uống, Ăn vặt...)
- `menu_items`: Thông tin món, giá (VND), ảnh, trạng thái `is_available`
- `orders`: Mã đơn theo ngày (`#001`), số bàn (`table_number`), phương thức/trạng thái thanh toán, trạng thái đơn, tổng tiền
- `order_items`: Chi tiết món đặt (snapshot tên & giá tại thời điểm đặt, số lượng, ghi chú)

## Backlog dự kiến

1. **[Feature] Màn hình chọn món (Menu & Giỏ hàng)** — đang chuẩn bị tạo Issue
2. **[Feature] Trang theo dõi trạng thái đơn hàng**
3. **[Feature] Màn hình quầy/bếp xử lý đơn realtime (`/staff`)**
4. **[Feature] Trang quản lý menu & tạo QR bàn (`/admin`)**
