# Hệ thống giám sát nhiệt độ – độ ẩm hai tầng kết hợp Edge AI

> Bài tập lớn môn **Hệ thống Viễn thông** – Đại học Bách Khoa Hà Nội.
> Hệ giám sát môi trường không dây: node biên **ESP32** đọc nhiều cảm biến **SHT30**, chạy **Edge AI (TinyML)** phát hiện bất thường ngay trên thiết bị, cảnh báo tại chỗ và truyền dữ liệu qua **MQTT** lên **Raspberry Pi 4** (gateway) và web dashboard giám sát từ xa.

![Sơ đồ khối hệ thống](docs/images/sodo_khoi.png)

---

## 1. Tổng quan

Hệ thống được tổ chức theo **kiến trúc biên phân cấp hai tầng**:

- **Tầng 1 – Node biên (ESP32-WROOM-32):** thu thập dữ liệu nhiệt độ/độ ẩm, chạy mô hình AI nhẹ, so ngưỡng và **cảnh báo tại chỗ** (hoạt động cả khi mất mạng), đóng gói và truyền bản tin MQTT.
- **Tầng 2 – Gateway (Raspberry Pi 4):** chạy **MQTT Broker (Mosquitto)**, lưu trữ dữ liệu (SQLite) và xử lý phân tích bổ sung (**task offloading**).
- **Tầng giám sát (Laptop):** Backend FastAPI + WebSocket và **Web Dashboard** (React) hiển thị thời gian thực; ngoài ra có thể xem nhanh qua app **IoT MQTT Panel** trên điện thoại.

Điểm cốt lõi: **mọi quyết định cảnh báo được xử lý ngay tại biên (Edge AI)**, không phụ thuộc Internet; cloud/gateway chỉ nhận thêm phần lưu trữ và phân tích nặng.

## 2. Tính năng chính

- **Đọc đa cảm biến + định danh (ID):** 2 × SHT30 cùng địa chỉ `0x44` trên **2 bus I²C phần cứng độc lập** của ESP32; mỗi cảm biến có ID phần mềm (`SHT_01`, `SHT_02`) và mã khu vực (`ZONE_01`), tách khỏi địa chỉ vật lý. Mã nguồn đã sẵn sàng mở rộng cảm biến thứ 3 (`SHT_03` @ `0x45`).
- **Đo luân phiên (round-robin):** mỗi cảm biến lấy mẫu ở `1 Hz`, lệch pha `500 ms`; chế độ single-shot để cảm biến nghỉ dòng thấp giữa các lần đo.
- **Kiểm tra chất lượng dữ liệu:** kiểm `CRC-8`, dải giá trị hợp lệ, cờ `valid` / `stale`, đếm chu kỳ trễ.
- **Cảnh báo tại biên có vùng trễ (hysteresis):** quá nhiệt bật `>50 °C` / nhả `≤49 °C`; quá ẩm bật `>70 %RH` / nhả `≤68 %RH`; tự báo lỗi khi cảm biến mất kết nối.
- **Edge AI (TinyML):** mô hình phân loại 2 lớp `binhthuong` / `qua_nhiet` huấn luyện trên **Edge Impulse**, lượng tử hóa **INT8**, chạy suy luận cục bộ mỗi `1 s` trên cửa sổ trượt 5 mẫu × 2 kênh.
- **Truyền thông MQTT:** bản tin JSON chuẩn hóa trên các topic `telemetry` (định kỳ 5 s), `events` (tức thời) và `offload/request|response`.
- **Task Offloading (MEC):** ESP32 đẩy cửa sổ lịch sử sang Pi 4 để phân tích xu hướng (hồi quy tuyến tính, độ dốc `°C/s`); có `request_id`, `timeout` và đo thời gian khứ hồi.
- **Web Dashboard:** đồ thị thời gian thực, lịch sử & thống kê (Min/Max/TB), nhật ký cảnh báo, chỉnh ngưỡng, xuất CSV và trợ lý AI hỏi đáp.

## 3. Kiến trúc & luồng dữ liệu

```
[2× SHT30] --I²C--> [ESP32: đo + ID + Edge AI + cảnh báo] --MQTT--> [Pi 4: broker + SQLite + offload] --WS/MQTT--> [Web + App]
                                 |                                            ^
                                 +----------- offload request/response -------+
            Luồng điều khiển (dự kiến): Pi/Web --lệnh theo ID--> ESP32 --> cảm biến
```

Chi tiết kiến trúc, giao thức và phần cứng xem trong thư mục [`docs/`](docs/).

## 4. Cấu trúc thư mục

