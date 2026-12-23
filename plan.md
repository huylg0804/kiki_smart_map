# Kế hoạch Xây dựng Repository `kiki_smart_map` (`plan.md`)

Kế hoạch triển khai chi tiết toàn bộ mã nguồn dự án **Màn hình Bản đồ Vector 2.5D Gắn Xe** trên phần cứng **Guition `JC2432W328N` (Non-Touch, ESP-IDF thuần)** kết hợp ứng dụng **Flutter (Android & iOS)**.

> **Nguyên tắc xuyên suốt:** Bám sát 100% đặc tả tại [dac_ta_ky_thuat_san_pham_kiki_map.md](docs/dac_ta_ky_thuat_san_pham_kiki_map.md) — Bo mạch zin (không cảm ứng, không thẻ SD, không Wi-Fi, không pin LiPo), tắt sạch RGB LED/Audio, dùng Ping-Pong Strip DMA + Double Vector Scene Buffer trong SRAM.

---

## 1. Cấu trúc Thư mục Monorepo Mục tiêu

```text
kiki_smart_map/
├── README.md
├── plan.md                                         # Lộ trình xây dựng & checklist tiến độ (tệp này)
├── .gitignore
├── docs/
│   ├── nghien_cuu_san_pham_map_jc2432w328.md       # Nghiên cứu phần cứng & kiến trúc
│   ├── dac_ta_ky_thuat_san_pham_kiki_map.md        # Đặc tả kỹ thuật 25 yêu cầu cốt lõi
│   └── ble_protocol_spec.md                        # Đặc tả chi tiết byte-level giao thức KikiBLE v1
│
├── tools/                                          # Công cụ build tài nguyên & giả lập test
│   ├── font_gen/
│   │   └── build_vn_fonts.py                       # Sinh bảng glyph Tiếng Việt UTF-8 (12px, 15px Bold, 28px Num)
│   ├── icon_gen/
│   │   └── build_icons.py                          # Sinh bitmap/vector RLE cho mũi tên rẽ, cây xăng, trạm sạc, cuộc gọi
│   └── ble_sim/
│       └── pc_ble_simulator.py                     # Giả lập điện thoại phát lộ trình OSM thật qua BLE từ PC để test mạch
│
├── firmware/                                       # ESP-IDF thuần (C/C++) cho Guition JC2432W328N
│   ├── CMakeLists.txt
│   ├── partitions.csv                              # Single App Partition ~3.5MB (không OTA)
│   ├── sdkconfig.defaults                          # Tắt Wi-Fi/Bluedroid, bật NimBLE, tối ưu -O2, IRAM
│   └── main/
│       ├── CMakeLists.txt
│       ├── app_main.c                              # Khởi tạo phần cứng, chia tải Core 0 (BLE) & Core 1 (Render)
│       ├── hw/
│       │   ├── board_pins.h                        # Định nghĩa toàn bộ chân GPIO chuẩn JC2432W328N
│       │   ├── board_init.c                        # Kéo HIGH GPIO 4/16/17 (tắt RGB), LOW GPIO 26 (tắt Audio)
│       │   ├── display_dma.c / .h                  # ST7789 SPI2_HOST 40-55MHz + Ping-Pong Strip Buffers (2x15.36KB)
│       │   ├── ambient_ldr.c / .h                  # Đọc ADC1 GPIO 34 + lọc trượt + Hysteresis 3s + LEDC PWM GPIO 27
│       │   └── boot_button.c / .h                  # Ngắt/chống dội GPIO 0 chuyển mức Zoom (Auto/Gần/Vừa/Xa)
│       ├── protocol/
│       │   ├── kiki_ble_gatt.c / .h                # NimBLE Peripheral, ATT_MTU=247, Auto-Advertising khi mất kết nối
│       │   ├── kiki_packet_types.h                 # Struct đóng gói packed cho Telemetry, Map Chunk, Nav HUD, Dev Info
│       │   └── scene_buffer.c / .h                 # Double Vector Scene Buffer (Active + Staging) + kiểm tra CRC16
│       ├── engine25d/
│       │   ├── fixed_math.h                        # Toán học Q16.16, bảng Sin/Cos nhanh, nội suy góc Lerp
│       │   ├── camera_25d.c / .h                   # Phép chiếu phối cảnh nghiêng, Auto-Zoom, cắt mặt phẳng gần (Near-Clip)
│       │   ├── strip_rasterizer.c / .h             # Vẽ đoạn thẳng có độ dày theo chiều sâu, sông/hồ, mũi xe trong từng dải 32px
│       │   └── label_layout.c / .h                 # Thuật toán đặt tên đường nằm ngang & chống đè chữ (AABB Collision)
│       └── ui/
│           ├── theme_palette.c / .h                # Bảng màu High-Contrast Sun Mode (Ngày) & Dark Mode (Đêm)
│           ├── vn_font_render.c / .h               # Giải mã UTF-8 Tiếng Việt & vẽ chữ in đậm kèm viền Halo 2px
│           ├── hud_bars.c / .h                     # Thanh Đỉnh (54px: Mũi tên/Tên đường/Giờ/Pin) & Thanh Đáy (40px: Tốc độ/ETA)
│           ├── call_popup.c / .h                   # Thẻ nổi báo Tên người gọi đến
│           └── assets/                             # Mã C sinh tự động từ tools/ (fonts + icons)
│
└── mobile_app/                                     # Ứng dụng Flutter đa nền tảng (Android & iOS)
    ├── pubspec.yaml
    ├── android/                                    # Cấu hình quyền BLE Background, Foreground Service, Call State, Share Intent
    ├── ios/                                        # Cấu hình CoreBluetooth Background Modes, CoreLocation, Share Extension
    └── lib/
        ├── main.dart
        ├── core/
        │   └── protocol_codec.dart                 # Mã hóa nhị phân Little-Endian + CRC16 khớp 1:1 với kiki_packet_types.h
        ├── services/
        │   ├── ble_manager.dart                    # Quét, tự kết nối lại ngầm, gửi Telemetry 5-10Hz & chia gói Map Chunk
        │   ├── location_heading_service.dart       # Lọc vị trí GPS, vận tốc km/h, khóa góc Heading khi xe dừng (<4 km/h)
        │   ├── routing_osrm_service.dart           # Tìm đường A->B qua OSRM, phát hiện lệch lộ trình & Auto-Reroute
        │   ├── vector_corridor_service.dart        # Tải trước đường OSM dọc toàn tuyến (chống mất 4G), cắt mảnh 1.5km & nén Delta
        │   ├── gmaps_share_resolver.dart           # Bắt link "Chia sẻ từ Google Maps" (kể cả link rút gọn goo.gl) -> trích tọa độ
        │   ├── phone_status_service.dart           # Lắng nghe cuộc gọi đến (tên danh bạ) & % pin điện thoại
        │   └── trip_logger_service.dart            # Ghi nhật ký hành trình & xuất tệp GPX cục bộ
        └── screens/
            ├── home_ride_screen.dart               # Trạng thái kết nối màn hình xe, tìm kiếm đích đến, nút Bắt đầu/Dừng
            ├── map_preview_screen.dart             # Xem trước lộ trình trên điện thoại
            ├── trip_history_screen.dart            # Danh sách lịch sử các chuyến đã đi & xuất GPX
            └── device_settings_screen.dart         # Tinh chỉnh độ nhạy Auto-Zoom, ngưỡng sáng Ngày/Đêm, kiểm tra kết nối
```

