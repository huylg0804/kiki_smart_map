# Đặc tả Kỹ thuật & Kiến trúc Sản phẩm Bản đồ 2.5D Gắn Xe trên JC2432W328N

Tài liệu này là bản thiết kế kỹ thuật chính thức (Product & Engineering Specification) được đúc kết từ **25 quyết định sản phẩm** đã thống nhất, tối ưu chuyên biệt cho bo mạch **Guition JC2432W328N (Non-Touch)** chạy **ESP-IDF thuần** kết hợp ứng dụng **Flutter (Android & iOS)**.

---

## 1. Bảng Tổng hợp 25 Quyết định Định hình Sản phẩm

| # | Hạng mục | Quyết định Thiết kế Chốt | Lợi ích Kỹ thuật Trực tiếp |
| :-: | :--- | :--- | :--- |
| **1** | Vị trí lắp đặt | Gắn ghi-đông / cụm đồng hồ xe máy, mô-tô, xe đạp | Tối ưu tầm liếc mắt nhanh `< 0.5s` khi đang lái xe. |
| **2** | Mục tiêu dự án | Thiết bị cá nhân / DIY chuyên sâu cho xe riêng | Tập trung 100% vào độ mượt, độ bền và trải nghiệm thực chiến. |
| **3** | Môi trường | Ngoài trời nắng gắt, rung lắc, có mưa bụi | Bảng màu High-Contrast chống lóa nắng + vỏ hộp kín nước. |
| **4** | Mô hình vận hành | Luôn kết nối điện thoại cất an toàn trong túi/cốp | Bảo vệ điện thoại khỏi mưa, nắng nóng, cướp giật & hỏng chống rung camera (OIS). |
| **5** | Phần cứng màn hình | **JC2432W328N** (Bản **KHÔNG cảm ứng**) | **Không bao giờ bị loạn cảm ứng khi dính giọt nước mưa**, giải phóng bus I²C. |
| **6** | Điện thoại hỗ trợ | Cả **Android** và **iPhone (iOS)** | Kiến trúc BLE GATT chuẩn đa nền tảng. |
| **7** | Giao thức kết nối | **Bluetooth Low Energy (BLE 4.2 DLE / NimBLE)** | Tự kết nối ngầm trong ~2 giây khi mở khóa xe, siêu tiết kiệm pin điện thoại. |
| **8** | Thao tác vật lý | Bo mạch **zin 100%**, không hàn thêm nút ngoài | Tận dụng duy nhất nút `BOOT (GPIO 0)` có sẵn để đổi nhanh 3 mức Zoom khi cần. |
| **9** | Bộ nhớ thẻ SD | **Không dùng thẻ MicroSD** (100% Stream vào RAM) | Không sợ lỗi hỏng thẻ nhớ FAT32 khi tắt chìa khóa xe ngắt điện đột ngột! |
| **10** | Kiến trúc đồ họa | **Bản đồ Vector sắc nét** truyền qua BLE | Gói dữ liệu siêu nhẹ (`3–6 KB`), ESP32 tự xoay và vẽ mượt **25–30 FPS**. |
| **11** | Nguồn bản đồ | **OpenStreetMap + OSRM** (miễn phí 100%) | Không tốn chi phí API hàng tháng, dữ liệu đường/hẻm Việt Nam phong phú. |
| **12** | Góc nhìn bản đồ | **Góc nhìn 2.5D nghiêng phối cảnh (Perspective)** | Nhìn bao quát quãng đường xa phía trước giống màn hình VietMap / Google Maps. |
| **13** | Chế độ Thu phóng | **Auto-Zoom thông minh** theo vận tốc & ngã rẽ + nút `BOOT` | Chạy chậm/sắp rẽ tự phóng to rõ hẻm; chạy quốc lộ nhanh tự thu nhỏ nhìn xa. |
| **14** | Lớp chi tiết Map | Đường chính/phụ + Sông hồ + Tên đường + Cây xăng/Trạm sạc | Loại bỏ POI rác giúp mặt bản đồ 2.8" thoáng, sắc nét dưới nắng. |
| **15** | Chế độ dẫn đường | **Chạy tự do (Free-Ride)** + **Dẫn đường A→B (Auto-Reroute)** | Lên xe không cần bấm gì vẫn hiện bản đồ quanh mình & tốc độ hiện tại. |
| **16** | Ứng dụng Mobile | **Flutter** chạy ngầm + Nhận **"Chia sẻ từ Google Maps"** | Tìm quán/địa chỉ trên Google Maps cực chuẩn rồi bắn 1 chạm sang App để dẫn đường. |
| **17** | Xử lý mất sóng 4G | Điện thoại **tải trước hành lang toàn tuyến** + ESP32 đệm **1.5km RAM** | Đi qua hầm, đèo núi mất 4G hoặc nhiễu BLE ngắn hạn bản đồ vẫn chạy mượt. |
| **18** | Tiện ích đi kèm | Popup **Tên người gọi đến** + **% Pin ĐT** + **Lưu lịch sử chuyến đi** | Biết ngay ai đang gọi khi điện thoại để trong cốp/balo. |
| **19** | Chiều lắp đặt | **Chiều Dọc (Portrait `240 × 320` px)** | Tối đa hóa chiều sâu tầm nhìn phía trước của phép chiếu 2.5D. |
| **20** | Bố cục HUD & Theme | Đỉnh: Chỉ dẫn rẽ \| Giữa: Map 2.5D \| Đáy: Tốc độ + ETA + Auto Ngày/Đêm | Đọc cảm biến `LDR (GPIO 34)` tự động đổi nền Sáng/Tối và chỉnh PWM đèn nền. |
| **21** | Ngôn ngữ hiển thị | **Tiếng Việt có dấu đầy đủ (UTF-8)**, chữ in đậm có viền halo | Đọc chuẩn tên đường Việt Nam & tên người gọi trong danh bạ. |
| **22** | Đèn LED & Loa mạch | **Tắt hoàn toàn 100%** đèn RGB LED và mạch loa onboard | Tránh ánh sáng nhiễu ban đêm và giảm dòng tiêu thụ vô ích. |
| **23** | Nguồn cấp điện | **USB-C 5V trực tiếp sau ổ khóa điện xe** (không dùng pin LiPo) | Bật khóa xe tự chạy, tắt khóa tự tắt; tuyệt đối an toàn dưới nắng nóng >60°C. |
| **24** | Nạp Firmware | Nạp qua **cáp USB-C máy tính** (không cần Wi-Fi OTA) | Loại bỏ toàn bộ Wi-Fi/TCP stack, dư **>260 KB SRAM** và **>3.5 MB Flash**. |
| **25** | Công cụ phát triển | **ESP-IDF thuần (C/C++)** + **Flutter (Dart)** | Hiệu năng phần cứng tối đa, kiểm soát tuyệt đối DMA, IRAM và NimBLE. |

