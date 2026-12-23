# Nghiên cứu Kỹ thuật & Định hình Sản phẩm Hiển thị Bản đồ trên Guition JC2432W328 (CYD)

## 1. Phân tích Phần cứng JC2432W328 dưới góc độ Hệ thống Bản đồ (Map Engine)

Bo mạch **Guition JC2432W328** (gồm bản cảm ứng điện dung **JC2432W328C** và điện trở **JC2432W328R**) thường được xếp vào nhóm *Cheap Yellow Display (CYD)* nhưng có kiến trúc phần cứng **khác biệt hoàn toàn** so với bản Sunton `ESP32-2432S028R` truyền thống. Việc nắm rõ từng đường bus và giới hạn vật lý là yếu tố sống còn để sản phẩm chạy mượt, không giật lag hay crash thiếu RAM.

### 1.1. Thông số Lõi & Sơ đồ Chân Nội bộ (Internal Pinout)

| Thành phần | Chi tiết Phần cứng | Giao tiếp / GPIO | Ý nghĩa đối với Sản phẩm Bản đồ |
| :--- | :--- | :--- | :--- |
| **Vi điều khiển** | `ESP32-WROOM-32` (2 nhân Xtensa LX6 @ 240 MHz) | 4 MB Flash, **520 KB SRAM**, **Không có PSRAM** | Nút thắt lớn nhất là RAM. Không thể lưu full framebuffer + giải mã PNG/JPG lớn cùng lúc nếu bật BLE/Wi-Fi. |
| **Màn hình TFT** | 2.8 inch IPS/TFT, `240 × 320` px, IC **ST7789** | **HSPI**: `MOSI=13`, `SCLK=14`, `MISO=12`, `CS=15`, `DC=2`, `RST=-1` | Có thể đẩy SPI lên **40–55 MHz** với DMA, đạt tốc độ lấp đầy màn hình lý thuyết ~30–40 FPS. |
| **Đèn nền (Backlight)** | Điều khiển độ sáng qua transistor | `GPIO 27` (hỗ trợ **LEDC PWM**) | Giảm điện năng tiêu thụ và chống chói mắt khi đi ban đêm. |
| **Cảm ứng (Bản C)** | Điện dung **CST820** (vuốt chạm nhẹ như smartphone) | **I²C**: `SDA=33`, `SCL=32`, `RST=25`, `INT=21` | Rất lý tưởng cho thao tác **kéo/trượt bản đồ (pan/drag)** và bấm nút zoom nhạy, bền hơn cảm ứng điện trở. |
| **Cảm ứng (Bản R)** | Điện trở **XPT2046** | SPI cảm ứng riêng | Phù hợp khi người dùng **đeo găng tay dày** (phượt xe máy, công trường) hoặc màn hình dính nước mưa. |
| **Khe thẻ MicroSD** | Lưu trữ dữ liệu bản đồ offline | **VSPI**: `MOSI=23`, `MISO=19`, `SCK=18`, `CS=5` | **Lợi thế kiến trúc vàng**: Nằm trên bus **VSPI độc lập** hoàn toàn với màn hình (**HSPI**). |
| **Cảm biến ánh sáng** | Quang trở **LDR** tích hợp mặt trước | `GPIO 34` (ADC1 Input) | Tự động chuyển **Theme Bản đồ Ngày / Đêm** và tăng giảm PWM đèn nền khi vào hầm hoặc ra nắng. |
| **Âm thanh (Audio)** | Mạch khuếch đại âm thanh onboard + cổng loa JST | `GPIO 26` (DAC2) | Phát tiếng bíp cảnh báo ngã rẽ, quá tốc độ hoặc giọng đọc hướng dẫn ngắn (ADPCM/PCM từ SD). |
| **Đèn RGB LED** | LED 3 màu trạng thái (Active LOW) | `R=4`, `G=16`, `B=17` | Cảnh báo ngoại vi (nháy xanh/vàng trước khi rẽ 100m, nháy đỏ khi mất GPS/lệch đường). |
| **Nguồn & Pin** | Cổng USB-C + Cổng JST Pin LiPo 3.7V + Công tắc gạt | Tích hợp mạch quản lý nguồn cơ bản | Dễ đóng gói thành sản phẩm cầm tay / gắn xe mà không cần chế nhiều mạch nguồn rời. |

---

### 1.2. Bài toán Ngân sách Bộ nhớ (RAM Budget) — Nút thắt quan trọng nhất

