# Tiến độ chuyển website khỏi Wix

## Đã xong (9/12/2026)
- Web mới chạy trên GitHub Pages, tên miền chính www.vlondonnailsdesign.co.uk (bản không www tự chuyển sang www, giống Wix cũ, để tránh lỗi chuyển hướng vòng lặp do trình duyệt nhớ lệnh chuyển của Wix) (A records → 185.199.108–111.153, CNAME www → vlondonnailsdesign.github.io).
- Đã bật Enforce HTTPS. Đã xóa CNAME `app` (Adalo cũ).
- Đã tắt gia hạn gói Wix Premium Core (hết hạn 1/1/2027).
- Bản ghi email Google (MX, TXT spf, google-site-verification) trên Wix: giữ nguyên, không đổi.

## Quyết định cuối (9/12/2026): giữ Domain và Business Email ở Wix
- Business Email (Google Workspace qua Wix): £80/năm, bằng hoặc rẻ hơn trả thẳng cho Google, nên giữ nguyên.
- Domain vlondonnailsdesign.co.uk: £17.40/năm, giữ ở Wix để email không bị ảnh hưởng.
- **Không tắt** gia hạn 2 khoản này (cả hai gia hạn ngày 2/2 hằng năm).
- Tổng chi phí mỗi năm: khoảng £97.40 (website £0 trên GitHub Pages).
- DNS vẫn quản lý trên Wix: Domains → vlondonnailsdesign.co.uk → Manage DNS Records.

## Hằng năm
- Cập nhật danh sách BANK_HOLIDAYS và giờ Giáng sinh (SPECIAL) trong index.html.
