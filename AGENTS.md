---
description: Quy tắc bắt buộc và 25 yêu cầu sản phẩm đã chốt cho dự án Kiki Smart Map trên Guition JC2432W328N. Luôn áp dụng trong mọi phiên làm việc.
---

# AGENTS.md — Quy Tắc Bắt Buộc & Yêu Cầu Cốt Lõi Dự Án `kiki_smart_map`

> **CHỈ THỊ BẮT BUỘC CHO AI AGENT:**
> Mọi phiên làm việc trong repository này **PHẢI** tuân thủ tuyệt đối 25 quyết định thiết kế dưới đây của chủ dự án. Trước khi viết hoặc sửa kiến trúc lớn ở `firmware/` hoặc `mobile_app/`, hãy đối chiếu tài liệu chi tiết tại `docs/dac_ta_ky_thuat_san_pham_kiki_map.md`. **Tuyệt đối không** tự ý thêm linh kiện, bật Wi-Fi, dùng Arduino framework, hay cấu hình nhầm sang mạch CYD Sunton truyền thống.

---

## 1. Phần Cứng Cố Định: Guition `JC2432W328N` (Zin 100%)

1. **Đúng biến thể mạch**: **Guition `JC2432W328N` — Bản KHÔNG CẢM ỨNG (Non-Touch)**, chip `ESP32-WROOM-32` (Dual-core 240 MHz, 4 MB Flash, 520 KB SRAM, **KHÔNG CÓ PSRAM**).
   - *Cấm*: Không viết/nhúng driver cảm ứng (`CST820` hay `XPT2046`), không dùng cấu hình `ILI9341` của mạch CYD đời cũ.
2. **Không hàn/gắn thêm bất kỳ linh kiện rời nào**:
   - **KHÔNG** module GPS rời, **KHÔNG** la bàn rời, **KHÔNG** hàn thêm nút bấm ngoài.
   - Chỉ sử dụng duy nhất nút **`BOOT (GPIO 0)`** có sẵn trên mạch (bấm để chuyển nhanh các mức Zoom: `Auto → Gần → Vừa → Xa`).
3. **KHÔNG dùng thẻ nhớ MicroSD**:
   - Khe thẻ SD để trống hoàn toàn. 100% dữ liệu bản đồ và dẫn đường truyền trực tiếp từ điện thoại qua BLE vào SRAM (đảm bảo tắt chìa khóa xe ngắt điện đột ngột không bao giờ lỗi thẻ nhớ).
4. **Nguồn điện vận hành**:
   - Cấp nguồn **USB-C 5V trực tiếp sau ổ khóa điện xe máy / mô-tô / xe đạp** (không dùng pin LiPo). Bật khóa xe là màn hình lên ngay và tự kết nối BLE trong ~2 giây; tắt khóa xe là tắt hẳn.
5. **Tắt hoàn toàn Đèn RGB LED & Loa trên mạch**:
   - Đèn RGB LED trên mạch là **Active-LOW**: Bắt buộc cấu hình `GPIO 4`, `GPIO 16`, `GPIO 17` là Output và xuất mức **`HIGH (1)`** ngay đầu `app_main()` để tắt hẳn 100%.
   - Không phát âm thanh trên mạch: Giữ `GPIO 26` ở mức `LOW (0)` / tắt DAC.

### Sơ đồ Chân Chuẩn `JC2432W328N` (ESP-IDF)
- **Màn hình ST7789 (`240 × 320`, `SPI2_HOST` / HSPI DMA 40–55 MHz)**:
  - `MOSI = GPIO 13`, `SCLK = GPIO 14`, `CS = GPIO 15`, `DC = GPIO 2`, `RST = -1`, `MISO = -1`.
  - Lưu ý kiểm tra thứ tự màu `BGR` / `RGB` và `invert_color` của panel `ST7789` trên Guition.