---

## 2. Kiến trúc Hệ thống Tổng thể & Cấu hình Chân Phần cứng

```mermaid
flowchart TB
    subgraph Phone["Điện thoại (Android / iOS) — Flutter Background App"]
        GMap["Google Maps (Share Link / Intent)"] --> Parser["Bộ giải mã Tọa độ Đích"]
        Parser --> OSRM["OSRM Routing + Overpass/Vector Prefetch"]
        GPS_P["CoreLocation / FusedLocation (GPS + Heading)"] --> Chunker["Bộ cắt Lưới Vector 1.5km & Auto-Zoom"]
        OSRM --> Chunker
        Call["Trạng thái Cuộc gọi & % Pin ĐT"] --> BLE_Central["BLE Central (MTU 247-512, 2M PHY)"]
        Chunker --> BLE_Central
    end

    subgraph ESP["Bo mạch Guition JC2432W328N — ESP-IDF Pure Firmware"]
        BLE_Per["NimBLE Peripheral (Core 0)"] --> SceneRAM["Bộ đệm Không gian Vector 1.5km (~48 KB SRAM)"]
        BLE_Per --> NavHUD["Trạng thái Telemetry 10Hz, Turn HUD & Call Popup"]
        LDR["LDR Ánh sáng (GPIO 34 ADC1)"] --> ThemeMgr["Bộ điều khiển Ngày/Đêm & LEDC PWM (GPIO 27)"]
        BootBtn["Nút BOOT (GPIO 0)"] --> ZoomCtrl["Chuyển Mức Zoom (Auto / Gần / Vừa / Xa)"]
        SceneRAM --> Engine25D["2.5D Fixed-Point Vector & Halo Font Renderer (Core 1)"]
        NavHUD --> Engine25D
        ThemeMgr --> Engine25D
        ZoomCtrl --> Engine25D
        Engine25D --> PingPong["Ping-Pong Strip Buffers 2x(240x32x2B = 15.36KB)"]
        PingPong -->|esp_lcd HSPI DMA 40-55MHz| ST7789["Màn hình ST7789 Portrait 240x320"]
    end

    BLE_Central <==>|"Gói Telemetry 24B @ 5-10Hz\nGói Vector Chunk 3-6KB mỗi ~300m"| BLE_Per
```