---

## 2. Sơ đồ Phụ thuộc Công việc (Build Dependency Flow)

```mermaid
flowchart TD
    P0["Phase 0: Chốt Đặc tả Byte-Level Giao thức KikiBLE v1 & Công cụ Font/Icon"]
    P1["Phase 1: Firmware Lõi Phần cứng JC2432W328N (ST7789 Strip DMA, LDR, BOOT, Tắt RGB/Audio)"]
    P2["Phase 2: Engine Đồ họa Bản đồ Vector 2.5D + HUD Tiếng Việt 30 FPS (Dữ liệu Demo Nội bộ)"]
    P3["Phase 3: Tích hợp NimBLE Peripheral + Double Scene Buffer + Test bằng PC Simulator"]
    P4["Phase 4: App Flutter Nền tảng (BLE Auto-Connect, Free-Ride OSM, OSRM Turn-by-Turn)"]
    P5["Phase 5: Tính năng Thông minh (Google Maps Share, Corridor Prefetch 4G, Báo Cuộc gọi, GPX Log)"]
    P6["Phase 6: Tối ưu Thực chiến Trên Xe (Hiệu chỉnh Nắng trưa, Chống nhiễu BLE, Độ bền Dài hạn)"]

    P0 --> P1
    P0 --> P4
    P1 --> P2
    P2 --> P3
    P3 --> P6
    P4 --> P5
    P5 --> P6
```

