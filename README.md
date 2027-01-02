# GLOW VIDEO HOST — Trạm Đấu Nối Bất Biến & Cổng Thông Tin Công Khai

> **Developer/agent work entry (2027-01-02):** Read [AGENTS.md](AGENTS.md) and obtain the approved assignment before work. GitHub sandbox is the default; local/heavy tests and release/deploy require separate authorization. Report evidence through the approved project record, not chat alone. Public documentation must remain declassified.


**Vai trò cốt lõi:** Kho mã nguồn công khai (`PUBLIC`) này đóng hai vai trò cho nền tảng **GLOW VIDEO** ([`GLOW-VIDEO-FACTORY`](https://github.com/glow-ecosystem/GLOW-VIDEO-FACTORY) — `PRIVATE`):
1. **Thông Tin Giới Thiệu Công Khai:** Cung cấp thông tin tổng quan về mục tiêu, đối tượng sử dụng và giá trị dịch vụ tại [`GLOW_VIDEO_INTRODUCTION.md`](GLOW_VIDEO_INTRODUCTION.md).
2. **Đường Ống Đấu Nối Trung Gian (`GLOW_VIDEO_HOST_ASSEMBLY_V1`):** Làm trạm lắp ráp và kiểm định chữ ký SHA-256 trên máy chủ Hosting (Node 22–24) để kết nối gói thực thi riêng tư (`private-runtime/`) ra giao diện Web (`/studio*`) và cổng kết nối Trợ lý AI (`/mcp-v2`) với cơ chế xác thực tự chủ **`GLOW Native Auth`** (`OAuth 2.0 + PKCE`).

---

## 1. Nguyên Tắc Tách Biệt Mã Nguồn & Bảo Mật Sở Hữu Trí Tuệ

- **Không chứa mã nguồn hay bí mật công nghệ lõi:** Toàn bộ logic nghiệp vụ, quy trình sản xuất nội bộ và công cụ xử lý media thuộc quyền sở hữu độc quyền của kho riêng tư `GLOW-VIDEO-FACTORY` và chỉ được nạp vào thư mục `private-runtime/` (bị loại trừ bởi `.gitignore`) trên máy chủ triển khai.
- **Kiểm định toàn vẹn Fail-Closed:** `scripts/assembly.mjs` đối chiếu từng byte (`SHA-256`) và định danh commit nguồn trước khi cho phép tiến trình runtime khởi chạy.
- **Tương thích đa nền tảng trong hệ sinh thái GLOW:** Biến môi trường `GLOW_FACTORY_REPOSITORY` (mặc định `glow-ecosystem/GLOW-VIDEO-FACTORY`) cho phép tái sử dụng cơ chế lắp ráp chuẩn hóa này mà không cần sửa cấu trúc host.
- **Ranh giới thẩm quyền bốn mặt phẳng (`DS-P0-2`):**
  - **Public Host (`GLOW-VIDEO-HOST`):** Chỉ là carrier mỏng giữ định danh lắp ráp (`assembly-manifest.json`), kiểm toàn vẹn byte SHA-256 và ingress tối thiểu; **không** chứa/nhận secret nhà cung cấp, trạng thái mission, kết luận QC hay quyền phê duyệt phát hành.
  - **Private Video Gateway (`GLOW-VIDEO-FACTORY`):** Giữ xác thực, quyền thuê bao/tài khoản, trạng thái mission, quy trình `H1–H3/FORK` và điều phối cục bộ.
  - **Domain Factories (Audio / Animation / Hậu Kỳ):** Giữ job, artifact chính thức và QC chuyên môn theo hợp đồng phiên bản.
  - **Factory Control / Con người:** Giữ quyền quyết định phát hành cuối cùng (`F4_HUMAN_RELEASE`).

---

## 2. Cơ Chế Xác Thực Tự Chủ (`GLOW_NATIVE_GRANT`)

- Hỗ trợ đầy đủ luồng chuẩn OAuth 2.0 + PKCE (`S256`) ngay trên tên miền của hệ thống (`/.well-known/oauth-authorization-server`, `/oauth/authorize`, `/oauth/token`) mà không phụ thuộc nhà cung cấp xác thực trả phí bên ngoài.
- Hỗ trợ tùy chọn kết nối OIDC/OAuth doanh nghiệp theo biến môi trường cấu hình.

---

## 3. Lệnh Kiểm Thử, Kiểm Định & Khởi Chạy Trên Máy Chủ Hosting

```bash
npm test       # Chạy bộ kiểm thử lắp ráp & xác thực trên host
npm run build  # Kiểm định Fail-Closed gói private-runtime/ + assembly-manifest.json
npm start      # Kiểm định toàn vẹn SHA-256 trước khi khởi chạy runtime
```

### Biến Môi Trường Chuẩn Trên Máy Chủ Hosting

- `GLOW_GATEWAY_PROFILE=DEMO` (hoặc `PRODUCTION` khi phát hành chính thức).
- `GLOW_AUTH_MODE=oauth`
- `GLOW_OAUTH_AUTHORIZATION_PROFILE=GLOW_NATIVE_GRANT`
- `GLOW_NATIVE_OAUTH_SECRET=<chuoi-bi-mat-toi-thieu-32-ky-tu>`
- `GLOW_CONNECTOR_AT_REST_SECRET=<chuoi-bi-mat-doc-lap-toi-thieu-32-ky-tu>`
- `GLOW_PUBLIC_MCP_URL=https://<ten-mien-hosting>/mcp-v2`
- `GLOW_OAUTH_ALLOWED_CLIENT_IDS=<danh-sach-client-id-duoc-phep>`
- `GLOW_V2_STATE_DIR=/duong/dan/tuyet/doi/ben/ngoai/thu-muc-deploy`
- `GLOW_VIDEO_APPROVED_SOURCE_SHA=<40-ky-tu-commit-sha-nguon>`
- `GLOW_VIDEO_ASSEMBLY_MANIFEST_SHA256=<64-ky-tu-sha256-cua-assembly-manifest>`
- `GLOW_FACTORY_REPOSITORY=glow-ecosystem/GLOW-VIDEO-FACTORY`
