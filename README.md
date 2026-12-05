# SecondSight — Phiên bản Web (PWA)

Phiên bản Web biên dịch trực tiếp từ mã nguồn ứng dụng di động [the_second_sight_mobile_app](https://github.com/gniltommy-glitch/the_second_sight_mobile_app), giữ nguyên 100% giao diện, tính năng, phông chữ tiếng Việt (`Be Vietnam Pro`), dẫn đường OpenStreetMap / GraphHopper, giọng nói Aurelia, Touch Explorer, chế độ mô phỏng và cầu nối Caregiver.

## Cách mở và sử dụng như app thật

### 1. Mở trực tiếp trên GitHub Pages (khuyên dùng — có HTTPS để bật GPS, Mic, Camera QR)
1. Vào **Settings → Pages** của repo này trên GitHub.
2. Ở mục **Build and deployment → Source**, chọn **GitHub Actions**.
3. Sau ~30 giây, mở link:
   `https://gniltommy-glitch.github.io/the-second-sight/`
4. Trên điện thoại (Safari iOS / Chrome Android), chọn **Thêm vào màn hình chính (Add to Home Screen)** để chạy toàn màn hình như app thật.

### 2. Chạy cục bộ trên máy tính
```bash
python3 -m http.server 8080
# Mở trình duyệt tại http://127.0.0.1:8080
```
