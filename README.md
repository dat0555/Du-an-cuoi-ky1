# Hệ Thống Báo Cháy & Cảnh Báo Sớm Thông Minh

![Phần cứng](https://img.shields.io/badge/Ph%E1%BA%A7n%20c%E1%BB%A9ng-ESP32-red)
![Framework](https://img.shields.io/badge/Framework-Arduino-orange)
![Hiển thị](https://img.shields.io/badge/Hi%E1%BB%83n%20th%E1%BB%8B-LCD%20I2C%2016x2-blue)
![MQTT](https://img.shields.io/badge/MQTT-EMQX-green)
![Dashboard](https://img.shields.io/badge/Dashboard-Node--RED-darkred)

---

## 1. Thông Tin Đề Tài

- **Tên đề tài:** Hệ Thống Báo Cháy & Cảnh Báo Sớm Thông Minh
- **Môn học:** Hệ thống nhúng & IoT
- **Sinh viên thực hiện:** Lê Văn Đạt
- **MSSV:** 23001592
- **Lớp:** K68 Kỹ thuật điện tử và tin học
- **Giảng viên môn học:** *(điền tên giảng viên)*
- **Kho lưu trữ:** https://github.com/dat0555/Du-an-cuoi-ky1
- **Video Demo:** *(đang cập nhật link)*

---

## 2. Tổng Quan Dự Án

Đề tài xây dựng một thiết bị cảnh báo cháy và rò rỉ khí gas sử dụng vi điều khiển ESP32. Thiết bị đọc cảm biến lửa, cảm biến khí MQ-2 và cảm biến nhiệt độ, độ ẩm DHT11, sau đó tự động cảnh báo và kích hoạt cơ cấu chấp hành tương ứng.

Hệ thống phản ứng theo 3 tình huống:

| Tình huống | Phản ứng | Trạng thái trên LCD |
|---|---|---|
| Phát hiện lửa | Bật bơm nước, còi, LED | `LUA` |
| Phát hiện khí gas | Bật quạt hút, còi, LED | `GAS` |
| Có cả lửa và gas | Bật bơm, quạt, còi, LED | `L+G` |

Việc phát hiện và xử lý diễn ra ngay trên thiết bị. Đồng thời, ESP32 gửi dữ liệu qua Wi-Fi bằng giao thức MQTT lên broker EMQX để người dùng giám sát từ xa trên Node-RED Dashboard.

---

## 3. Đặt Bài Toán & Nhu Cầu Thực Tế

### 3.1. Các vấn đề tồn tại

- **Cảnh báo thụ động:** Nhiều thiết bị báo cháy gia dụng chỉ phát âm thanh, không tự xử lý khi không có người ở nhà.
- **Báo động giả:** Tín hiệu analog dao động do nhiễu; cảm biến MQ-2 cho giá trị chưa ổn định khi mới cấp nguồn.
- **Thiếu thông tin tại chỗ:** Người dùng nghe còi nhưng không biết là do lửa hay do khí gas.
- **Khó theo dõi từ xa:** Người dùng đi vắng không nhận được thông báo.

### 3.2. Mục tiêu giải pháp

- Giảm nhiễu bằng cách lấy trung bình 10 mẫu ADC cho mỗi lần đọc.
- Bỏ qua tín hiệu gas trong 20 giây đầu để cảm biến MQ-2 làm nóng.
- Tự động bật bơm khi có lửa, bật quạt khi có gas.
- Hiển thị rõ loại nguy hiểm, nhiệt độ, độ ẩm và giá trị cảm biến trên LCD.
- Giám sát từ xa qua MQTT và Node-RED Dashboard.
- Sử dụng linh kiện phổ biến, chi phí thấp, dễ lắp ráp.

---

## 4. Kiến Trúc Hệ Thống & Sơ Đồ Khối

### 4.1. Sơ đồ khối

```mermaid
flowchart LR
    subgraph IN["📡 CẢM BIẾN"]
        F["🔥 Cảm biến lửa"]
        G["💨 MQ-2 khí gas"]
        D["🌡️ DHT11"]
    end

    E["🧠 ESP32<br/>Xử lý trung tâm"]

    subgraph OUT["⚙️ CẢNH BÁO & CHẤP HÀNH"]
        L["📟 LCD I2C 16x2"]
        B["🔔 Còi và LED"]
        DR["🔌 Driver L298N"]
        Q["🌀 Quạt hút"]
        P["💧 Bơm nước"]
    end

    subgraph NET["☁️ GIÁM SÁT TỪ XA"]
        M["MQTT Broker<br/>EMQX"]
        N["Node-RED<br/>Dashboard"]
        U["👤 Người dùng"]
    end

    F --> E
    G --> E
    D --> E
    E --> L
    E --> B
    E --> DR
    DR --> Q
    DR --> P
    E ==>|"Wi-Fi / MQTT"| M
    M ==> N
    N ==> U

    classDef sensor fill:#e3f2fd,stroke:#1976d2,color:#0d47a1
    classDef cpu fill:#fff3e0,stroke:#ef6c00,stroke-width:3px,color:#e65100
    classDef out fill:#ffebee,stroke:#c62828,color:#b71c1c
    classDef cloud fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    class F,G,D sensor
    class E cpu
    class L,B,DR,Q,P out
    class M,N,U cloud
```

### 4.2. Lưu đồ thuật toán

```mermaid
flowchart TD
    A(["▶️ Bắt đầu"]) --> B["Khởi tạo chân, DHT11, LCD<br/>Tắt còi, LED, quạt, bơm<br/>Kết nối Wi-Fi và MQTT"]
    B --> C["Đọc DHT11 (mỗi 2 giây)"]
    C --> D["Đọc cảm biến lửa và gas<br/>Lấy trung bình 10 mẫu"]
    D --> E{"🔥 Có lửa?"}
    E -->|Có| E1["Bật bơm"]
    E -->|Không| E2["Tắt bơm"]
    E1 --> W{"Đã qua<br/>20 giây làm nóng?"}
    E2 --> W
    W -->|Chưa| G2["Tắt quạt"]
    W -->|Rồi| G{"💨 Gas vượt ngưỡng?"}
    G -->|Có| G1["Bật quạt"]
    G -->|Không| G2
    G1 --> H{"Có lửa hoặc gas?"}
    G2 --> H
    H -->|Có| H1["🚨 Bật còi và LED"]
    H -->|Không| H2["✅ Tắt còi và LED"]
    H1 --> I["Cập nhật LCD (mỗi 500 ms)"]
    H2 --> I
    I --> J["Gửi dữ liệu lên MQTT<br/>Ghi log Serial"]
    J --> C

    classDef start fill:#ede7f6,stroke:#5e35b1,color:#311b92
    classDef step fill:#e3f2fd,stroke:#1976d2,color:#0d47a1
    classDef ask fill:#fff8e1,stroke:#f9a825,color:#5d4037
    classDef danger fill:#ffebee,stroke:#c62828,color:#b71c1c
    classDef safe fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    class A start
    class B,C,D,I,J step
    class E,W,G,H ask
    class E1,G1,H1 danger
    class E2,G2,H2 safe
```

---

## 5. Tính Năng Kỹ Thuật Nổi Bật

- **Lọc nhiễu ADC:** Hàm `readAvg()` lấy trung bình 10 mẫu, mỗi mẫu cách nhau 2 ms.
- **Làm nóng MQ-2:** Trong `GAS_WARMUP_MS = 20000` ms đầu, hệ thống không báo gas. Cảm biến lửa vẫn hoạt động bình thường.
- **Hỗ trợ nhiều loại cảm biến lửa:** Cờ `FIRE_INVERT` cho phép dùng cảm biến có giá trị tăng hoặc giảm khi gặp lửa.
- **Điều khiển độc lập hai cơ cấu:** Bơm phụ thuộc tín hiệu lửa, quạt phụ thuộc tín hiệu gas.
- **Định thời bằng `millis()`:** DHT11 đọc mỗi 2 giây, LCD cập nhật mỗi 500 ms.
- **Giám sát từ xa:** Dữ liệu được gửi qua MQTT và hiển thị trên Node-RED Dashboard.
- **Xử lý lỗi đọc DHT11:** Nếu đọc lỗi, hệ thống giữ giá trị hợp lệ gần nhất; nếu chưa từng đọc được thì hiển thị `--`.

---

## 6. Danh Mục Phần Cứng & Sơ Đồ Đấu Nối GPIO

### 6.1. Bảng linh kiện

| Linh kiện | Thông số | Số lượng | Vai trò |
|---|---|---|---|
| ESP32 DevKit | Lõi kép, Wi-Fi, ADC 12-bit | 1 | Điều khiển trung tâm |
| Cảm biến lửa hồng ngoại | Ngõ ra analog AO | 1 | Phát hiện ngọn lửa |
| Cảm biến MQ-2 | Ngõ ra analog AO, nguồn 5V | 1 | Phát hiện khí gas, khói |
| DHT11 | 0–50°C, 20–90% RH | 1 | Đo nhiệt độ, độ ẩm |
| LCD 16x2 + module I2C | Địa chỉ 0x27 | 1 | Hiển thị thông tin |
| Còi chủ động (active buzzer) | Kích bằng mức HIGH | 1 | Cảnh báo âm thanh |
| LED báo động | Kèm điện trở hạn dòng | 1 | Cảnh báo ánh sáng |
| Module driver động cơ (L298N) | 4 ngõ vào IN1–IN4 | 1 | Lái quạt và bơm |
| Quạt DC | Theo nguồn của driver | 1 | Hút khí, thông gió |
| Bơm nước mini DC | Theo nguồn của driver | 1 | Phun nước dập lửa |

### 6.2. Sơ đồ kết nối

```mermaid
flowchart LR
    F["🔥 Cảm biến lửa"] -->|"AO → GPIO 35"| E
    G["💨 MQ-2"] -->|"AO"| R["Cầu phân áp<br/>10kΩ / 18kΩ"]
    R -->|"GPIO 34"| E
    D["🌡️ DHT11"] -->|"DATA → GPIO 13"| E

    E["🧠 ESP32"]

    E -->|"SDA 21, SCL 22"| L["📟 LCD I2C"]
    E -->|"GPIO 18"| B["🔔 Còi"]
    E -->|"GPIO 23 + 220Ω"| LED["🔴 LED"]
    E -->|"IN1 = 26, IN2 = 25"| DR["🔌 L298N"]
    E -->|"IN3 = 33, IN4 = 32"| DR
    DR -->|"OUT1, OUT2"| Q["🌀 Quạt"]
    DR -->|"OUT3, OUT4"| P["💧 Bơm"]
    PW["🔋 Nguồn động cơ"] --> DR

    classDef sensor fill:#e3f2fd,stroke:#1976d2,color:#0d47a1
    classDef cpu fill:#fff3e0,stroke:#ef6c00,stroke-width:3px,color:#e65100
    classDef out fill:#ffebee,stroke:#c62828,color:#b71c1c
    classDef power fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
    class F,G,D sensor
    class E cpu
    class L,B,LED,DR,Q,P out
    class R,PW power
```

### 6.3. Bảng phân bổ chân GPIO

| Thiết bị | Chân GPIO | Chế độ | Chức năng |
|---|---|---|---|
| Cảm biến lửa (AO) | 35 | Analog input | Đọc cường độ tín hiệu lửa |
| Cảm biến MQ-2 (AO) | 34 | Analog input | Đọc nồng độ khí (giá trị thô) |
| DHT11 | 13 | 1-Wire | Nhiệt độ, độ ẩm |
| LCD SDA | 21 | I2C | Dữ liệu |
| LCD SCL | 22 | I2C | Xung nhịp |
| Còi | 18 | Output | Cảnh báo âm thanh |
| LED báo động | 23 | Output | Cảnh báo ánh sáng |
| Quạt IN1 (`FAN_A`) | 26 | Output | HIGH khi bật quạt |
| Quạt IN2 (`FAN_B`) | 25 | Output | Giữ LOW |
| Bơm IN3 (`PUMP_A`) | 33 | Output | HIGH khi bật bơm |
| Bơm IN4 (`PUMP_B`) | 32 | Output | Giữ LOW |

**Lưu ý đấu nối:**
- GPIO 34 và 35 chỉ làm được ngõ vào và thuộc ADC1, vẫn đọc được khi bật Wi-Fi.
- ESP32 chỉ chịu tối đa 3.3V ở chân vào. MQ-2 cấp nguồn 5V cần **cầu phân áp** trên chân AO (10kΩ nối tiếp, 18kΩ xuống GND).
- Quạt và bơm dùng nguồn riêng đủ dòng, **nối chung GND** với ESP32.

### 6.4. Hình ảnh phần cứng thực tế

*(Chèn ảnh chụp mạch: góc nhìn từ trên, cụm cảm biến, LCD, quạt và bơm. Ví dụ: `docs/images/hardware_top.jpg`)*

---

## 7. Giao Diện Điều Khiển & Giám Sát

### 7.1. Màn hình LCD 16x2

```text
┌────────────────┐
│T:28C H:70% OK  │   Dòng 1: nhiệt độ, độ ẩm, trạng thái
│F:3200 G:350    │   Dòng 2: giá trị ADC lửa (F) và gas (G)
└────────────────┘
```

*(Các số trong khung chỉ để minh họa bố cục.)*

| Ký hiệu | Ý nghĩa |
|---|---|
| `..` | MQ-2 đang làm nóng |
| `OK` | Bình thường |
| `LUA` | Phát hiện lửa |
| `GAS` | Phát hiện khí gas |
| `L+G` | Phát hiện cả lửa và gas |

### 7.2. Serial Monitor (115200 baud)

```text
T: <nhiệt độ> | H: <độ ẩm> | Lua(AO): <ADC> | Gas(AO): <ADC> | Lua: <0/1> | Gas: <0/1>
```

### 7.3. Giám sát từ xa qua MQTT và Node-RED

<!-- Đối chiếu tên topic với code và flow thực tế -->

| Topic MQTT | Nội dung |
|---|---|
| `baochay/telemetry` | Nhiệt độ, độ ẩm, giá trị lửa và gas |
| `baochay/alarm` | Trạng thái cảnh báo |

Node-RED đăng ký (subscribe) các topic trên và hiển thị số liệu, trạng thái cảnh báo trên Dashboard.

```mermaid
sequenceDiagram
    participant E as ESP32
    participant M as EMQX Broker
    participant N as Node-RED
    participant U as Người dùng
    E->>M: Publish dữ liệu cảm biến
    M->>N: Chuyển tiếp dữ liệu
    N->>U: Hiển thị Dashboard
    E->>M: Publish trạng thái cảnh báo
    M->>N: Chuyển tiếp cảnh báo
    N->>U: Hiển thị cảnh báo
```

*(Chèn ảnh chụp Node-RED Dashboard và flow tại đây.)*

---

## 8. Cấu Trúc Mã Nguồn & Công Nghệ Sử Dụng

### 8.1. Cấu trúc thư mục

```text
Du-an-cuoi-ky1/
├── BaoChay/
│   └── BaoChay.ino      # Chương trình chính
├── nodered-flow.json    # Flow Node-RED
├── docs/
│   └── images/          # Ảnh phần cứng
└── README.md            # Báo cáo dự án
```

### 8.2. Các hàm chính

| Hàm | Chức năng |
|---|---|
| `setup()` | Cấu hình chân, khởi tạo DHT11, I2C, LCD |
| `loop()` | Đọc cảm biến, xử lý cảnh báo, hiển thị |
| `readAvg(pin)` | Đọc ADC trung bình 10 lần |
| `fanOn()` / `fanOff()` | Bật, tắt quạt |
| `pumpOn()` / `pumpOff()` | Bật, tắt bơm |

### 8.3. Công nghệ và thư viện

- **Ngôn ngữ:** C++ trên nền Arduino.
- **Môi trường:** Arduino IDE.
- **Thư viện:** `DHT sensor library` (Adafruit), `Adafruit Unified Sensor`, `LiquidCrystal I2C`, `Wire`, `WiFi`, `PubSubClient`.
- **Giao thức và giám sát:** MQTT, EMQX Broker, Node-RED Dashboard.

---

## 9. Hướng Dẫn Cài Đặt, Biên Dịch & Triển Khai

1. Cài Arduino IDE và gói board **esp32** trong Boards Manager.
2. Cài các thư viện ở mục 8.3 trong Library Manager.
3. Đấu nối phần cứng theo mục 6.2 và 6.3.
4. Mở file `.ino`, chọn board **ESP32 Dev Module** và đúng cổng COM.
5. Nhấn **Upload**, sau đó mở Serial Monitor ở tốc độ **115200**.
6. Hiệu chỉnh ngưỡng:
   - Ghi lại giá trị `F` và `G` ở điều kiện bình thường.
   - Đưa nguồn thử lại gần cảm biến và ghi lại giá trị mới.
   - Chọn `FIRE_THRESHOLD`, `GAS_THRESHOLD` nằm giữa hai mức.
   - Nếu giá trị lửa **tăng** khi có lửa, đặt `FIRE_INVERT = true`.

Giá trị mặc định: `FIRE_THRESHOLD = 1500`, `GAS_THRESHOLD = 700`.

**Cấu hình MQTT và Node-RED:**

1. Điền tên Wi-Fi, mật khẩu, địa chỉ broker và tài khoản MQTT vào chương trình. Không đưa mật khẩu thật lên GitHub.
2. Cài Node-RED và gói `node-red-dashboard`.
3. Import file `nodered-flow.json`, cấu hình node `mqtt-broker`, nhấn **Deploy**.
4. Mở Dashboard tại `http://<địa-chỉ-node-red>:1880/ui`.

---

## 10. Kết Quả Kiểm Thử

*Cột "Kết quả mong đợi" được suy ra theo thiết kế. Cột "Kết quả thực tế" điền sau khi chạy thử.*

| Mã TC | Kịch bản | Thao tác | Kết quả mong đợi | Kết quả thực tế | Đánh giá |
|---|---|---|---|---|---|
| TC-01 | Khởi động | Cấp nguồn | LCD báo đang khởi động, còi, LED, quạt, bơm tắt | | [ ] |
| TC-02 | Làm nóng MQ-2 | Quan sát 20 giây đầu | LCD hiện `..`, không báo gas | | [ ] |
| TC-03 | Bình thường | Không có lửa, gas | LCD hiện `OK`, đầu ra tắt | | [ ] |
| TC-04 | Phát hiện lửa | Đưa bật lửa đang cháy trước cảm biến | Bơm, còi, LED bật; LCD hiện `LUA` | | [ ] |
| TC-05 | Phát hiện gas | Đưa nguồn gas lượng nhỏ gần MQ-2, **không có lửa** | Quạt, còi, LED bật; LCD hiện `GAS` | | [ ] |
| TC-06 | Lửa và gas | Kích hoạt cả hai cảm biến (đặt tách xa nhau) | Bơm, quạt, còi, LED bật; LCD hiện `L+G` | | [ ] |
| TC-07 | Hết nguy hiểm | Đưa nguồn thử ra xa | Đầu ra tự tắt khi giá trị qua lại ngưỡng | | [ ] |
| TC-08 | Lỗi DHT11 | Khởi động khi chưa cắm DHT11 | LCD hiện `--`, phần báo cháy vẫn chạy | | [ ] |
| TC-09 | Log Serial | Mở Serial Monitor | In đủ nhiệt độ, độ ẩm, ADC, trạng thái | | [ ] |
| TC-10 | Kết nối MQTT | Cấp nguồn khi có Wi-Fi | ESP32 kết nối broker, dữ liệu xuất hiện trên topic | | [ ] |
| TC-11 | Node-RED Dashboard | Kích hoạt cảm biến | Dashboard cập nhật giá trị và cảnh báo | | [ ] |
| TC-12 | Mất mạng | Tắt Wi-Fi rồi thử cảm biến | Còi, LED, quạt, bơm vẫn hoạt động | | [ ] |

**An toàn khi thử:** không để nguồn lửa gần nguồn gas; thử ở nơi thoáng; giữ nước cách xa mạch điện.

---

## 11. Bảng Thông Số Kỹ Thuật

| Thông số | Giá trị | Ghi chú |
|---|---|---|
| Vi điều khiển | ESP32 | |
| Độ phân giải ADC | 12-bit (0–4095) | `analogReadResolution(12)` |
| Số mẫu lọc | 10 mẫu, cách 2 ms | Hàm `readAvg()` |
| Chu kỳ vòng lặp | Khoảng 90 ms trở lên | Ước tính từ các lệnh `delay`, chưa đo |
| Chu kỳ đọc DHT11 | 2 giây | |
| Chu kỳ cập nhật LCD | 500 ms | |
| Thời gian làm nóng MQ-2 | 20 giây | |
| Ngưỡng lửa | 1500 | Cần hiệu chỉnh |
| Ngưỡng gas | 700 | Giá trị ADC, không phải ppm |
| Giao tiếp LCD | I2C, địa chỉ 0x27 | SDA 21, SCL 22 |

---

## 12. Khả Năng Ứng Dụng & Lộ Trình Phát Triển

### 12.1. Khả năng ứng dụng

- Mô hình cảnh báo sớm cho khu bếp, phòng trọ.
- Mô hình giám sát kho hàng, xưởng nhỏ.
- Thiết bị thực hành môn Hệ thống nhúng và IoT.

### 12.2. Hạn chế hiện tại

- Phần giám sát từ xa phụ thuộc vào Wi-Fi và broker.
- Chưa có vùng trễ (hysteresis) nên đầu ra có thể bật tắt liên tục khi giá trị dao động quanh ngưỡng.
- Nếu DHT11 hỏng giữa chừng, LCD vẫn hiện giá trị cũ.
- Nhiệt độ mới chỉ để hiển thị, chưa tham gia quyết định báo cháy.
- Thời gian làm nóng 20 giây là mức rút gọn, MQ-2 cần lâu hơn để ổn định.
- Đây là mô hình học tập, chưa đạt chuẩn thiết bị an toàn. Quạt dùng động cơ thường có thể phát tia lửa trong môi trường gas, và có thể làm lửa lan nhanh khi đang cháy.

### 12.3. Hướng phát triển

**Ngắn hạn**
- [ ] Gửi cảnh báo qua Telegram Bot.
- [ ] Điều khiển quạt, bơm và chỉnh ngưỡng từ Node-RED.
- [ ] Thêm vùng trễ và xác nhận nhiều lần trước khi báo động.
- [ ] Bảo mật kết nối bằng MQTT qua TLS.

**Dài hạn**
- [ ] Lưu lịch sử dữ liệu vào cơ sở dữ liệu (InfluxDB) để vẽ xu hướng.
- [ ] Kết nối nhiều thiết bị ở nhiều phòng trên một Dashboard.
- [ ] Cập nhật firmware từ xa (OTA).
- [ ] Ứng dụng học máy phân biệt cháy thật và báo động giả.
- [ ] Thêm van ngắt gas, rơ-le ngắt điện, pin dự phòng và vỏ hộp bảo vệ.

---

## 13. Tài Liệu Tham Khảo

1. Espressif Systems, [ESP32 Series Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf).
2. Espressif Systems, [Arduino-ESP32 Documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/).
3. Hanwei Electronics, [MQ-2 Gas Sensor Datasheet](https://www.pololu.com/file/0J309/MQ2.pdf).
4. STMicroelectronics, [L298 Dual Full-Bridge Driver Datasheet](https://www.st.com/resource/en/datasheet/l298.pdf).
5. Adafruit, [DHT Sensor Library](https://github.com/adafruit/DHT-sensor-library).
6. J. Rickman, [LiquidCrystal_I2C Library](https://github.com/johnrickman/LiquidCrystal_I2C).
7. N. O'Leary, [PubSubClient Library](https://github.com/knolleary/pubsubclient).
8. OASIS, [MQTT Version 3.1.1](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html).
9. EMQ Technologies, [EMQX Documentation](https://docs.emqx.com/).
10. OpenJS Foundation, [Node-RED Documentation](https://nodered.org/docs/).
11. [node-red-dashboard](https://flows.nodered.org/node/node-red-dashboard).
