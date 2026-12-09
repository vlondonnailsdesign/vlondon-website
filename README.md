# VLondon Nails Design – website

Website một trang cho tiệm VLondon Nails Design (2 East Walk, Harlow, CM20 1JH).
Chạy miễn phí trên GitHub Pages, không cần máy chủ hay cơ sở dữ liệu.

## Các file
- `index.html`: toàn bộ trang web (nội dung, giao diện, bảng giá, giờ mở cửa)
- `images/`: ảnh móng (`nails-01.webp` … ) và logo
- `brand/`: logo gốc dạng PNG để dùng cho việc khác (mạng xã hội, in ấn nhỏ)

## Những chỗ hay cần sửa (trong `index.html`)
- **Giao diện Giáng sinh:** tìm dòng `var CHRISTMAS = "auto";`
  - `"auto"`: tự bật từ 1/12 đến 6/1 (giờ UK)
  - `"on"`: luôn bật
  - `"off"`: luôn tắt
  - Xem thử: thêm `?christmas=on` hoặc `?christmas=off` vào cuối địa chỉ web.
- **Giờ mở cửa Giáng sinh:** danh sách `SPECIAL` (mỗi dòng: ngày, tên hiển thị, giờ mở–đóng; `null` = đóng cửa).
- **Bank holidays:** danh sách `BANK_HOLIDAYS`, cập nhật mỗi năm.
- **Giờ mở cửa thường:** biến `HOURS` và khung "Opening hours" trong HTML.
- **Bảng giá:** phần `<section id="prices">`.

## SEO
- `index.html` có title, meta description, canonical, Open Graph (ảnh chia sẻ `images/share.jpg`) và dữ liệu cấu trúc `NailSalon` (JSON-LD: địa chỉ, giờ mở cửa, điện thoại, mạng xã hội). **Đổi giờ hay giá thì sửa cả phần JSON-LD.**
- `robots.txt`, `sitemap.xml` (sửa `lastmod` khi cập nhật nội dung lớn).
- `404.html` chuyển các đường dẫn cũ của Wix về trang chủ.
- Favicon: `favicon.ico`, `favicon.png`, `apple-touch-icon.png`.
