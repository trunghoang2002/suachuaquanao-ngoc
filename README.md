# Sửa chữa quần áo Ngọc

Trang web giới thiệu dịch vụ sửa chữa quần áo Ngọc tại Đà Nẵng. Giao diện hỗ trợ tiếng Việt và tiếng Anh, hiển thị dịch vụ, giờ mở cửa, thông tin liên hệ và đường đi.

## Cấu trúc thư mục

```text
.
├── public/
│   └── index.html
├── wrangler.jsonc
└── README.md
```

## Công nghệ

- HTML, CSS và JavaScript thuần trong `public/index.html`.
- Tailwind CSS được tải từ CDN.
- Google Fonts dùng cho kiểu chữ.
- Không cần cài Node.js hay chạy bước build.

## Chạy thử

Mở `public/index.html` trực tiếp trên trình duyệt. Các tài nguyên Tailwind CSS và Google Fonts được tải từ Internet.

## Deploy lên Cloudflare

Repository có thể deploy theo một trong hai cách sau. Chọn đúng phần tương ứng với loại project đã tạo trong Cloudflare.

### Cloudflare Pages

Kết nối repository GitHub với Cloudflare Pages và đặt cấu hình:

- **Production branch:** `main`
- **Build command:** để trống
- **Build output directory:** `public`
- **Root directory:** để trống (thư mục gốc repository)

Mỗi lần push lên `main` sẽ tự tạo bản deploy production mới. Các branch khác có thể dùng làm bản preview.

### Cloudflare Workers Builds

File `wrangler.jsonc` cấu hình Worker tên `suachuaquanao-ngoc` và thư mục static assets là `./public`. Khi kết nối repository ở Workers Builds, dùng:

- **Production branch:** `main`
- **Build command:** để trống
- **Deploy command:** `npx wrangler deploy`
- **Preview command:** `npx wrangler preview`
- **Root directory:** để trống

Mỗi lần push lên `main` sẽ deploy Worker; push lên branch khác sẽ tạo preview nếu bật Preview builds.

## Cập nhật nội dung

Chỉnh sửa `public/index.html`, sau đó commit và push:

```bash
git add .
git commit -m "Cập nhật nội dung trang web"
git push
```

Cloudflare sẽ tự deploy sau khi nhận thay đổi từ GitHub theo loại project đã kết nối.