---

## 3. Kế hoạch Triển khai Chi tiết theo 6 Giai đoạn

### Phase 0: Chuẩn hóa Giao thức Nhị phân & Bộ Công cụ Tài nguyên (`docs/` & `tools/`)
*Mục tiêu: Khóa chặt định dạng byte giữa C (ESP-IDF) và Dart (Flutter) ngay từ đầu, đồng thời tạo sẵn bộ font Tiếng Việt có dấu & icon sắc nét.*

- [ ] **0.1. Viết `docs/ble_protocol_spec.md`**: Định nghĩa chính xác từng offset byte (Little-Endian), UUID của Service và 4 Characteristics (`CHAR_TELEMETRY`, `CHAR_MAP_CHUNK`, `CHAR_NAV_HUD`, `CHAR_DEV_INFO`), thuật toán `CRC-16/CCITT-FALSE` và cơ chế phân mảnh MTU (`<= 240 bytes/chunk`).
- [ ] **0.2. Xây dựng `tools/font_gen/build_vn_fonts.py`**: Trích xuất đầy đủ bảng mã ASCII + Tiếng Việt UTF-8 (134 ký tự có dấu hoa/thường + ký hiệu `km/h`, `m`, `°`, `•`, `→`) ra mảng C tĩnh nén bitmap sắc nét.
- [ ] **0.3. Xây dựng `tools/icon_gen/build_icons.py`**: Tạo bộ icon 1-bit/2-bit anti-aliased cho 18 hướng rẽ/vòng xuyến, icon Cây xăng, Trạm sạc, Điện thoại đổ chuông, Pin, Bluetooth.

**Tiêu chí nghiệm thu Phase 0:**
- Sinh tự động thành công các file `.h/.c` tài nguyên với tổng kích thước `< 180 KB Flash`.

---

### Phase 1: Khởi tạo Phần cứng Chuẩn `JC2432W328N` trên ESP-IDF (`firmware/main/hw/`)
*Mục tiêu: Làm chủ hoàn toàn bo mạch thật, đạt tốc độ đẩy màn hình cao nhất với mức tiêu thụ RAM thấp nhất.*

- [ ] **1.1. Cấu hình Project ESP-IDF**: Thiết lập `CMakeLists.txt`, `partitions.csv` (Single App `3.5 MB`), `sdkconfig.defaults` (`CONFIG_ESP_WIFI_ENABLED=n`, `CONFIG_BT_NIMBLE_ENABLED=y`, `CONFIG_COMPILER_OPTIMIZATION_PERF=y`).
- [ ] **1.2. Khởi tạo An toàn (`board_init.c`)**: Kéo `GPIO 4, 16, 17` lên `HIGH` ngay dòng đầu tiên của `app_main()` để tắt hoàn toàn đèn RGB LED; khóa `GPIO 26` ở mức `LOW`.
- [ ] **1.3. Driver ST7789 Ping-Pong Strip DMA (`display_dma.c`)**:
  - Khởi tạo `SPI2_HOST` (`MOSI=13, SCLK=14, CS=15, DC=2`) ở `40 MHz` (và thử nghiệm mức `55 MHz`).
  - Cấp phát 2 vùng đệm dải ngang `240 × 32 px` (`2 × 15,360 bytes`) trong `MALLOC_CAP_DMA | MALLOC_CAP_INTERNAL`.
  - Đồng bộ bằng Semaphore/Task Notification từ callback `on_color_trans_done` để CPU vẽ dải `N+1` trong lúc DMA bắn dải `N`.
  - Tinh chỉnh đúng cờ `BGR/RGB` và `esp_lcd_panel_invert_color` cho màn hình `JC2432W328N` chiều Dọc `240 × 320`.
- [ ] **1.4. Cảm biến Ánh sáng & Đèn nền (`ambient_ldr.c`)**: Đọc `ADC1_CHANNEL_6 (GPIO 34)` kết hợp bộ lọc trung bình trượt và trễ Hysteresis `3 giây` để điều khiển mượt độ sáng `LEDC PWM (GPIO 27)` và cờ `is_night_mode`.
- [ ] **1.5. Nút bấm `BOOT` (`boot_button.c`)**: Xử lý chống dội `GPIO 0` để chuyển vòng tròn chế độ Zoom (`Auto → Gần → Vừa → Xa`).

