# Hệ Thống Báo Cháy & Cảnh Báo Sớm Thông Minh

*Môn học:* Hệ thống nhúng & IoT  
- **Sinh viên thực hiện:** Lê Văn Đạt  
- **MSSV:** 23001592  
- **Lớp:** K68 Kỹ thuật điện tử và tin học  
- **Kho lưu trữ:** [dat0555/Du-an-cuoi-ky1](https://github.com/dat0555/Du-an-cuoi-ky1)  
- **Video Demo:** *(Đang cập nhật link)*

---

## 1. Thông Tin Đề Tài & Tổng Quan Dự Án

**Tên đề tài:** Hệ Thống Báo Cháy & Cảnh Báo Sớm Thông Minh dựa trên ESP32 và Node-RED

Thiết bị IoT giám sát môi trường và cảnh báo cháy sớm phát triển trên vi điều khiển **ESP32**, kết hợp đọc đa cảm biến (lửa IR, khí/gas MQ-2, nhiệt độ & độ ẩm DHT11), hiển thị cục bộ qua **LCD I2C 16x2 (0x27)**, điều khiển cơ cấu chấp hành (**Quạt hút khói/thông gió**, **Bơm nước**, **Còi hú**, **LED cảnh báo**) và truyền dữ liệu lên **EMQX MQTT Broker** phục vụ **Node-RED Dashboard** cùng cảnh báo **Telegram Bot**.

---

## 2. Đặt Bài Toán & Tính Ứng Dụng

### 2.1. Vấn đề thực tế
- Hệ thống báo cháy truyền thống chỉ phát âm thanh tại chỗ, khó nhận biết khi ở xa hoặc đang ngủ.
- Tỷ lệ báo động giả cao nếu chỉ dựa vào một thông số đơn lẻ.
- Thiếu phản ứng chủ động tự động thông gió, bơm nước hạ nhiệt hoặc ngắt van gas/nguồn điện.

### 2.2. Mục tiêu giải pháp
- Giảm báo động giả nhờ lọc nhiễu trung bình 10 mẫu ADC (`readAvg`) và bỏ qua giai đoạn làm nóng MQ-2 (`GAS_WARMUP_MS = 20000 ms`).
- Cảnh báo tức thì tại chỗ (còi, LED, LCD) và giám sát từ xa qua MQTT + Node-RED.
- Tự động kích hoạt bơm khi có lửa (`fire`) và quạt khi có khí gas (`gas`).

---

## 3. Tính Sáng Tạo & Điểm Nổi Bật

- **Đánh giá rủi ro đa tầng:** Kết hợp cảm biến lửa (`FIRE_PIN`), khí gas (`GAS_PIN`) và hỗ trợ đảo cực tính đọc lửa (`FIRE_INVERT`).
- **Tự động hóa hành vi an toàn:** `fire` bật bơm (`pumpOn()`), `gas` bật quạt (`fanOn()`), `alarm = fire || gas` bật còi và LED cảnh báo.
- **Giám sát lai (Local + Cloud):** Hiển thị LCD I2C mỗi `500 ms`, log Serial `115200` baud, sẵn sàng mở rộng MQTT Publish/Subscribe tới Node-RED và Telegram Bot.

---

## 4. Kiến Trúc Hệ Thống & Sơ Đồ Khối

```text
[Cảm biến Lửa IR (GPIO 35)] ──┐
[Cảm biến MQ-2 Gas (GPIO 34)] ──┼──> [ESP32 (ADC 12-bit, avg 10)] ──> [LCD I2C 16x2 (GPIO 21, 22)]
[DHT11 Temp/Hum (GPIO 13)]   ──┘               │     │
                                               │     ├──> [BUZZER (GPIO 18) & LED_ALARM (GPIO 23)]
                                               │     ├──> [FAN_A/B (GPIO 26, 25) & PUMP_A/B (GPIO 33, 32)]
                                               │     └──> [Wi-Fi -> EMQX MQTT Broker]
                                               │                 │
                                               │                 ├──> [Node-RED Dashboard]
                                               │                 └──> [Telegram Bot]
