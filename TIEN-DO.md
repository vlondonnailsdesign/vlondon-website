# Tiến độ chuyển website khỏi Wix

## Đã xong (9/12/2026)
- Web mới chạy trên GitHub Pages với tên miền vlondonnailsdesign.co.uk (A records → 185.199.108–111.153, CNAME www → vlondonnailsdesign.github.io).
- Đã bật Enforce HTTPS. Đã xóa CNAME `app` (Adalo cũ).
- Đã tắt gia hạn gói Wix Premium Core (hết hạn 1/1/2027).
- Bản ghi email Google (MX, TXT spf, google-site-verification) trên Wix: giữ nguyên, không đổi.

## Còn phải làm: trước 2/2/2027 (ngày Wix gia hạn Domain + Business Email)
Quyết định (9/12/2026): **giữ Google Workspace**, chuyển sang trả tiền trực tiếp cho Google (khoảng £7/tháng), không qua Wix.
1. Kiểm tra giá Wix đang thu cho Business Email và quyền đăng nhập admin.google.com.
2. Chuyển gói Google Workspace từ Wix sang Google trực tiếp, giữ nguyên hộp thư và toàn bộ email cũ (Wix Business Email chính là Google Workspace). Vẫn lưu email cũ dự phòng trước khi chuyển.
3. Chuyển tên miền .co.uk khỏi Wix (đổi IPS tag sang nhà đăng ký mới). Chép lại đủ bản ghi DNS: A, CNAME www, MX Google, TXT spf + google-site-verification.
4. Sau khi email và tên miền chạy ổn: tắt gia hạn Domain và Business Email trên Wix.

## Hằng năm
- Cập nhật danh sách BANK_HOLIDAYS và giờ Giáng sinh (SPECIAL) trong index.html.
