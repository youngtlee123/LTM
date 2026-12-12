# Hướng dẫn phát triển (development)

File này ghi cách cài đặt và chạy dự án trên máy của từng thành viên. Khi nhóm chốt công nghệ, hãy điền các lệnh thật vào các mục bên dưới.

## Yêu cầu

- Git
- _Ngôn ngữ / runtime (ví dụ: JDK 21, Python 3.12, Node.js 22)_

## Cấu hình

```bash
cp .env.example .env   # rồi sửa giá trị trong .env cho máy của bạn
```

File `.env` chứa cấu hình riêng (cổng, mật khẩu...), **không bao giờ commit** (đã có trong `.gitignore`).

## Chạy server

```bash
# ví dụ, thay bằng lệnh thật
cd server
# ...
```

## Chạy client

```bash
# ví dụ, thay bằng lệnh thật
cd client
# ...
```

## Chạy test

```bash
# ví dụ, thay bằng lệnh thật
```

Lệnh test ở đây cũng phải là lệnh mà CI (`.github/workflows/ci.yml`) chạy, để test trên máy và trên GitHub giống nhau.
