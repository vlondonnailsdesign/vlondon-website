# VLondon Nails Design – website

Website một trang cho tiệm VLondon Nails Design (2 East Walk, Harlow, CM20 1JH).
Chạy miễn phí trên GitHub Pages, không cần máy chủ hay cơ sở dữ liệu.

## Các file
- `index.html`: toàn bộ trang web (nội dung, giao diện, bảng giá, giờ mở cửa)
- `images/`: ảnh móng (`nails-01.webp` …, tỉ lệ 4:5) và logo
- `fonts/`: font Fraunces và Hanken Grotesk (tải về lưu cùng web, không gọi Google Fonts)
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

## Thiết kế (bản 10/12/2026)
- Ảnh móng được cắt theo hình đầu ngón tay (CSS `border-radius`), ba ngón so le ở đầu trang.
- Màu: trắng ngọc `#f7f4f8`, tím mận `#35203d`, vàng logo. Giao diện Giáng sinh đổi sang xanh thông và đỏ qua biến màu `--deep`, `--accent`.
- Thanh Call/Directions trên điện thoại chỉ hiện sau khi cuộn qua hai nút ở đầu trang.
- Thêm/bớt ảnh: sửa danh sách `<button class="g">` trong `index.html` (từ ảnh thứ 13 trở đi có thêm class `more`).