Một khung hình `240 × 320` ở hệ màu `RGB565` (16-bit/pixel) chiếm:
$$240 \times 320 \times 2\text{ bytes} = 153,600\text{ bytes} \approx 150\text{ KB}$$

Trong khi đó, trên `ESP32-WROOM-32` (không PSRAM):
- Tổng SRAM lý thuyết: `520 KB`, nhưng sau khi trừ vùng ROM/IRAM/RTOS hệ thống, **Heap khả dụng thực tế khi khởi động chỉ khoảng `~300–320 KB`**.
- Nếu bật **BLE Stack (NimBLE)**: Tốn khoảng `~50–75 KB` RAM (nhẹ hơn nhiều so với Bluedroid truyền thống vốn ngốn `>120 KB`).
- Nếu bật **Wi-Fi Stack**: Tốn khoảng `~90–110 KB` RAM.
- Vùng nhớ liên tục lớn nhất (*Largest Contiguous Free Block*) chỉ còn khoảng **`110 KB`**.

> **Kết luận kỹ thuật cốt lõi:**
> 1. **Tuyệt đối dùng `NimBLE-Arduino`** thay cho thư viện BLE mặc định nếu sản phẩm có kết nối điện thoại.
> 2. **Không cấp phát Full Framebuffer 150 KB** trong RAM. Thay vào đó, sử dụng **Double Strip Buffers (Ping-Pong DMA Buffers)** kích thước nhỏ, ví dụ `2 × (240 × 32 × 2 bytes) = 2 × 15.36 KB = 30.72 KB`.
> 3. **Tận dụng Dual-Core + Dual-SPI**:
>    - **Core 0 (IO & Giao tiếp)**: Đọc dữ liệu bản đồ từ thẻ MicroSD (`VSPI`), xử lý gói tin GPS/BLE.
>    - **Core 1 (Render & UI)**: Render vào Strip Buffer A trong khi bộ điều khiển DMA của `HSPI` đang tự động bắn Strip Buffer B lên màn hình `ST7789` (sử dụng thư viện **LovyanGFX** hoặc **TFT_eSPI**).

```mermaid
flowchart LR
    subgraph Core0["Core 0: Data & Comm"]
        SD["MicroSD (VSPI)"] --> Cache["Tile/Chunk Ring Cache (~64KB)"]
        GPS["GPS UART / BLE NimBLE"] --> NavState["Trạng thái Định vị & Lộ trình"]
    end

    subgraph Core1["Core 1: Render Pipeline"]
        Cache --> Renderer["Tile / Vector Strip Renderer"]
        NavState --> Overlay["HUD Overlay (Tốc độ, Mũi tên, Lộ trình)"]
        Renderer --> BufA["DMA Strip Buffer A (15KB)"]
        Overlay --> BufA
        Renderer --> BufB["DMA Strip Buffer B (15KB)"]
        Overlay --> BufB
    end

    BufA -->|HSPI DMA 55MHz| TFT["Màn hình ST7789 (240x320)"]
    BufB -->|HSPI DMA 55MHz| TFT
```

---

## 2. Bốn Phương án Kiến trúc Bản đồ Khả thi & Đánh giá Chuyên sâu

Tuỳ vào mục đích thương mại / sử dụng của sản phẩm, có **4 kiến trúc cốt lõi** để hiển thị bản đồ trên JC2432W328:

### Phương án A: Bản đồ Raster Micro-Tiles đóng gói sẵn trên Thẻ SD (Pre-baked Tile Pack)
- **Nguyên lý**: Một công cụ trên PC tải bản đồ (OpenStreetMap, CyclOSM, địa hình Topo, hoặc ảnh vệ tinh) và chuyển đổi trước sang các ô nhỏ **`64 × 64` px** ở định dạng **`RGB565`** hoặc nén siêu nhẹ **`QOI` / `RLE` / `4-bit Indexed Palette`** (16 màu cho bản đồ đường phố giúp giảm 4 lần dung lượng, chỉ **2 KB / ô 64×64**!).
- **Tối ưu hệ thống tệp FAT32 (Rất quan trọng)**: Nếu lưu hàng trăm nghìn file `.raw` rời trên thẻ SD FAT32, hàm `fopen()` của ESP32 sẽ mất 15–80 ms mỗi file làm giật đứng hình. Giải pháp chuẩn công nghiệp là đóng gói toàn bộ vào **1 file Archive duy nhất (`map.pak`)** có bảng chỉ mục nhị phân (Spatial Hash / Quadtree Offset Table) để `fseek()` + `fread()` trong `< 1.5 ms`!
- **Ưu điểm**: Đồ họa đẹp như bản đồ web, tốc độ khung hình cực cao (**20–30 FPS** khi kéo trượt cảm ứng), CPU gần như không phải tính toán hình học.
- **Nhược điểm**: Khi xoay bản đồ theo hướng xe chạy (*Heading-Up*), chữ tên đường bị xoay ngược/nghiêng hoặc khó xoay mượt nếu không tốn CPU nội suy; dung lượng file lớn nếu tải mức zoom sâu trên diện tích cả nước.

