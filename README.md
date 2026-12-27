# Hệ Thống Báo Cháy & Cảnh Báo Sớm Thông Minh

![Phần cứng](https://img.shields.io/badge/Ph%E1%BA%A7n%20c%E1%BB%A9ng-ESP32-red)
![Framework](https://img.shields.io/badge/Framework-Arduino-orange)
![Hiển thị](https://img.shields.io/badge/Hi%E1%BB%83n%20th%E1%BB%8B-LCD%20I2C%2016x2-blue)
![Dự kiến](https://img.shields.io/badge/D%E1%BB%B1%20ki%E1%BA%BFn-MQTT%20%2B%20Node--RED-lightgrey)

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

Toàn bộ việc phát hiện và xử lý diễn ra ngay trên thiết bị, không phụ thuộc vào mạng Internet. Phần giám sát từ xa qua MQTT, Node-RED và Telegram là hướng mở rộng, chưa có trong phiên bản firmware hiện tại.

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
- Sử dụng linh kiện phổ biến, chi phí thấp, dễ lắp ráp.

---

## 4. Kiến Trúc Hệ Thống & Sơ Đồ Khối

### 4.1. Sơ đồ khối

```mermaid
flowchart TB
    subgraph IN["Khối Cảm Biến"]
        F["Cảm biến lửa<br/>GPIO 35"]
        G["MQ-2 khí gas<br/>GPIO 34"]
        D["DHT11<br/>GPIO 13"]
    end

    subgraph CPU["Khối Xử Lý"]
        E["ESP32<br/>ADC 12-bit, lọc 10 mẫu"]
    end

    subgraph OUT["Khối Đầu Ra"]
        L["LCD I2C 16x2<br/>GPIO 21, 22"]
        B["Còi - GPIO 18<br/>LED - GPIO 23"]
        DR["Driver động cơ<br/>GPIO 26, 25, 33, 32"]
        Q["Quạt hút"]
        P["Bơm nước"]
    end

    subgraph NET["Hướng Mở Rộng (chưa triển khai)"]
        M["MQTT Broker EMQX"]
        N["Node-RED Dashboard"]
        T["Telegram"]
    end

    F -->|Analog| E
    G -->|Analog| E
    D -->|1-Wire| E
    E -->|I2C| L
    E --> B
    E --> DR
    DR --> Q
    DR --> P
    E -.->|Wi-Fi| M
    M -.-> N
    N -.-> T
```

### 4.2. Lưu đồ hoạt động

```mermaid
flowchart TD
    A(["Khởi động"]) --> B["Tắt toàn bộ đầu ra<br/>Khởi tạo DHT11, LCD"]
    B --> C["Đọc DHT11 (mỗi 2 giây)"]
    C --> D["Đọc cảm biến lửa và gas<br/>(trung bình 10 mẫu)"]
    D --> E{"Có lửa?"}
    E -->|Có| E1["Bật bơm"]
    E -->|Không| E2["Tắt bơm"]
    E1 --> G{"Có gas?<br/>(chỉ xét sau 20 giây)"}
    E2 --> G
    G -->|Có| G1["Bật quạt"]
    G -->|Không| G2["Tắt quạt"]
    G1 --> H{"Có lửa hoặc gas?"}
    G2 --> H
    H -->|Có| H1["Bật còi, LED"]
    H -->|Không| H2["Tắt còi, LED"]
    H1 --> I["Cập nhật LCD (mỗi 500 ms)<br/>Ghi log Serial"]
    H2 --> I
    I --> C
```

---

## 5. Tính Năng Kỹ Thuật Nổi Bật

- **Lọc nhiễu ADC:** Hàm `readAvg()` lấy trung bình 10 mẫu, mỗi mẫu cách nhau 2 ms.
- **Làm nóng MQ-2:** Trong `GAS_WARMUP_MS = 20000` ms đầu, hệ thống không báo gas. Cảm biến lửa vẫn hoạt động bình thường.
- **Hỗ trợ nhiều loại cảm biến lửa:** Cờ `FIRE_INVERT` cho phép dùng cảm biến có giá trị tăng hoặc giảm khi gặp lửa.
- **Điều khiển độc lập hai cơ cấu:** Bơm phụ thuộc tín hiệu lửa, quạt phụ thuộc tín hiệu gas.
- **Định thời bằng `millis()`:** DHT11 đọc mỗi 2 giây, LCD cập nhật mỗi 500 ms.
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

### 6.2. Bảng phân bổ chân GPIO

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
- ESP32 chỉ chịu tối đa 3.3V ở chân vào. MQ-2 cấp nguồn 5V cần **cầu phân áp** trên chân AO.
- Quạt và bơm dùng nguồn riêng đủ dòng, **nối chung GND** với ESP32.

### 6.3. Hình ảnh phần cứng thực tế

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

### 7.3. Giám sát từ xa (thiết kế dự kiến, chưa triển khai)

| Topic MQTT dự kiến | Nội dung |
|---|---|
| `baochay/telemetry` | Nhiệt độ, độ ẩm, giá trị lửa và gas |
| `baochay/alarm` | Trạng thái cảnh báo |

Node-RED Dashboard sẽ hiển thị đồng hồ đo, biểu đồ và gửi tin nhắn Telegram khi có cảnh báo.

---

## 8. Cấu Trúc Mã Nguồn & Công Nghệ Sử Dụng

### 8.1. Cấu trúc thư mục

```text
Du-an-cuoi-ky1/
├── BaoChay/
│   └── BaoChay.ino      # Chương trình chính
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
- **Thư viện:** `DHT sensor library` (Adafruit), `Adafruit Unified Sensor`, `LiquidCrystal I2C`, `Wire`.

---

## 9. Hướng Dẫn Cài Đặt, Biên Dịch & Triển Khai

1. Cài Arduino IDE và gói board **esp32** trong Boards Manager.
2. Cài các thư viện ở mục 8.3 trong Library Manager.
3. Đấu nối phần cứng theo bảng ở mục 6.2.
4. Mở file `.ino`, chọn board **ESP32 Dev Module** và đúng cổng COM.
5. Nhấn **Upload**, sau đó mở Serial Monitor ở tốc độ **115200**.
6. Hiệu chỉnh ngưỡng:
   - Ghi lại giá trị `F` và `G` ở điều kiện bình thường.
   - Đưa nguồn thử lại gần cảm biến và ghi lại giá trị mới.
   - Chọn `FIRE_THRESHOLD`, `GAS_THRESHOLD` nằm giữa hai mức.
   - Nếu giá trị lửa **tăng** khi có lửa, đặt `FIRE_INVERT = true`.

Giá trị mặc định: `FIRE_THRESHOLD = 1500`, `GAS_THRESHOLD = 700`.

---

## 10. Kết Quả Kiểm Thử

*Cột "Kết quả mong đợi" được suy ra từ chương trình. Cột "Kết quả thực tế" điền sau khi chạy thử.*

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

- Chưa có kết nối mạng và thông báo từ xa.
- Chưa có vùng trễ (hysteresis) nên đầu ra có thể bật tắt liên tục khi giá trị dao động quanh ngưỡng.
- Nếu DHT11 hỏng giữa chừng, LCD vẫn hiện giá trị cũ.
- Nhiệt độ mới chỉ để hiển thị, chưa tham gia quyết định báo cháy.
- Thời gian làm nóng 20 giây là mức rút gọn, MQ-2 cần lâu hơn để ổn định.
- Đây là mô hình học tập, chưa đạt chuẩn thiết bị an toàn. Quạt dùng động cơ thường có thể phát tia lửa trong môi trường gas, và có thể làm lửa lan nhanh khi đang cháy.

### 12.3. Lộ trình phát triển

- [ ] Kết nối Wi-Fi, gửi dữ liệu qua MQTT lên EMQX.
- [ ] Xây dựng Node-RED Dashboard và cảnh báo Telegram.
- [ ] Thêm vùng trễ và xác nhận nhiều lần trước khi báo động.
- [ ] Kết hợp ngưỡng nhiệt độ để giảm báo động giả.
- [ ] Thêm van ngắt gas, rơ-le ngắt điện.
- [ ] Bổ sung nguồn dự phòng và vỏ hộp bảo vệ.
