# Bài 1: Vận dụng cơ bản - "Giao tiếp giữa 2 người khổng lồ"

## 1. Cấu hình Docker Compose & Khởi chạy hệ thống
Dịch vụ `grafana` đã được cấu hình trong `docker-compose.yml` với:
- Image Grafana chuẩn, mở cổng `3000:3000`.
- Biến môi trường tài khoản mặc định (`admin` / `admin`).
- Volume lưu trữ dữ liệu bền vững (`grafana-storage`).
- `depends_on` dịch vụ `prometheus` và dùng chung mạng Docker (`network`) với `prometheus`.

Khởi chạy hệ thống bằng lệnh:
```bash
docker compose up -d