### Bảng Quy hoạch GPIO Chính xác trên `JC2432W328N` (ESP-IDF)

| Nhóm chức năng | Chân GPIO | Cấu hình trong ESP-IDF | Ghi chú Quan trọng |
| :--- | :--- | :--- | :--- |
| **ST7789 SPI** | `MOSI=13`, `SCLK=14`, `CS=15`, `DC=2` | `SPI2_HOST (HSPI)`, DMA Auto, Clock `40 MHz` (test `55 MHz`) | `MISO` đặt `-1`, `RST` đặt `-1` (nối cứng EN). |
| **Đèn nền TFT** | `GPIO 27` | `LEDC_LOW_SPEED_MODE`, tần số `5 kHz`, phân giải `10-bit (0..1023)` | Ban ngày nắng: `100%`; Ban đêm: tự hạ xuống `18–30%`. |
| **Cảm biến LDR** | `GPIO 34` | `ADC_UNIT_1`, `ADC_CHANNEL_6`, `ADC_ATTEN_DB_12` | Đọc trung bình trượt mỗi `500 ms` với trễ Hysteresis `3 giây` (tránh nhấp nháy dưới bóng cây/đèn đường). |
| **Nút bấm BOOT** | `GPIO 0` | Input Pull-up, ngắt sườn xuống + chống dội `40 ms` | Bấm ngắn: Đổi Zoom (`Auto → Zoom Gần → Zoom Vừa → Zoom Xa`). Bấm giữ `2s`: Tắt/hiện nhanh popup cuộc gọi. |
| **Tắt RGB LED** | `GPIO 4`, `GPIO 16`, `GPIO 17` | Output, xuất mức **`HIGH (1)`** ngay đầu hàm `app_main()` | LED trên mạch là **Active-LOW**; bắt buộc kéo lên `1` để tắt hẳn 100%. |
| **Tắt Audio Amp** | `GPIO 26` | Output mức `LOW (0)` (hoặc High-Z không cấp DAC) | Giữ im lặng tuyệt đối, tiết kiệm dòng tiêu thụ. |

---

## 3. Phân bổ Ngân sách RAM & Flash (Không Wi-Fi, Không Thẻ SD)

Nhờ quyết định **tắt hoàn toàn Wi-Fi (`CONFIG_ESP_WIFI_ENABLED=n`)** và **chỉ dùng NimBLE (`CONFIG_BT_NIMBLE_ENABLED=y`)**, ngân sách bộ nhớ của `ESP32-WROOM-32` trở nên cực kỳ rộng rãi và an toàn:

### 3.1. Ngân sách SRAM (~310 KB Heap khả dụng khi khởi động)
- **NimBLE Stack & GATT Buffers**: `~55 KB`
- **Double DMA Strip Buffers (`2 × 240 × 32 × 2 bytes`)**: `30.72 KB` (cấp phát bằng `heap_caps_malloc(..., MALLOC_CAP_DMA | MALLOC_CAP_INTERNAL)`)
- **Double Vector Scene Buffers (`Active Scene` + `Staging BLE RX Scene`)**: `2 × 32 KB = 64 KB`
  - *Cơ chế chống xé hình*: Khi BLE đang nhận dở gói bản đồ mới (`3–6 KB` chia thành ~15–25 MTU chunks), Core 0 ghi vào `Staging Buffer`. Chỉ khi kiểm tra đúng mã `CRC16` cuối gói thì mới tráo con trỏ (*atomic pointer swap*) sang cho Core 1 vẽ!
- **Bảng Glyph Cache & Sắp xếp Nhãn Chống Đè Chữ (Label Bounding Boxes)**: `16 KB`
- **FreeRTOS Tasks & Stack (`Core 0 BLE`, `Core 1 Render`)**: `24 KB`
- **SRAM Dự phòng Trống (Safety Headroom)**: **`> 115 KB` (An toàn tuyệt đối, không bao giờ lo tràn Heap hay phân mảnh bộ nhớ!)**

### 3.2. Ngân sách Flash 4 MB (Bảng phân vùng Single App `3.5 MB`)
- Code ESP-IDF + NimBLE + Engine Đồ họa 2.5D: `~650 KB`
- Bộ Font Tiếng Việt UTF-8 Anti-aliased/Outline (3 cỡ: `12px Regular`, `15px Bold`, `28px的数字 Speed/Distance`): `~120 KB`
- Bộ Icon Vector/Bitmap sắc nét (24 kiểu Mũi tên rẽ/Vòng xuyến, Cây xăng, Trạm sạc, Điện thoại gọi đến, Pin, Mất sóng): `~80 KB`
- Còn trống hơn **`2.6 MB` Flash**!

---

## 4. Thiết kế Giao thức Truyền thông BLE (`KikiNav BLE Protocol v1`)

Sử dụng 1 Custom GATT Service duy nhất (`UUID: 6E400001-B5A3-F393-E0A9-E50E24DCCA9E` hoặc UUID riêng của dự án), yêu cầu `ATT_MTU = 247` (tương thích hoàn hảo cả iOS & Android; iOS giới hạn tối đa ~185–247 bytes mỗi gói Write Without Response, Android lên tới 512 bytes).

### Bốn GATT Characteristics Tối ưu Tốc độ:

1. **`CHAR_TELEMETRY` (Write Without Response — Tần suất `5–10 Hz`, chỉ `24 bytes`):**
   - Truyền liên tục tọa độ hiện tại của xe tương đối so với tâm mảnh bản đồ đang lưu (`dx_dm`, `dy_dm` tính bằng *đề-xi-mét*, độ chính xác `0.1m`!), góc hướng di chuyển đã lọc mượt (`heading_deg10`: `0..3599`), vận tốc (`speed_kmh`), khoảng cách tới ngã rẽ kế tiếp (`dist_to_turn_m`), thời gian còn lại (`eta_minutes`), `% pin điện thoại`, và cờ trạng thái (đang dẫn đường / chạy tự do / mất GPS).
   - Nhờ gói chỉ `24 bytes`, ESP32 cập nhật vị trí và góc xoay xe ở **25–30 FPS bằng nội suy mượt (Linear/Angular Lerp)** giữa các gói BLE!

