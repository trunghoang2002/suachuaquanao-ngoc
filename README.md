# Sửa chữa quần áo Ngọc

Trang web giới thiệu dịch vụ sửa chữa quần áo Ngọc tại Đà Nẵng. Giao diện hỗ trợ tiếng Việt và tiếng Anh, hiển thị dịch vụ, giờ mở cửa, thông tin liên hệ và đường đi.

## Công nghệ

- HTML, CSS và JavaScript thuần trong `index.html`.
- Tailwind CSS được tải từ CDN.
- Google Fonts dùng cho kiểu chữ.
- Không cần cài Node.js hay chạy bước build.

## Chạy thử

Mở `index.html` trực tiếp trên trình duyệt. Các tài nguyên Tailwind CSS và Google Fonts được tải từ Internet.

## Deploy lên Cloudflare Pages

Kết nối repository GitHub với Cloudflare Pages và đặt cấu hình:

- **Production branch:** `main`
- **Build command:** để trống
- **Build output directory:** `.`
- **Root directory:** để trống (thư mục gốc repository)

Sau khi kết nối, mỗi lần push lên `main` sẽ tự tạo bản deploy production mới. Các branch khác có thể dùng làm bản preview.

## Cập nhật nội dung

Chỉnh sửa `index.html`, sau đó commit và push:

```bash
git add .
git commit -m "Cập nhật nội dung trang web"
git push
```

Cloudflare Pages sẽ tự deploy sau khi nhận thay đổi từ GitHub.