**Tiêu chí nghiệm thu Phase 1:**
- Nạp qua USB-C lên mạch thật: Đèn RGB tắt hẳn 100%, màu sắc hiển thị chuẩn xác không bị âm bản, che tay lên cảm biến LDR sau 3 giây màn hình tự dịu sáng mượt mà, tốc độ quét toàn màn hình đạt `> 35 FPS`, Free Heap còn `> 250 KB`.

---

### Phase 2: Engine Đồ họa Bản đồ Vector 2.5D & Giao diện HUD Tiếng Việt (`engine25d/` & `ui/`)
*Mục tiêu: Hoàn thiện toàn bộ phần nhìn trên màn hình xe chạy mượt 25–30 FPS bằng dữ liệu bản đồ mẫu giả lập trong Flash trước khi ghép BLE.*

- [ ] **2.1. Toán học Fixed-Point & Camera 2.5D (`fixed_math.h`, `camera_25d.c`)**:
  - Hiện thực phép xoay góc hướng xe (`heading`), lùi camera ảo sau mũi xe, cắt đoạn thẳng vượt mặt phẳng gần ($z < z_{near}$) và phép chiếu phối cảnh nghiêng xuống màn hình `240 × 226` (vùng bản đồ giữa).
  - Nội suy mượt vị trí `(x, y)` và góc xoay `heading` giữa các chu kỳ cập nhật để chuyển động luôn đạt `25–30 FPS` không khựng.
  - Tính toán hệ số **Auto-Zoom** dựa trên vận tốc và khoảng cách tới ngã rẽ.
- [ ] **2.2. Bộ Vẽ Dải Scanline/Strip (`strip_rasterizer.c`)**:
  - Vẽ mặt nền đất, bầu trời đường chân trời, đa giác/đường sông nước, mạng lưới đường phân cấp (độ dày nét tự thu nhỏ về phía chân trời, có viền tương phản), vệt lộ trình dẫn đường nổi bật, icon Cây xăng/Trạm sạc và biểu tượng mũi tên vị trí xe.
- [ ] **2.3. Chữ Tiếng Việt Halo & Chống Đè Nhãn (`vn_font_render.c`, `label_layout.c`)**:
  - Vẽ tên đường Tiếng Việt UTF-8 luôn nằm ngang kèm viền Halo `2px` (chữ đen viền trắng ban ngày, chữ trắng viền đen ban đêm).
  - Kiểm tra hộp bao (`Bounding Box`) để các tên đường gần nhau không vẽ chồng lên nhau.
- [ ] **2.4. Ba Vùng HUD & Popup Cuộc gọi (`hud_bars.c`, `call_popup.c`)**:
  - Thanh Đỉnh (`54 px`): Chế độ Dẫn đường (Mũi tên rẽ lớn + Khoảng cách + Tên đường sắp rẽ) & Chế độ Free-Ride (Tên đường hiện tại + Giờ + % Pin ĐT).
  - Thanh Đáy (`40 px`): Vận tốc `km/h` chữ số lớn + Quãng đường còn lại / `ETA`.
  - Popup nổi báo **Tên người gọi đến** khi có cờ đổ chuông.

**Tiêu chí nghiệm thu Phase 2:**
- Bản demo tự chạy xe ảo dọc một lộ trình mẫu ở TP.HCM/Hà Nội (có ngã tư, sông, cây xăng, tên đường tiếng Việt có dấu đầy đủ, giả lập cuộc gọi đến và đổi Ngày/Đêm) đạt ổn định **25–30 FPS** không xé hình.

---

### Phase 3: Giao tiếp NimBLE, Double Scene Buffer & Giả lập từ PC (`protocol/` & `tools/ble_sim/`)
*Mục tiêu: Truyền bản đồ Vector và Telemetry thực tế qua Bluetooth Low Energy ổn định tuyệt đối, không bao giờ xé hình hay rò rỉ RAM.*

- [ ] **3.1. NimBLE GATT Server (`kiki_ble_gatt.c`)**:
  - Khởi tạo NimBLE Peripheral tên `"KikiMap"`, thương lượng `ATT_MTU = 247` và tham số Connection Interval thấp (`15–30 ms`).
  - Tự động phát quảng bá lại (*Auto-Restart Advertising*) ngay lập tức khi điện thoại đi xa mất kết nối để khi quay lại xe tự bắt lại trong `< 2 giây`.