2. **`CHAR_MAP_CHUNK` (Write Without Response — Gửi khi xe đi lệch khỏi tâm mảnh cũ `> 350m`, kích thước `3–6 KB`):**
   - Chứa lưới bản đồ bán kính **`1.5 km × 1.5 km`** quanh xe đã được App Flutter tiền xử lý:
     - **Header (`16 bytes`)**: `chunk_id`, `lat0_e7`, `lon0_e7` (tọa độ gốc mảnh), tổng số đoạn đường, số sông/hồ, số POI, số chuỗi tên đường, `total_bytes`, `crc16`.
     - **Danh sách Polylines Đường & Sông**: Mỗi đường gồm `road_class` (Cao tốc / Quốc lộ / Đường chính / Đường nhánh-hẻm / Tuyến lộ trình cần đi / Sông nước), `name_index`, số đỉnh `N`, và mảng tọa độ `(x_meter, y_meter)` kiểu `int16_t` so với gốc mảnh (chỉ 4 bytes/điểm!).
     - **Danh sách POI (Cây xăng / Trạm sạc)**: `(type, x_meter, y_meter)`.
     - **Bảng Chuỗi Tên Đường UTF-8**: Các tên đường duy nhất xuất hiện trong mảnh (ví dụ `"Nguyễn Văn Linh"`, `"QL1A"`).

3. **`CHAR_NAV_HUD` (Write With Response — Chỉ gửi khi đổi ngã rẽ hoặc có Cuộc gọi đến, `< 128 bytes`):**
   - Mã hình mũi tên rẽ (`maneuver_type`: Rẽ trái, Rẽ phải, Chếch phải, Quay đầu, Vòng xuyến lối ra 1/2/3, Đích đến).
   - Chuỗi UTF-8 tên đường sắp rẽ vào (ví dụ: `"Rẽ phải → Võ Văn Kiệt"`).
   - Trạng thái cuộc gọi đến (`call_state`: Không có / Đang đổ chuông + Chuỗi UTF-8 tên người gọi: `"Nguyễn Văn A"`).

4. **`CHAR_DEV_INFO` (Notify / Read — ESP32 báo ngược lên Điện thoại):**
   - Phiên bản Firmware, mức sáng LDR hiện tại, chế độ Zoom người dùng vừa bấm bằng nút `BOOT` trên mạch.

---

## 5. Thiết kế Đồ họa 2.5D Perspective & Bố cục Màn hình Dọc `240 × 320`

### 5.1. Phân vùng Màn hình Portrait (`240 × 320` px)

```text
+--------------------------------------+  y = 0
|  [MŨI TÊN]   120 m        [Pin ĐT]  |  Thanh Đỉnh (Top Nav Bar: 54 px)
|   RẼ PHẢI    Nguyễn Huệ              |  (Khi chạy tự do: Hiện tên đường đang đi + Giờ)
+--------------------------------------+  y = 54
|            Đường chân trời           |
|      \          |           /        |
|        \    [Lộ trình]    /          |  Vùng Bản đồ Vector 2.5D (226 px)
|     =====\======||======/=======     |  - Góc nghiêng Camera Pitch ~ 52°
|            \    ||    /   [⛽Xăng]   |  - Vị trí xe đặt tại (x=120, y=238)
|              \  ▲▲  /                |    để dành 75% không gian cho đường phía trước!
|       Đ. Lê Lợi ||                   |
+--------------------------------------+  y = 280
|   48 km/h          Còn 4.2km • 18:25 |  Thanh Đáy (Bottom Speed/ETA Bar: 40 px)
+--------------------------------------+  y = 320
```
*(Khi có cuộc gọi đến: Một thẻ nổi viền xanh lá/đỏ cao `46 px` hiện đè gọn ở cạnh trên vùng bản đồ kèm biểu tượng điện thoại + Tên người gọi trong suốt thời gian đổ chuông).*

### 5.2. Công thức Phép chiếu 2.5D Tốc độ cao (Fixed-Point Arithmetic)
Để chạy mượt **25–30 FPS** mà không bị nghẽn FPU, mọi điểm `(x_m, y_m)` trong hệ tọa độ mặt đất quanh xe được biến đổi sang tọa độ màn hình `(sx, sy)` qua 2 bước gọn nhẹ:

1. **Tịnh tiến & Xoay theo hướng đầu xe (`heading` $\theta$):**
   $$x_{cam} = \Delta x \cos\theta - \Delta y \sin\theta$$
   $$z_{cam} = \Delta x \sin\theta + \Delta y \cos\theta + D_{offset}$$
   *(với $D_{offset}$ là khoảng lùi camera ảo phía sau mũi xe, giúp nhìn thấy cả ngã tư ngay sát bánh trước; cắt bỏ/clip các đoạn thẳng có $z_{cam} < z_{near}$).*

2. **Chiếu Phối cảnh Nghiêng (Perspective Projection):**
   $$s_x = 120 + \frac{x_{cam} \cdot F \cdot S_{zoom}}{z_{cam}}$$
   $$s_y = Y_{horizon} + \frac{H_{cam} \cdot F}{z_{cam}}$$
   - Độ dày nét vẽ con đường cũng tự động to ở gần ($s_y$ lớn) và thu nhỏ dần về phía đường chân trời ($Y_{horizon} \approx 68$), tạo chiều sâu không gian 3D chân thực!

### 5.3. Bảng màu Ngày / Đêm Siêu Tương Phản (Chống lóa nắng trưa)

| Thành phần | Chế độ Ban Ngày (Nắng gắt — LDR Cao) | Chế độ Ban Đêm / Hầm (LDR Thấp) |
| :--- | :--- | :--- |
| **Độ sáng đèn nền PWM** | `100%` | `22%` (dịu mắt, không lóa mặt kính mũ bảo hiểm) |
| **Nền đất bản đồ** | Trắng kem ấm (`#F7F5EE`) | Xanh đen thẫm (`#0F172A`) |
| **Sông / Hồ nước** | Xanh dương đậm rõ (`#38BDF8`) | Xanh navy trầm (`#1E3A5F`) |
| **Đường hẻm / nhánh** | Xám đậm có viền (`#CBD5E1` / viền `#64748B`) | Xám xanh (`#334155`) |
| **Trục đường chính / QL** | Vàng cam nhạt viền đen đậm (`#FDE047` / `#1E293B`) | Xám sáng viền tối (`#64748B`) |
| **Vệt Lộ trình (Route)** | **Xanh Dương Đậm / Tím Magenta viền Đen dày (`#2563EB` / `#D946EF`)** | **Xanh Cyan phát sáng viền Trắng (`#06B6D4`)** |
| **Chữ Tên đường** | Đen tuyền (`#000000`) viền Halo Trắng `2px` | Trắng tinh (`#FFFFFF`) viền Halo Đen `2px` |

---

## 6. Kiến trúc Ứng dụng Điện thoại Flutter (`kiki_companion_app`)

1. **Nhận Chia sẻ Địa điểm từ Google Maps (`receive_sharing_intent`)**:
   - Người dùng mở Google Maps tìm bất kỳ quán ăn/tòa nhà/hẻm nào → bấm **Chia sẻ (Share)** → chọn icon **Kiki Map**.
   - App tự động phân tích cả link rút gọn (`maps.app.goo.gl/...`) lẫn chuỗi tọa độ/địa chỉ để trích xuất chính xác `(lat, lon)` đích đến và bắt đầu dẫn đường ngay lập tức!
2. **Tìm đường & Tiền tải Hành lang Tuyến đường (Corridor Prefetching)**:
   - Gọi API định tuyến **OSRM** lấy polyline toàn chặng và danh sách các bước rẽ (*maneuvers*).
   - Tải trước toàn bộ dữ liệu hình học đường xá OpenStreetMap nằm trong hành lang dọc theo tuyến đường lưu vào bộ nhớ đệm SQLite/Hive trên điện thoại → Đi vào vùng mất sóng 4G vẫn cắt chunk gửi qua BLE bình thường.