### Phương án B: Bản đồ Vector Nhị phân Tối giản trên Thẻ SD (Compact Vector Map Engine)
- **Nguyên lý**: Công cụ trên PC lọc file `.osm.pbf` (OpenStreetMap), đơn giản hóa đa giác (Douglas-Peucker theo từng mức zoom), cắt thành các ô lưới không gian (ví dụ mỗi ô `0.02° × 0.02°` ~ `2.2 km × 2.2 km`) lưu dưới dạng tọa độ nguyên tương đối (`int16_t` hoặc `uint8_t` delta).
- **Ưu điểm**:
  - **Dung lượng cực nhỏ**: Toàn bộ mạng lưới giao thông & sông hồ Việt Nam chỉ tốn khoảng `150–400 MB` trên thẻ SD.
  - **Xoay bản đồ 360° (*Heading-Up*) mượt mà**: Đường xá xoay theo mũi xe/người đi bộ nhưng **tên đường & icon POI luôn hiển thị nằm ngang đúng chiều đọc**.
  - **Đổi giao diện tức thì**: Chuyển sang chế độ Đêm (OLED Dark), High-Contrast ngoài nắng gắt, hay ẩn/hiện lớp dữ liệu chỉ bằng cách đổi bảng màu trong RAM.
- **Nhược điểm**: Phải tự xây dựng bộ rasterizer vẽ đường thẳng có độ dày (anti-aliased/thick polylines), đa giác sông/công viên và thuật toán chống đè chữ (label collision avoidance). Ở khu vực trung tâm thành phố dày đặc hẻm nhỏ cần lọc LOD (Level of Detail) khéo léo để giữ FPS ổn định `10–18 FPS`.

### Phương án C: Màn hình Phụ Thông minh Kết nối Điện thoại qua BLE (Smartphone Companion)
- **Nguyên lý**: Không cần gắn module GPS rời lên mạch. App trên điện thoại (Android/iOS) lấy vị trí GPS của điện thoại + tuyến đường từ OSRM/Mapbox/Google Maps, gửi qua **BLE (2M PHY, MTU 247–512 bytes)** xuống JC2432W328.
- **Hai cấp độ hiển thị**:
  1. *BLE Vector/Route Streaming*: Điện thoại chỉ cắt đúng các đoạn đường vector trong bán kính 500m quanh xe + đường dẫn (route polyline) + thông tin ngã rẽ tiếp theo và gửi xuống mỗi 1–2 giây (~1–3 KB/gói).
  2. *BLE Mini-Map Image Streaming*: Điện thoại chụp/render khung bản đồ nén 4-bit RLE/QOI (~6–10 KB/khung) truyền qua BLE (~3–5 FPS).
- **Ưu điểm**: Phần cứng cực gọn nhẹ, giá thành BOM thấp nhất (chỉ cần đúng board JC2432W328 + pin + vỏ), có dữ liệu giao thông thời gian thực và tìm kiếm địa điểm ngay trên điện thoại.
- **Nhược điểm**: Phụ thuộc hoàn toàn vào kết nối Bluetooth và pin điện thoại.

### Phương án D: Kiến trúc Lai — Offline Map trên Thẻ SD + Đồng bộ Lộ trình BLE / GPS Rời (Hybrid — Khuyên dùng cho Sản phẩm Cao cấp)
- **Nguyên lý**: Bản đồ nền (Vector hoặc Indexed Micro-Tiles) nằm sẵn trên thẻ MicroSD của JC2432W328 nên kéo/cuộn/hiển thị tức thì `20+ FPS` không tốn băng thông.
  - Khi có điện thoại kết nối BLE: Điện thoại truyền tọa độ GPS (hoặc hỗ trợ A-GPS), gửi tuyến đường tìm được (danh sách tọa độ Polyline chỉ 1–2 KB cho cả chuyến đi 50 km!) và chỉ dẫn rẽ (Turn-by-turn).
  - Khi không kết nối điện thoại: Thiết bị tự đọc module GPS gắn trong để định vị độc lập, ghi lại hành trình (GPX Track Logger) hoặc đi theo file `.gpx` chép sẵn.

