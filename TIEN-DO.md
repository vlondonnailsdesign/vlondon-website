# Tiến độ chuyển website khỏi Wix

## Đã xong (9/12/2026)
- Web mới chạy trên GitHub Pages với tên miền vlondonnailsdesign.co.uk (A records → 185.199.108–111.153, CNAME www → vlondonnailsdesign.github.io).
- Đã bật Enforce HTTPS. Đã xóa CNAME `app` (Adalo cũ).
- Đã tắt gia hạn gói Wix Premium Core (hết hạn 1/1/2027).
- Bản ghi email Google (MX, TXT spf, google-site-verification) trên Wix: giữ nguyên, không đổi.

## Còn phải làm: trước 2/2/2027 (ngày Wix gia hạn Domain + Business Email)
1. Lưu toàn bộ email cũ của info@vlondonnailsdesign.co.uk (Wix Business Email = Google Workspace).
2. Cài email mới (khuyên dùng: Cloudflare Email Routing → Gmail, miễn phí; hoặc Zoho Mail ~£1/tháng).
3. Chuyển tên miền .co.uk khỏi Wix (đổi IPS tag sang nhà đăng ký mới). Nhớ chép lại các bản ghi DNS ở trên.
4. Sau khi email và tên miền chạy ổn: tắt gia hạn Domain và Business Email trên Wix.

## Hằng năm
- Cập nhật danh sách BANK_HOLIDAYS và giờ Giáng sinh (SPECIAL) trong index.html.
