### **BÁO CÁO CÁC NỘI DUNG NHÓM ĐÃ TRIỂN KHAI**

#### **1\. Phần cứng, đấu nối và định danh cảm biến (ID)**

* Thiết lập kiến trúc biên phân cấp 2 tầng: **Tầng 1 (ESP32-WROOM-32)** thu thập dữ liệu, cảnh báo tại chỗ và chạy AI nhẹ; **Tầng 2 (Raspberry Pi 4\)** làm MQTT Broker, lưu trữ cục bộ và xử lý phân tích bổ sung; **Laptop** chạy Backend và Web Dashboard giám sát.  
* Kết nối 2 cảm biến nhiệt độ – độ ẩm **SHT30** cùng địa chỉ mặc định `0x44` vào **2 bus I²C phần cứng độc lập** của ESP32 (`SHT_01` trên Bus 0: `SDA=GPIO21, SCL=GPIO22`; `SHT_02` trên Bus 1: `SDA=GPIO18, SCL=GPIO19`) kèm LED cảnh báo tại chỗ (`GPIO25`).  
* Tách biệt **ID phần mềm** (`NODE_01`, `SHT_01`, `SHT_02`) và **mã khu vực** (`ZONE_01`) khỏi địa chỉ vật lý I²C; cấu trúc mã nguồn đã hỗ trợ sẵn việc mở rộng lên cảm biến thứ 3 (`SHT_03`, địa chỉ `0x45`).  
* Thiết lập hạ tầng mạng cho hệ thống: Raspberry Pi 4 kết nối Wi-Fi 2.4 GHz cùng mạng với ESP32 để nhận/trả bản tin MQTT, đồng thời nối dây LAN tĩnh (`192.168.137.2`) với Laptop để quản trị qua SSH không cần màn hình rời.

#### **2\. Firmware ESP32: Đa nhiệm, đo luân phiên và cảnh báo cục bộ**

* Tổ chức chương trình trên ESP32 bằng **FreeRTOS** (EdgeEnvNode.ino): tách riêng tác vụ đọc cảm biến/suy luận AI (`sensorTask` sở hữu độc quyền bus I²C) và vòng lặp truyền thông Wi-Fi/MQTT, đồng bộ dữ liệu bằng `Mutex` và truyền sự kiện qua hàng đợi `Queue` (16 phần tử, có bộ đếm tràn `event_drops`).  
* Triển khai cơ chế **đo luân phiên ở chế độ Single-shot** (lệnh `0x2400`, tắt bộ sấy nội bộ cảm biến): mỗi cảm biến lấy mẫu ở tần số `1 Hz` nhưng lệch pha nhau `500 ms` (`0 ms` đo `SHT_01`, `500 ms` đo `SHT_02`). Khi một cảm biến đo, cảm biến còn lại ở trạng thái nghỉ dòng thấp (`idle`) — *hiện chưa dùng mạch cắt nguồn vật lý `VDD`*.  
* Đọc khung dữ liệu nhị phân 6 byte qua I²C, kiểm tra mã **CRC-8** cho cả nhiệt độ và độ ẩm, kiểm tra dải giá trị hợp lệ (`-40..125°C`, `0..100%RH`), gắn cờ chất lượng mẫu (`valid`), cờ dữ liệu cũ (`stale > 3000 ms`) và đếm số chu kỳ trễ (`missed_slots`).  
* Xử lý **cảnh báo ngưỡng tại chỗ có vùng trễ (hysteresis)** chống nhấp nháy LED, hoạt động độc lập ngay cả khi mất Wi-Fi/MQTT:  
  * Quá nhiệt: bật cảnh báo khi `> 50°C`, nhả khi `≤ 49°C`.  
  * Quá ẩm: bật cảnh báo khi `> 70%RH`, nhả khi `≤ 68%RH`.  
  * Tự động bật LED báo lỗi khi cảm biến mất kết nối hoặc dữ liệu quá hạn.  
* Xây dựng sẵn thuật toán **gộp bản tin tương đồng** (Config.h, Logic.h): chỉ gộp thành giá trị trung bình khi 2 cảm biến cùng `zone_id`, mẫu còn mới, không có cảnh báo và độ lệch `|ΔT| ≤ 0.5°C`, `|ΔH| ≤ 3%RH` (vẫn giữ danh sách `source_ids` và độ lệch `spread`); *hiện đang để `MERGE_ENABLED = false` để kiểm chứng độc lập từng cảm biến trước*.

#### **3\. Mô hình Edge AI (TinyML) trên ESP32**