### Bảng So sánh Nhanh 4 Phương án

| Tiêu chí | A. Offline Raster Micro-Tiles | B. Offline Compact Vector | C. Pure BLE Companion | D. Hybrid (SD Map + BLE/GPS) |
| :--- | :---: | :---: | :---: | :---: |
| **Tốc độ khung hình (FPS)** | Rất cao (20–30 FPS) | Khá–Cao (12–20 FPS) | Trung bình (3–10 FPS) | Cao (18–30 FPS) |
| **Xoay theo hướng xe (Heading-Up)** | Kém (chữ bị xoay ngược) | **Xuất sắc** (chữ luôn thẳng) | Tốt (do điện thoại render/cắt) | **Xuất sắc** (nếu nền Vector) |
| **Dung lượng bản đồ cả nước** | Lớn (5–32 GB tùy zoom) | **Nhỏ (150–400 MB)** | Không cần thẻ SD | Nhỏ–Vừa trên thẻ SD |
| **Hoạt động không cần điện thoại** | Có (cần module GPS) | Có (cần module GPS) | Không | **Có** (nếu gắn GPS rời) |
| **Tìm đường (Routing) A → B** | Không (chỉ xem/theo GPX) | Hạn chế (chỉ khoảng cách ngắn) | **Mạnh mẽ** (nhờ điện thoại) | **Mạnh mẽ** (qua App BLE) |
| **Độ phức tạp phát triển** | Trung bình | Cao (cần tool PC + renderer) | Trung bình (cần viết App Mobile) | Cao (toàn diện nhất) |

---

## 3. Nghiên cứu Sâu các Thành phần Sống còn của một Sản phẩm Thực tế

Để biến JC2432W328 từ một "bản demo DIY" thành một **sản phẩm hoàn chỉnh đáng tin cậy**, cần giải quyết triệt để 6 bài toán kỹ thuật sau:

### 3.1. Định vị, Hướng quay (Heading) & Ghép nối Ngoại vi trên Chân trống
Trên JC2432W328C, phần lớn GPIO đã được nối sẵn cho TFT, SD, Touch I²C, Audio, LDR và RGB LED. Khi mở rộng phần cứng cần quy hoạch chân cực kỳ chuẩn xác:
- **Kết nối Module GPS (UART 9600–115200 bps — khuyến nghị u-blox M8N / M10 hoặc ATGM336H)**:
  - Có thể tận dụng các chân trên cổng mở rộng JST (hoặc giải phóng chân RGB LED `GPIO 16, 17` nếu không dùng đèn LED màu, hoặc dùng `GPIO 22` / chân mở rộng tùy revision PCB thực tế của bạn).
  - *Vấn đề GPS khi đứng yên*: GPS chỉ tính được góc hướng di chuyển (*Course Over Ground*) khi vận tốc `> 3–5 km/h`. Nếu người dùng đứng yên ở ngã tư để xem bản đồ, bản đồ sẽ bị quay loạn nếu không có thuật toán khóa góc (*Heading Freeze below speed threshold*) hoặc gắn thêm **La bàn số từ kế I²C (QMC5883L / BMM150)** chung bus I²C với cảm ứng CST820 (`SDA=33, SCL=32`)!

### 3.2. Khả năng Hiển thị Ngoài trời & Tương tác Người dùng (UI/UX trên màn 2.8" 240×320)
- **Độ tương phản dưới nắng gắt**: Màn hình 2.8" phổ thông của CYD có độ sáng khoảng `250–350 nits`, khi ra nắng trưa sẽ bị lóa nếu dùng bảng màu bản đồ nhạt giống Google Maps mặc định (xám nhạt trên nền trắng).
  - *Giải pháp sản phẩm*: Thiết kế **High-Contrast Outdoor Palette** (nền trắng tinh hoặc vàng kem nhạt, đường chính viền đen đậm hoặc xanh đậm, lộ trình màu đỏ tươi/tím magenta dày `4–6 px`, chữ in đậm có viền halo trắng/đen). Ban đêm tự động đọc cảm biến `LDR (GPIO 34)` để chuyển sang nền Đen/Xanh đen thẫm và hạ PWM `GPIO 27`.
