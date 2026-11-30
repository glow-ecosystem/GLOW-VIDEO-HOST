# GLOW VIDEO — Hướng Dẫn Kết Nối Dịch Vụ

## 1. Điểm Cuối Kết Nối Công Khai

Khi triển khai `GLOW-VIDEO-HOST` trên tên miền HTTPS của bạn:

1. **Kết nối Trợ lý AI (`ChatGPT` / `Gemini` / `MCP Clients`):**
   - **MCP Endpoint:** `https://<ten-mien-hosting>/mcp-v2`
   - **Metadata tài nguyên bảo vệ:** `https://<ten-mien-hosting>/.well-known/oauth-protected-resource`
   - **Cổng OAuth 2.0 + PKCE (`S256`):**
     - `/.well-known/oauth-authorization-server`
     - `/oauth/authorize`
     - `/oauth/token`
2. **Giao diện Web Studio & Thông tin Công khai:**
   - **Trang giới thiệu công khai:** `GET /about`
   - **Giao diện làm việc Web:** `GET /studio` (yêu cầu đăng nhập tài khoản hợp lệ)

---

## 2. Nguyên Tắc Phân Quyền & Cách Ly Dữ Liệu

1. **Giới thiệu công khai:** Các truy vấn giới thiệu chỉ trả về thông tin kinh doanh tổng quan đã được công khai (`GLOW_VIDEO_INTRODUCTION.md`), không tiết lộ quy trình vận hành, công cụ hay cấu trúc kỹ thuật nội bộ.
2. **Phân quyền theo tài khoản (`OAuth 2.0 + PKCE`):** Tài khoản người dùng thông thường được cấp phạm vi cơ bản (`video.run`); các quyền điều phối nâng cao chỉ được cấp cho tài khoản đủ thẩm quyền theo chính sách bảo mật của hệ thống.
3. **Cách ly dữ liệu từng tài khoản (`Multi-Tenant Isolation`):** Dữ liệu dự án và tệp kết quả được gắn chặt với định danh tài khoản sở hữu; hệ thống chặn mọi yêu cầu truy cập chéo giữa các tài khoản khác nhau.

---

## 3. Quy Trình Triển Khai Gói Runtime Trên Hosting

1. Chuẩn bị gói `private-runtime/` và tệp `assembly-manifest.json` đã đóng dấu từ kho triển khai nội bộ.
2. Nạp vào thư mục triển khai trên máy chủ Hosting.
3. Cập nhật 2 biến môi trường nhận diện:
   - `GLOW_VIDEO_APPROVED_SOURCE_SHA`
   - `GLOW_VIDEO_ASSEMBLY_MANIFEST_SHA256`
4. Chạy `npm run build` để `scripts/assembly.mjs --verify` xác thực toàn vẹn SHA-256.
5. Chạy `npm start` để khởi động dịch vụ.