* Thu thập dữ liệu, gán nhãn và huấn luyện mô hình phân loại có giám sát 2 lớp (`binhthuong`, `qua_nhiet`) trên **Edge Impulse** ở tần số `1 Hz`, hướng tới phát hiện nhiệt độ tăng nhanh bất thường.  
* Xuất thư viện C/C++ lượng tử hóa **INT8** và biên dịch thành công vào firmware ESP32 trên PlatformIO (platformio.ini).  
* Duy trì **bộ đệm cửa sổ trượt riêng biệt cho từng cảm biến** (`5 mẫu × 2 kênh = 10 giá trị float` theo thứ tự `[T0, H0, ..., T4, H4]`), không trộn lẫn dữ liệu giữa `SHT_01` và `SHT_02`, tự động xóa bộ đệm khi cảm biến lỗi hoặc đứt quãng mẫu.  
* Tính toán 14 đặc trưng thống kê trên cửa sổ 5 giây, chạy suy luận cục bộ mỗi `1 giây` (`warming_up` → `ready`), so sánh điểm lớp `qua_nhiet` với ngưỡng `0.80` để bật cờ `ai_alarm`.

#### **4\. Giao thức truyền thông và cấu trúc bản tin MQTT**

* Triển khai **Mosquitto MQTT Broker** trên Raspberry Pi 4 (cổng `1883`, tắt kết nối nặc danh, phân quyền xác thực bằng tài khoản/mật khẩu, cấu hình Last Will tự động báo `online`/`offline`).  
* Tách biệt **chu kỳ lấy mẫu nội bộ (`1 Hz`)** và **chu kỳ truyền bản tin định kỳ (`5 giây/lần`)**, chuẩn hóa định dạng JSON (`schema: 1`) trên hệ thống topic:  
  * `edgeenv/v1/NODE_01/telemetry`: bản tin định kỳ 5s chứa thông tin phiên (`node_id`, `session_id`, `seq`, `uptime_ms`, `unix_s`) và danh sách `records` của từng ID cảm biến (giá trị đo, cờ cảnh báo ngưỡng, trạng thái và xác suất AI, số lỗi).  
  * `edgeenv/v1/NODE_01/events`: bản tin sự kiện gửi tức thời ngay khi cảm biến chuyển trạng thái vượt ngưỡng, báo AI hoặc mất kết nối.  
  * `edgeenv/v1/NODE_01/offload/request` và `offload/response`: cặp topic phục vụ tính toán phân tải (Task Offloading) hai chiều giữa ESP32 và Pi 4\.

#### **5\. Xử lý biên tầng 2 trên Raspberry Pi 4 (Lưu trữ & Task Offloading)**

* Xây dựng dịch vụ Gateway bằng Python (service.py) trên Pi 4: kiểm tra cấu trúc/kiểu dữ liệu JSON đầu vào, chống ghi trùng bản tin theo `(node_id, session_id, seq)`, lưu trữ lịch sử vào **SQLite (chế độ WAL)** và hỗ trợ xuất file CSV trực tiếp trên Pi.  
* Triển khai luồng **Task Offloading hai chiều ESP32 ↔ Pi 4** (analysis.py):  
  * ESP32 hỗ trợ cấu hình chính sách gửi yêu cầu (`OFFLOAD_POLICY`: tắt, gửi khi điểm AI cục bộ nằm trong vùng nghi ngờ `0.4 ≤ p < 0.8`, hoặc gửi định kỳ mỗi `15 giây`), đóng gói cửa sổ lịch sử **15 mẫu đo liên tiếp** kèm `request_id` và `sensor_id` gửi sang Pi.  
  * Pi 4 thực hiện phân tích xu hướng bằng hồi quy tuyến tính (`linear_trend_baseline`), tính tốc độ tăng nhiệt (`slope_c_per_s`, đơn vị `°C/s`), sai số khớp (`fit_rmse_c`), so sánh với ngưỡng `0.5 °C/s` và trả nhãn kết quả kèm thời gian xử lý về cho ESP32.  
  * ESP32 đối chiếu đúng `request_id`, kiểm tra giới hạn chờ `timeout = 5 giây` (nếu mất mạng hoặc Pi dừng, ESP32 tự bỏ qua và tiếp tục cảnh báo cục bộ) và ghi nhận thời gian khứ hồi thực tế (`41–543 ms`).  
* Cấu hình chương trình trên Pi chạy dưới dạng dịch vụ hệ thống **`systemd` (`edgeenv-gateway.service`)**, tự động khởi chạy cùng hệ điều hành và tự kết nối lại sau khi mất điện hoặc khởi động lại Pi.

#### **6\. Backend và Giao diện Web giám sát**