- **Thiết kế vùng chạm (Touch Targets) cho màn 2.8 inch**:
  - Kích thước hiển thị vật lý của màn 2.8" chỉ khoảng `43.2 mm × 57.6 mm`. Các nút bấm trên màn hình (Zoom `+/-`, định vị lại `Re-center`, Menu) phải có kích thước tối thiểu **`40 × 40 px` (~7.2 mm)** ở các góc màn hình để bấm chính xác khi xe rung hoặc đang di chuyển.
- **Hiển thị Tiếng Việt có dấu**:
  - Bộ dấu tiếng Việt (UTF-8 như *Đường Nguyễn Huệ, Quận 1*) nếu dùng font bitmap đầy đủ nhiều cỡ chữ sẽ tốn Flash. Nên nhúng 2 bộ font bitmap nén RLE (12px cho tên đường phụ, 16px bold cho đường chính/HUD) chỉ chứa bảng mã ASCII + Latin Extended tiếng Việt (~25–40 KB Flash).

### 3.3. Cập nhật Bản đồ & Trải nghiệm Cài đặt của Người dùng Cuối
Một sản phẩm thực thụ không thể bắt người dùng chạy script Python phức tạp:
- **Phương án 1 (Thẻ SD)**: Cắm thẻ nhớ vào máy tính/điện thoại chép 1 file vùng bản đồ tải sẵn (ví dụ `vietnam_south.map`, `hanoi.map`).
- **Phương án 2 (Wi-Fi On-Demand khi ở nhà)**: Bật chế độ *"Tải bản đồ qua Wi-Fi"* trong Menu Cài đặt (lúc này tạm tắt BLE để dồn toàn bộ RAM cho Wi-Fi HTTPS/HTTP), cho phép tải gói bản đồ khu vực hoặc cập nhật Firmware OTA trực tiếp từ server về thẻ MicroSD.

### 3.4. Quản lý Năng lượng, Nhiệt độ & Đóng vỏ Cơ khí (Enclosure)
- **Dòng tiêu thụ ước tính**:
  - ESP32 (240 MHz + BLE) ~ `70–110 mA`
  - Đèn nền TFT 100% độ sáng ~ `50–80 mA`
  - Thẻ MicroSD (khi đọc ngắt quãng) ~ `15–40 mA`
  - Module GPS M10 (nếu có) ~ `20–30 mA`
  - **Tổng cộng**: Khoảng **`150–250 mA`** (nếu tối ưu hạ xung nhịp động khi đứng yên và giảm PWM đèn nền thì còn ~`100–140 mA`). Với viên pin LiPo `1500 mAh`, thiết bị hoạt động liên tục được **`6 – 11 tiếng`**.
- **Lưu ý cực kỳ quan trọng về Mạch Sạc Pin trên JC2432W328**: Cần kiểm tra đúng revision PCB thực tế của bạn xem IC sạc LiPo đã được hàn sẵn đầy đủ và dòng sạc đặt bao nhiêu mA, cũng như khả năng chống nước/bụi (IP65 nếu gắn xe máy/xe đạp) khi lộ khe thẻ SD và cổng USB-C.

---

## 4. Lộ trình Phát triển Đề xuất (Sau khi chốt Yêu cầu Sản phẩm)

1. **Giai đoạn 1 — Khảo sát & Khởi tạo Phần cứng Chuẩn (Hardware Bring-up)**: Xác nhận biến thể board (`C` hay `R`), kiểm tra bus đôi `HSPI` (Display DMA) + `VSPI` (MicroSD benchmark tốc độ đọc), test cảm ứng, LDR, PWM đèn nền, Audio DAC.
2. **Giai đoạn 2 — Thiết kế Định dạng Bản đồ & Công cụ Đóng gói (Map Pipeline)**: Xây dựng tool chuyển đổi dữ liệu bản đồ sang file đóng gói `.pak` tối ưu chỉ mục không gian và bảng màu High-Contrast.
3. **Giai đoạn 3 — Xây dựng Map Rendering Engine (No-PSRAM Strip DMA)**: Đạt mục tiêu kéo/trượt cảm ứng mượt mà, thu phóng nhiều mức zoom, hiển thị nhãn tiếng Việt rõ nét trong ngân sách `< 80 KB RAM`.
4. **Giai đoạn 4 — Tích hợp Định vị (GPS / BLE Companion) & Giao diện HUD**: Lớp phủ lộ trình, mũi tên dẫn đường, tốc độ, âm báo rẽ, ghi nhật ký GPX.
5. **Giai đoạn 5 — Hoàn thiện Sản phẩm**: Quản lý pin/ngủ sâu (Sleep), cập nhật OTA/Wi-Fi Map Manager, đóng gói cơ khí.