- [ ] **3.2. Bộ Quản lý Cảnh Kép (`scene_buffer.c`)**:
  - Ghép các mảnh gói tin `CHAR_MAP_CHUNK` vào `Staging Buffer`, kiểm tra `CRC16` toàn vẹn rồi mới swap nguyên tử sang `Active Buffer` cho Core 1 vẽ.
- [ ] **3.3. Công cụ Test BLE trên Máy tính (`tools/ble_sim/pc_ble_simulator.py`)**:
  - Dùng thư viện `bleak` trên Windows PC tải dữ liệu OSM thật từ Overpass/OSRM và phát trực tiếp vào mạch `JC2432W328N` để kiểm thử chịu tải hàng giờ liên tục.

**Tiêu chí nghiệm thu Phase 3:**
- Gửi liên tục 1,000 gói bản đồ `5 KB` + Telemetry `10 Hz` từ PC sang mạch: Không rớt kết nối, không sụt giảm dù chỉ `1 byte` Free Heap (0 memory leak), thời gian nạp 1 mảnh bản đồ `1.5 km` mới `< 150 ms`.

---

### Phase 4: Ứng dụng Flutter Cốt lõi — BLE Ngầm, Free-Ride & OSRM Turn-by-Turn (`mobile_app/`)
*Mục tiêu: Điện thoại Android & iPhone bỏ trong túi quần vẫn tự kết nối với xe và dẫn đường thực tế ngoài đường phố.*

- [ ] **4.1. Khởi tạo Project Flutter & Cấu hình Quyền Chạy Ngầm**:
  - Cấu hình `AndroidManifest.xml` (Foreground Service Location + ConnectedDevice) và `Info.plist` trên iOS (`bluetooth-central`, `location`).
- [ ] **4.2. Quản lý Kết nối BLE Tự động (`ble_manager.dart` + `protocol_codec.dart`)**:
  - Nhớ thiết bị `KikiMap`, tự động kết nối ngầm ngay khi bật khóa điện xe; đóng gói nhị phân chuẩn `CRC16`.
- [ ] **4.3. Chế độ Chạy Tự do — Free-Ride (`location_heading_service.dart`)**:
  - Ngay khi kết nối xe (chưa cần chọn điểm đến), tự lấy vị trí GPS + lọc mượt hướng di chuyển (khóa góc khi xe chạy `< 4 km/h` dừng đèn đỏ), tải vùng đường OSM `1.5 km` quanh xe gửi xuống màn hình.
- [ ] **4.4. Định tuyến OSRM A→B & Tự Tính lại Đường (`routing_osrm_service.dart`)**:
  - Tìm kiếm địa điểm, lấy lộ trình OSRM + danh sách hướng dẫn từng ngã rẽ (*Turn-by-Turn Maneuvers*).
  - Theo dõi khoảng cách lệch khỏi tuyến đường (`> 45m` liên tiếp) để tự động **Auto-Reroute** và đẩy lộ trình mới xuống màn hình xe.

**Tiêu chí nghiệm thu Phase 4:**
- Khóa màn hình điện thoại bỏ vào túi, vặn chìa khóa cấp nguồn 5V cho mạch: Trong vòng `~2–3 giây` màn hình xe tự hiện bản đồ 2.5D vị trí hiện tại, chạy thử ngoài đường thực tế cập nhật tốc độ và chỉ dẫn rẽ chính xác.

---

### Phase 5: Tính năng Thông minh — Google Maps Share, Chống Mất 4G, Báo Cuộc gọi & GPX (`mobile_app/`)
*Mục tiêu: Nâng tầm trải nghiệm sử dụng hằng ngày tại Việt Nam lên mức tiện lợi và tin cậy cao nhất.*

- [ ] **5.1. Nhận Chia sẻ Địa điểm từ Google Maps (`gmaps_share_resolver.dart`)**:
  - Bắt Share Intent text/URL từ ứng dụng Google Maps (xử lý cả link rút gọn `https://maps.app.goo.gl/...`, link `@lat,lon` và query địa chỉ) để trích xuất tọa độ đích và kích hoạt dẫn đường chỉ với 1 chạm.
- [ ] **5.2. Tiền tải Hành lang Tuyến đường Chống Mất 4G (`vector_corridor_service.dart`)**:
  - Ngay khi chốt lộ trình A→B, tải trước toàn bộ dữ liệu đường xá, sông hồ và Cây xăng/Trạm sạc dọc hành lang tuyến đường lưu cache cục bộ trên điện thoại (kết hợp thuật toán rút gọn đỉnh Douglas-Peucker để mỗi chunk `1.5 km` luôn gọn `3–6 KB`).
