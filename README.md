# Kiki Map — Màn hình Bản đồ Vector 2.5D Gắn Xe trên JC2432W328N

Dự án màn hình dẫn đường phụ gắn xe máy / mô-tô / xe đạp chống nắng mưa, sử dụng bo mạch **Guition JC2432W328N (ESP32-WROOM-32, ST7789 240×320, Non-Touch)** nguyên bản kết nối **Bluetooth Low Energy (BLE)** với ứng dụng **Flutter (Android & iOS)**.

## Điểm nổi bật Kiến trúc

- **Bo mạch zin 100% (`JC2432W328N`)**: Không cảm ứng (không sợ loạn cảm ứng khi đi mưa), không thẻ nhớ MicroSD (không sợ hỏng thẻ khi tắt chìa khóa xe ngắt điện đột ngột), cấp nguồn trực tiếp USB-C 5V sau ổ khóa xe.
- **ESP-IDF Thuần + NimBLE (Tắt hoàn toàn Wi-Fi)**: Giải phóng `>260 KB SRAM` và `>3.5 MB Flash` trên chip không PSRAM.
- **Engine Đồ họa Bản đồ Vector 2.5D (25–30 FPS)**:
  - Chiếu phối cảnh nghiêng 2.5D bằng toán học Fixed-Point + Double Strip DMA (`SPI2_HOST` 40–55 MHz).
  - Hiển thị **Tiếng Việt có dấu (UTF-8)** in đậm có viền Halo chống lóa nắng.
  - Tự động **Auto-Zoom** theo tốc độ/ngã rẽ (kèm nút `BOOT` đổi nhanh) và tự chuyển **Ngày / Đêm** qua cảm biến ánh sáng `LDR (GPIO 34)` + `LEDC PWM (GPIO 27)`.
- **Ứng dụng Flutter Đa nền tảng (Android & iOS)**:
  - Chạy ngầm khi khóa màn hình điện thoại cất trong túi/cốp.
  - Dữ liệu bản đồ & tìm đường miễn phí từ **OpenStreetMap / OSRM**, hỗ trợ nhận trực tiếp link **"Chia sẻ địa điểm từ Google Maps"**.
  - Tiền tải hành lang bản đồ dọc tuyến đường chống mất sóng 4G, báo **Tên người gọi đến**, **% Pin điện thoại** và lưu nhật ký hành trình.

## Tài liệu Dự án

- [Nghiên cứu Phần cứng & Các Phương án Bản đồ JC2432W328](docs/nghien_cuu_san_pham_map_jc2432w328.md)
- [Đặc tả Kỹ thuật & Kiến trúc Sản phẩm (25 Quyết định Thiết kế)](docs/dac_ta_ky_thuat_san_pham_kiki_map.md)

## Cấu trúc Thư mục

- `docs/` — Tài liệu nghiên cứu phần cứng và đặc tả kiến trúc hệ thống.
- `firmware/` — Mã nguồn ESP-IDF thuần cho bo mạch `JC2432W328N`.
- `mobile_app/` — Ứng dụng Flutter điều khiển & truyền dữ liệu BLE cho Android và iOS.
- `tools/` — Công cụ chuyển đổi font chữ Tiếng Việt UTF-8 và icon.
