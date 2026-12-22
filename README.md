# Tươi kế toán — Landing page

Trang giới thiệu dịch vụ kế toán thuế và sổ sách cho doanh nghiệp nhỏ. Trang tĩnh, một file HTML, không cần build.

## Cấu trúc
- `public/index.html` — trang web (đây là thư mục được đưa lên mạng).
- `design/DESIGN.md` — quy tắc thiết kế (màu, chữ, bo góc, thành phần).
- `design/PRODUCT.md` — chiến lược sản phẩm, khách hàng, giọng văn.

## Deploy lên Cloudflare Pages
1. Vào Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git.
2. Chọn repo này.
3. Framework preset: `None`. Build command: để trống. Build output directory: `public`.
4. Bấm Save and Deploy.

## Việc cần điền sau
- Giá từng dịch vụ (hiện ghi "Liên hệ Zalo") trong `public/index.html`.