3. **Chạy Ngầm Bền bỉ khi Khóa Màn hình (Android Foreground Service + iOS Background Location & CoreBluetooth)**:
   - Tự động quét và kết nối lại (Auto-Reconnect) với địa chỉ MAC / Service UUID của `JC2432W328N` ngay khi người dùng bật chìa khóa điện xe.
   - Ghi lại nhật ký hành trình (GPX/JSON) cục bộ trên máy để xem lại quãng đường, vận tốc trung bình và thời gian di chuyển.

---

## 7. Cấu trúc Thư mục Dự án Đề xuất tại `D:\kiki`

```text
D:\kiki\
├── docs\
│   ├── nghien_cuu_san_pham_map_jc2432w328.md      # Báo cáo nghiên cứu phần cứng & phương án
│   └── dac_ta_ky_thuat_san_pham_kiki_map.md       # Đặc tả kỹ thuật chốt theo 25 quyết định
├── firmware\                                      # Dự án ESP-IDF thuần cho JC2432W328N
│   ├── CMakeLists.txt
│   ├── sdkconfig.defaults                         # Tắt Wi-Fi, bật NimBLE, tối ưu Compiler -O2
│   ├── partitions.csv                             # Single App 3.5MB (không OTA)
│   └── main\
│       ├── main.c                                 # Khởi tạo tắt RGB/Audio, FreeRTOS Core 0 & Core 1
│       ├── board_jc2432w328n.h                    # Định nghĩa toàn bộ Pinout, SPI DMA, LDR, LEDC, BOOT
│       ├── ble\                                   # NimBLE GATT Server & bộ giải mã gói CRC16
│       ├── render\                                # Engine 2.5D Fixed-Point, Ping-Pong Strip DMA, Font UTF-8
│       └── ui\                                    # Thanh HUD Đỉnh/Đáy, Popup Cuộc gọi, Theme Ngày/Đêm
├── mobile_app\                                    # Dự án Flutter (Android & iOS)
│   ├── pubspec.yaml
│   └── lib\
│       ├── ble\                                   # Auto-connect BLE Central, đóng gói Telemetry & Map Chunk
│       ├── map_data\                              # OSRM Routing, OSM Vector Corridor Prefetch & Simplifier
│       ├── share_intent\                          # Giải mã link chia sẻ từ Google Maps
│       └── trip_log\                              # Lưu và xem lại lịch sử chuyến đi GPX
└── tools\
    └── font_icon_gen\                             # Script Python tạo bảng font Tiếng Việt UTF-8 & Icon RLE
```

---

## 8. Lộ trình Triển khai Code Thực tế (4 Mốc Kiểm thử Nhanh)

1. **Mốc 1 — Khởi tạo Firmware ESP-IDF & Đồ họa 2.5D Giả lập trên Mạch (`firmware/`)**:
   - Lên hình màn hình `ST7789` chiều Dọc `240×320` qua `HSPI DMA`, tắt sạch RGB LED/Loa, đọc cảm biến `LDR` tự đổi theme Ngày/Đêm, bấm nút `BOOT` đổi Zoom, và chạy mượt **30 FPS bản đồ Vector 2.5D demo có sẵn tên đường Tiếng Việt có dấu** ngay trên mạch thật của bạn!
2. **Mốc 2 — Giao thức NimBLE & Tool Test Truyền Bản đồ Thời gian thực**:
   - Bật NimBLE trên ESP32, truyền gói bản đồ Vector + Telemetry và Popup cuộc gọi thử nghiệm để kiểm chứng độ mượt và độ ổn định RAM.
3. **Mốc 3 — Xây dựng App Flutter Đa nền tảng (`mobile_app/`)**:
   - Kết nối BLE tự động, chạy chế độ Free-Ride và Dẫn đường OSRM A→B, cắt mảnh bản đồ OSM 1.5km quanh xe gửi xuống mạch.
4. **Mốc 4 — Hoàn thiện Tính năng Thông minh**:
   - Nhận link *"Chia sẻ từ Google Maps"*, tiền tải hành lang chống mất sóng 4G, báo tên người gọi đến và lưu lịch sử chuyến đi.