```
.
├── firmware/EdgeEnvNode/     # Firmware ESP32 (Arduino/PlatformIO, FreeRTOS)
│   ├── EdgeEnvNode.ino       # Chương trình chính
│   ├── Config.h              # Cấu hình chân, ngưỡng, chu kỳ, chính sách offload
│   ├── Logic.h               # Logic cảnh báo, gộp bản tin, trạng thái AI
│   └── RuntimeTypes.h
├── gateway/                  # Dịch vụ tầng 2 trên Raspberry Pi 4 (Python)
│   ├── service.py            # Nhận MQTT, kiểm tra, lưu SQLite
│   ├── analysis.py           # Task offloading: phân tích xu hướng
│   ├── dashboard.py          # Backend FastAPI + WebSocket
│   ├── simulate.py           # Giả lập dữ liệu để thử nghiệm
│   └── requirements.txt
├── web/                      # Web Dashboard (React + TypeScript + Vite)
├── models/                   # Mô hình Edge Impulse đã export (INT8)
├── data/                     # Dataset nhiệt độ/độ ẩm dùng huấn luyện
├── docs/                     # Tài liệu: kiến trúc, giao thức, phần cứng, báo cáo
├── tests/                    # Unit test (gateway, logic)
└── platformio.ini
```

## 5. Phần cứng

| Thành phần | Chi tiết |
|---|---|
| Vi điều khiển | ESP32-WROOM-32 |
| Cảm biến | 2 × SHT30 (I²C, địa chỉ `0x44`) |
| Bus I²C | `SHT_01`: SDA `GPIO21` / SCL `GPIO22` · `SHT_02`: SDA `GPIO18` / SCL `GPIO19` |
| Cảnh báo | LED (`GPIO25`) + còi |
| Gateway | Raspberry Pi 4 (Wi-Fi 2.4 GHz, MQTT broker + SQLite) |

Chi tiết đấu nối: [`docs/HARDWARE.md`](docs/HARDWARE.md).

## 6. Cài đặt & chạy

### 6.1. Firmware ESP32 (PlatformIO)
```bash
# Mở thư mục dự án bằng PlatformIO, chỉnh Wi-Fi/MQTT trong firmware/EdgeEnvNode/Config.h
pio run -t upload          # nạp firmware
pio device monitor         # xem log Serial (115200 baud)
```

### 6.2. Gateway trên Raspberry Pi 4
```bash
cd gateway
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env       # chỉnh thông số MQTT/đường dẫn CSDL
python service.py          # dịch vụ nhận MQTT + lưu trữ
python dashboard.py        # backend web (FastAPI + WebSocket)
```

### 6.3. Web Dashboard
```bash
cd web
npm install
npm run dev                # mở http://localhost:5173
```
Muốn người ở mạng khác truy cập: dùng tunnel (ví dụ `cloudflared tunnel --url http://localhost:5173`).

Hướng dẫn triển khai đầy đủ: [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md).

## 7. Dataset & mô hình AI

- Dữ liệu huấn luyện đặt trong [`data/`](data/) (CSV: `timestamp,temperature,humidity`, lấy mẫu ~`100 ms`/mẫu cho các chu kỳ nóng/ẩm bình thường và bất thường).
- Mô hình huấn luyện trên [Edge Impulse](https://edgeimpulse.com), xuất thư viện Arduino INT8 (xem [`models/`](models/)).

## 8. Kết quả & kiểm thử

- Đọc đồng thời 2 cảm biến, ánh xạ đúng `SHT_01` / `SHT_02`.
- Chịu lỗi: ngắt 1 cảm biến → cảm biến còn lại vẫn đo/truyền bình thường.
- Phát hiện mất nguồn/mất kết nối node trên dashboard (cảnh báo *Mất dữ liệu* sau 30 s).
- Chạy suy luận TinyML thực tế trên ESP32 và truyền kết quả AI lên Pi 4 / Web.
- Vòng khứ hồi offload ESP32 ↔ Pi 4 hoạt động; Pi tự phục hồi dịch vụ sau khi khởi động lại.

## 9. Hạn chế & hướng phát triển

- Chưa lắp mạch đóng/cắt nguồn vật lý (MOSFET/load switch) và chưa đo dòng điện để định lượng tiết kiệm năng lượng.
- Luồng lệnh điều khiển ngược theo ID (đổi chu kỳ gửi, bật/tắt cảm biến) mới ở mức thiết kế.
- Tầng Pi hiện dùng baseline hồi quy; hướng tới phân tích tương quan đa cảm biến và lịch sử cửa sổ dài.
- Cải tiến đặc trưng mô hình AI theo độ dốc thời gian để phân biệt tốt hơn chiều tăng/giảm nhiệt.

## 10. Nhóm thực hiện

Nhóm 6 – môn Hệ thống Viễn thông, Đại học Bách Khoa Hà Nội.
GVHD: Thầy Nguyễn Thành Chuyên.

## 11. Giấy phép

Phát hành theo giấy phép [MIT](LICENSE).