- [ ] **5.3. Báo Tên Người Gọi Đến & % Pin Điện thoại (`phone_status_service.dart`)**:
  - Đọc mức pin điện thoại gửi định kỳ trong gói Telemetry; bắt sự kiện cuộc gọi đến kèm tên danh bạ gửi qua `CHAR_NAV_HUD` để hiện popup trên màn hình xe. *(Lưu ý: Trên Android đọc trực tiếp qua `PhoneState` + `Contacts`; trên iOS kiểm tra giới hạn quyền hệ thống hoặc đồng bộ trạng thái cuộc gọi khả dụng).*
- [ ] **5.4. Lưu Lịch sử Chuyến đi (`trip_logger_service.dart`)**:
  - Tự động ghi lại quãng đường, tốc độ tối đa/trung bình, thời gian chạy và cho phép xem lại hoặc xuất file `.gpx`.

**Tiêu chí nghiệm thu Phase 5:**
- Bấm *"Chia sẻ"* một quán cà phê bất kỳ từ Google Maps sang App → bật chế độ Máy bay (tắt 4G, chỉ bật Bluetooth & GPS) → hệ thống vẫn dẫn đường đầy đủ bản đồ Vector 2.5D suốt tuyến đường đã nạp!

---

### Phase 6: Tinh chỉnh Thực chiến Ngoài trời & Hoàn thiện Tài liệu Lắp đặt
*Mục tiêu: Đảm bảo độ ổn định 100% dưới điều kiện nắng gắt, mưa, rung lắc và tắt/mở khóa xe liên tục.*

- [ ] **6.1. Hiệu chỉnh Bảng màu Ngoài Nắng Trưa**: Test thực tế dưới nắng 12h trưa để tinh chỉnh độ dày viền đường, cỡ chữ Halo và ngưỡng ADC của cảm biến `LDR (GPIO 34)` khi đi qua bóng râm cây xanh / hầm chui.
- [ ] **6.2. Kiểm thử Bật/Tắt Khóa Xe Đột ngột & Watchdog**: Bật Hardware Task Watchdog (`TWDT`) trên ESP-IDF để tự phục hồi trong `< 1s` nếu có bất kỳ xung nhiễu điện xe máy nào khi đề máy.
- [ ] **6.3. Tài liệu Hướng dẫn Build, Flash & Đi dây Nguồn 5V trên Xe**: Cập nhật hướng dẫn chi tiết từng lệnh `idf.py build flash` và `flutter build` vào `README.md`.

---

## 4. Các Rủi ro Kỹ thuật Đã Nhận diện & Giải pháp Phòng ngừa Sẵn

| Rủi ro Kỹ thuật | Nguyên nhân Đặc thù | Giải pháp Thiết kế trong Repo |
| :--- | :--- | :--- |
| **Sai màu / âm bản trên màn ST7789** | Các lô sản xuất Guition `JC2432W328N` đôi khi khác cờ `BGR` hoặc `Inversion`. | Gom cấu hình panel vào duy nhất 2 macro `KIKI_PANEL_BGR` và `KIKI_PANEL_INVERT` trong `board_pins.h` để chỉnh trong 1 dòng. |
| **Tràn số khi đường cắt sát sau lưng xe (2.5D)** | Phép chia phối cảnh $1/z_{cam}$ sẽ vọt vô cực hoặc đảo ngược hình nếu $z_{cam} \le 0$. | Bắt buộc chạy bước **Near-Plane Line Clipping ($z_{near} = 2.0\text{ m}$)** trong không gian camera trước khi chiếu xuống tọa độ màn hình. |
| **iOS giới hạn gói BLE khi khóa màn hình** | iPhone giới hạn MTU thực tế (~185–247 bytes) và giảm nhịp CPU nền nếu không khai báo đúng Service UUID. | Cố định kích thước phân mảnh BLE `<= 180 bytes/sub-packet` và quảng bá chính xác Service UUID trong gói Advertising chính để iOS đánh thức App nền. |
| **Bản đồ quay loạn khi dừng đèn đỏ** | Ở vận tốc `0 km/h`, góc hướng GPS (*Course*) bị nhiễu ngẫu nhiên. | Khóa giữ nguyên góc `heading` cuối cùng ngay khi vận tốc GPS giảm xuống `< 4.0 km/h` (hoặc dùng la bàn điện thoại có lọc thông thấp). |