- **Đèn nền PWM (Backlight)**: `GPIO 27` (`LEDC` PWM làm mờ tự động).
- **Cảm biến ánh sáng môi trường (LDR)**: `GPIO 34` (`ADC1_CHANNEL_6`, Input-only).
- **Nút bấm vật lý duy nhất**: `GPIO 0` (`BOOT`, Active-LOW, Pull-up).
- **RGB LED (Phải tắt = kéo HIGH)**: `Red = GPIO 4`, `Green = GPIO 16`, `Blue = GPIO 17`.
- **Audio Amp (Phải tắt)**: `GPIO 26`.

---

## 2. Công Nghệ, Bộ Nhớ & Kiến Trúc Firmware (`firmware/`)

6. **Toolchain bắt buộc**: **ESP-IDF thuần (C/C++)** — **KHÔNG** dùng Arduino IDE hay Arduino core.
7. **Nạp phần mềm qua cáp USB-C**:
   - Không làm OTA không dây. **Tắt hoàn toàn Wi-Fi & TCP/IP stack** (`CONFIG_ESP_WIFI_ENABLED=n`) để tiết kiệm tối đa Flash (dùng Single App Partition `~3.5 MB`) và giải phóng `>260 KB Free SRAM`.
8. **Bluetooth Low Energy (NimBLE)**:
   - Bắt buộc dùng **Apache NimBLE** (`CONFIG_BT_NIMBLE_ENABLED=y`, tắt Bluedroid).
   - Hỗ trợ kết nối ổn định với cả **Android** và **iPhone (iOS)** (`ATT_MTU = 247` tương thích chuẩn cả hai hệ điều hành).
9. **Quản lý RAM nghiêm ngặt (Do KHÔNG có PSRAM)**:
   - **Cấm** cấp phát Full Framebuffer `240×320×2` (`153.6 KB`) nguyên khối.
   - Bắt buộc dùng **Ping-Pong DMA Strip Buffers** (ví dụ `2 × 240 × 32 × 2 bytes = 30.72 KB` trong `MALLOC_CAP_DMA | MALLOC_CAP_INTERNAL`) để Core 1 vẽ dải tiếp theo song song khi SPI DMA đang đẩy dải trước lên ST7789.
   - Dùng **Double Vector Scene Buffer** (`Active Scene` + `Staging BLE RX Scene` có kiểm tra `CRC16` trước khi swap con trỏ) cho vùng bản đồ `1.5 km × 1.5 km` quanh xe để không bao giờ xé hình khi đang nhận gói BLE.

---

## 3. Đồ Họa Bản Đồ Vector 2.5D & Giao Diện Người Dùng (UI/UX)

10. **Hướng màn hình**: **Chiều Dọc — Portrait (`240 × 320` px)**.
11. **Kiến trúc hiển thị Bản đồ**:
    - **Bản đồ Vector sắc nét góc nhìn 2.5D nghiêng phối cảnh (Perspective Projection)** bằng toán học Fixed-Point, đạt tốc độ **25–30 FPS** (nội suy mượt vị trí & góc hướng xe giữa các gói Telemetry BLE `5–10 Hz`).
    - Vị trí mũi xe đặt ở khoảng `75%` phía dưới vùng bản đồ để ưu tiên tầm nhìn xa phía trước.
12. **Cơ chế Thu phóng (Zoom)**:
    - Mặc định **Auto-Zoom thông minh** theo vận tốc xe và khoảng cách đếm ngược tới ngã rẽ (chạy chậm / sắp rẽ tự phóng to; chạy nhanh đường thẳng tự thu nhỏ).
    - Hỗ trợ bấm nút `BOOT (GPIO 0)` để chuyển nhanh các mức Zoom khi người dùng muốn.
13. **Lớp dữ liệu hiển thị trên mặt bản đồ (Gọn, chống rối mắt)**:
    - Đường giao thông phân cấp (quốc lộ/đường chính/đường nhánh-hẻm) + Vệt lộ trình nổi bật + Sông/hồ làm mốc định hướng + Tên đường chính/đường sắp rẽ + Icon **Cây xăng / Trạm sạc** dọc đường. Loại bỏ các POI rác gây rối mắt.