* Xây dựng Backend **FastAPI \+ SQLite \+ WebSocket** (dashboard.py) nhận dữ liệu MQTT thời gian thực từ Pi 4, kiểm tra chất lượng và thứ tự thời gian của mẫu, lưu lịch sử đo, nhật ký cảnh báo và các gói tin bị từ chối.  
* Phát triển giao diện Web **React \+ TypeScript \+ Vite** (App.tsx) với 4 phân mục (**Tổng quan**, **Lịch sử & thống kê**, **Cảnh báo**, **Cài đặt**):  
  * Hỗ trợ chọn chế độ **Dữ liệu thật / Mô phỏng**, lọc riêng từng ID cảm biến (`NODE_01/SHT_01`, `NODE_01/SHT_02`) và chọn khoảng thời gian xem (`15 phút`, `1 giờ`, `24 giờ` hoặc tùy chỉnh).  
  * Hiển thị số đo tức thời, thống kê `Min / Max / Trung bình`, trạng thái kết nối MQTT/WebSocket, chuỗi kết quả AI tại biên và biểu đồ đường thời gian thực (tự ngắt nét khi có khoảng gián đoạn dữ liệu).  
  * Tự động phát hiện và ghi nhật ký cảnh báo trên Backend (quá nhiệt/thấp nhiệt, quá ẩm/thấp ẩm, biến thiên nhanh trong cửa sổ thời gian, mất dữ liệu sau `30 giây`), cho phép chỉnh ngưỡng trực tiếp trên giao diện và đánh dấu đã xem.  
  * Cho phép tải xuống dữ liệu đang lọc ra file **CSV (UTF-8)**.  
  * Tích hợp sẵn giao diện **Trợ lý AI (Chatbot)** và API `/api/chat` truy vấn dữ liệu thống kê \+ cảnh báo thật trong 1 giờ gần nhất để trả lời câu hỏi tiếng Việt (hoạt động khi cấp `OPENAI_API_KEY` tại backend).

#### **7\. Các bài kiểm thử thực nghiệm nhóm đã thực hiện**

* Kiểm thử đọc đồng thời 2 cảm biến và tác động riêng từng cảm biến để xác nhận đúng ánh xạ `SHT_01`, `SHT_02`.  
* Kiểm thử chịu lỗi phần cứng: ngắt 1 cảm biến (`SHT_01` chuyển `valid=0`, `AI=sensor_error`), xác nhận cảm biến `SHT_02` vẫn tiếp tục đo và truyền bình thường.  
* Kiểm thử phát hiện mất nguồn/mất kết nối ESP32 trên Web Dashboard (báo cảnh báo *Mất dữ liệu* sau 30 giây và tự động kết thúc cảnh báo khi cấp nguồn lại).  
* Kiểm thử chạy suy luận TinyML thực tế trên ESP32 (`AI=ready`) và truyền kết quả AI qua MQTT lên Pi 4 và Web.  
* Kiểm thử vòng khứ hồi Offload ESP32 ↔ Pi 4 và kiểm thử `reboot` Raspberry Pi 4 tự động phục hồi toàn bộ dịch vụ.

---

### **CÁC ĐIỂM ĐANG DỪNG Ở MỨC THIẾT KẾ / CẦN XIN Ý KIẾN GÓP Ý CỦA THẦY**

*(Bạn có thể để phần này ở cuối để thầy dễ định hướng bước tiếp theo)*

* **Về điều khiển nguồn tiết kiệm năng lượng:** Hiện nhóm mới dừng ở chế độ nghỉ `single-shot idle` qua lệnh I²C và tách chu kỳ đo (`1 Hz`) khỏi chu kỳ gửi MQTT (`5s`), **chưa lắp mạch đóng cắt nguồn vật lý (MOSFET/load switch)** cho từng cảm biến và chưa có phép đo dòng điện thực tế.  
* **Về luồng lệnh điều khiển ngược theo ID:** Hiện chiều Pi/Web → ESP32 mới có gói tin phản hồi offload (ESP32 mới ghi log, chưa dùng để tác động phần cứng); nhóm dự kiến bổ sung topic `control/request` \+ bản tin xác nhận `ACK` để điều chỉnh chu kỳ truyền hoặc bật/tắt cảm biến theo `sensor_id`.  
* **Về phân vai xử lý giữa ESP32 và Pi 4:** Thuật toán hồi quy độ dốc trên Pi hiện đóng vai trò baseline kiểm chứng đường truyền offload nên còn trùng mục tiêu phát hiện tăng nhiệt nhanh với ESP32; nhóm xin ý kiến thầy về việc chuyển tầng Pi sang phân tích tương quan đa cảm biến và lịch sử cửa sổ dài, đồng thời hiển thị kết quả của Pi lên Web.  
* **Về cải tiến đặc trưng mô hình AI:** Khối trích đặc trưng hiện tại trên Edge Impulse dùng các đại lượng thống kê nên chưa phân biệt triệt để chiều tăng nhiệt và giảm nhiệt có cùng biên độ; nhóm dự kiến kiểm thử độc lập thêm và bổ sung đặc trưng độ dốc theo thời gian nếu cần.