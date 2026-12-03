# THIẾT KẾ MÔ HÌNH MẠNG BẢO MẬT DOCKER COMPOSE

## 1. Cách cô lập mạng & bảo vệ Database/Microservices
- Tạo mạng riêng `app-network` (`driver: bridge`).
- Chỉ duy nhất service `gateway` (Nginx) khai báo `ports: - "80:80"` để tiếp nhận lưu lượng từ Internet.
- `user-service`, `order-service` và `db` **không khai báo `ports`** ra ngoài Host, nên hoàn toàn vô hình trước các cuộc quét cổng từ bên ngoài.

## 2. Cơ chế Docker Embedded DNS
- Khi các container cùng nằm trong custom bridge network `app-network`, Docker tích hợp sẵn máy chủ DNS nội bộ tại `127.0.0.11`.
- Nginx trong container `gateway` có thể gọi trực tiếp `proxy_pass http://user-service:8080;` hoặc `http://order-service:8080;`. Docker DNS tự động phân giải tên service thành địa chỉ IP nội bộ tương ứng mà không cần gán IP tĩnh.