14. **Bố cục 3 Vùng HUD rõ ràng**:
    - **Thanh Đỉnh (`~54 px`)**: Mũi tên hướng rẽ lớn + Khoảng cách đếm ngược + Tên đường sắp rẽ (khi chạy tự do Free-Ride thì hiện Tên đường đang đi + Giờ + % Pin ĐT).
    - **Vùng Giữa (`~226 px`)**: Bản đồ Vector 2.5D nghiêng phối cảnh.
    - **Thanh Đáy (`~40 px`)**: Vận tốc hiện tại (`km/h`) cỡ lớn + Quãng đường còn lại / Giờ dự kiến đến nơi (`ETA`).
15. **Tự động Ngày / Đêm chống lóa nắng & mưa ngoài trời**:
    - Đọc cảm biến `LDR (GPIO 34)` (có lọc trung bình trượt & trễ Hysteresis ~3 giây) để tự động đổi giữa **Bảng màu Ban Ngày siêu tương phản (High-Contrast Sun Mode, PWM 100%)** và **Bảng màu Ban Đêm dịu mắt (Dark Mode, PWM giảm thấp)**.
16. **Ngôn ngữ & Font chữ**:
    - **Tiếng Việt có dấu đầy đủ (UTF-8)**, chữ in đậm kèm viền **Halo/Outline** tương phản cao để đọc rõ dưới nắng gắt, hiển thị chuẩn tên đường Việt Nam và tên người gọi trong danh bạ.

---

## 4. Ứng Dụng Điện Thoại Đi Kèm (`mobile_app/` — Flutter Android & iOS)

17. **Nền tảng**: **Flutter** chạy ổn định trên cả **Android** và **iPhone (iOS)**, duy trì chạy ngầm & tự động kết nối lại BLE khi điện thoại tắt màn hình bỏ trong túi quần / cốp xe.
18. **Nguồn bản đồ & Tìm đường miễn phí 100%**:
    - Sử dụng dữ liệu **OpenStreetMap** và định tuyến **OSRM** (không phụ thuộc API trả phí).
19. **Chia sẻ nhanh từ Google Maps**:
    - Tích hợp nhận Intent / Share Sheet **"Chia sẻ địa điểm từ Google Maps"** sang App để trích xuất tọa độ và bắt đầu dẫn đường tức thì.
20. **Hai chế độ vận hành chính**:
    - **Chạy tự do (Free-Ride Moving Map)**: Không cần chọn điểm đến, mở khóa xe là tự hiện bản đồ 2.5D quanh mình + tốc độ.
    - **Dẫn đường A → B (Turn-by-Turn + Auto-Reroute)**: Dẫn đường chi tiết từng ngã rẽ, tự động tính lại lộ trình khi rẽ nhầm.
21. **Chống mất sóng 4G / Internet**:
    - Ngay khi bắt đầu lộ trình, App tự động **tải trước (prefetch) toàn bộ dữ liệu đường xá Vector dọc hành lang tuyến đường** lưu đệm trên điện thoại; kết hợp bộ đệm `1.5 km` trong RAM của ESP32 giúp đi qua hầm hoặc đèo núi mất 4G vẫn dẫn đường mượt.
22. **Tiện ích thông minh đi kèm**:
    - Hiện **Popup báo Tên người gọi đến** trên màn hình xe khi điện thoại đổ chuông trong túi.
    - Hiển thị **% Pin điện thoại** trên thanh trạng thái.
    - **Lưu lịch sử chuyến đi (Track Log / GPX)** trên App điện thoại.

---

## 5. Quy Tắc Git & Quy Trình Làm Việc

- **GitHub Remote**: `https://github.com/huylg0804/kiki_smart_map` (nhánh `main`).
- **Bảo mật Email GitHub (`GH007`)**: Tài khoản chủ repo bật ẩn email cá nhân, luôn giữ cấu hình local `git config user.email "141568655+huylg0804@users.noreply.github.com"` khi tạo commit.
- **Cập nhật tài liệu**: Nếu chủ dự án thay đổi bất kỳ yêu cầu nào trong tương lai, phải cập nhật ngay vào `AGENTS.md` này và `docs/dac_ta_ky_thuat_san_pham_kiki_map.md`.
