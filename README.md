# my-humanoid-journey

Dự án tự học và triển khai **Humanoid Robotics & AI** theo lộ trình 11 module (M0–M10), khoảng **130 giờ trong 6–7 tháng**. Repository lưu mã nguồn firmware, mô hình robot, mô phỏng, các thử nghiệm AI và tài liệu kỹ thuật trong quá trình thực hiện.

## Tổng quan dự án

Dự án kết hợp một robot vật lý đơn giản với một humanoid mô phỏng:

| Thành phần | Nền tảng | Vai trò |
| --- | --- | --- |
| Robot vật lý | **Otto DIY**, 2 chân, 4 DoF; điều khiển bằng ESP32 NodeMCU LuaNode32 | Thử nghiệm servo, cảm biến, chuyển động và giao tiếp với máy tính |
| Humanoid mô phỏng | **URDF, RViz2, NVIDIA Isaac Sim / Isaac Lab**; mô hình mục tiêu 12 DoF | Xây dựng mô hình, mô phỏng vật lý và huấn luyện chuyển động |
| Điều khiển robot | **ESP32, ROS 2 Jazzy, USB Serial** | Trao đổi dữ liệu giữa firmware trên robot và các node chạy trên máy tính |
| AI và thị giác máy tính | **PyTorch, PPO, ONNX, YOLO** | Huấn luyện policy, triển khai suy luận và thử nghiệm nhận diện vật thể |

### Phạm vi phần cứng và mô phỏng

- **Otto DIY là robot vật lý của dự án**: robot hai chân với 4 bậc tự do, sử dụng ESP32 và 4 servo SG90.
- **Humanoid 12 DoF được triển khai trong mô phỏng**, không phải một robot 12 DoF vật lý.
- Chiến lược thực hiện là **mô phỏng trước, phần cứng làm nền tảng kiểm chứng**. Otto giúp thử nghiệm các nguyên lý điều khiển và cảm biến với hệ cơ khí đơn giản hơn.

Mục tiêu Sim-to-Real là huấn luyện policy PPO trong Isaac Lab, xuất mô hình sang ONNX, chạy suy luận trên laptop rồi truyền lệnh điều khiển tới Otto qua ROS 2 và USB Serial. ESP32 phụ trách đọc cảm biến và điều khiển phần cứng; không mặc định chạy trực tiếp policy ONNX trên ESP32.

## Kiến trúc mục tiêu

```text
Humanoid mô phỏng
NVIDIA Isaac Sim / Isaac Lab
          |
          v
   Huấn luyện PPO
      (PyTorch)
          |
          v
      Export ONNX
          |
          v
   Laptop: inference
          |
          v
 ROS 2 Jazzy / Serial Bridge
          |
       USB Serial
          |
          v
  ESP32 NodeMCU LuaNode32
          |
          v
       Otto DIY
   4 servo SG90

HC-SR04 / MPU6050 ---> ESP32 ---> dữ liệu cảm biến về laptop
```

Sơ đồ thể hiện kiến trúc dự kiến cho các module tích hợp. Cách phân chia node, topic và luồng dữ liệu cụ thể sẽ được hoàn thiện trong các module ROS 2 và Sim-to-Real.

## Lộ trình thực hiện

Các module được thiết kế theo thứ tự kế tiếp; kiến thức và sản phẩm của module trước được dùng ở module sau. Thời lượng dưới đây là ước tính của lộ trình.

| Module | Nội dung | Thời gian | Đầu ra chính |
| --- | --- | ---: | --- |
| **M0** | Nền tảng và thiết lập môi trường | Tuần 1 · 4–5 giờ | Repository, ghi chú nền tảng, môi trường ESP32 và mô phỏng LED trên Velxio |
| **M1** | Điện tử căn bản, ESP32 và cảm biến | Tuần 2–6 · 20 giờ | Điều khiển servo; đọc HC-SR04 và MPU6050; FSM `SCANNING → OBJECT_NEAR → FALL_ALERT` |
| **M2** | Otto DIY trên ESP32 | Tuần 7–10 · 15 giờ | Otto đi bộ, né vật cản và nhận lệnh Bluetooth |
| **M3** | ROS 2 cơ bản | Tuần 11–13 · 15 giờ | Otto nhận lệnh từ node ROS 2 qua USB Serial |
| **M4** | URDF, TF2 và RViz2 | Tuần 14–16 · 15 giờ | Mô hình Otto và `mini_humanoid` 12 DoF; thử nghiệm `ros2_control` |
| **M5** | NVIDIA Isaac Sim | Tuần 17–18 · 12 giờ | Humanoid mô phỏng được điều khiển bằng Python |
| **M6** | Reinforcement Learning với Isaac Lab | Tuần 19–21 · 18 giờ | Policy PPO giúp humanoid mô phỏng đứng và đi ổn định |
| **M7** | Sim-to-Real trên Otto | Tuần 22–23 · 10 giờ | Policy ONNX, thử nghiệm điều khiển Otto và báo cáo độ trễ/khác biệt giữa mô phỏng và thực tế |
| **M8** | Cánh tay robot và Manipulation | Tuần 24–25 · 10 giờ | Thử nghiệm gắp/đặt vật và giải thích phương pháp IK |
| **M9** | Perception: YOLO và IMU fusion | Tuần 26 · 6 giờ | Robot nhận diện vật thể và phản ứng theo dữ liệu cảm biến |
| **M10** | Tổng kết và Portfolio | Tuần 27 · 5 giờ | Repository hoàn thiện, bài viết kỹ thuật và video demo |

## Phần cứng

Nền tảng thực hành sử dụng các thành phần chính sau:

| Thành phần | Mục đích |
| --- | --- |
| ESP32 NodeMCU LuaNode32 (USB-UART CP2102, USB Type-C) | Vi điều khiển trung tâm cho M1 và Otto ở M2 |
| 4 servo SG90 | Tạo 4 chuyển động của Otto DIY |
| Nguồn 5V ổn áp riêng cho servo | Cấp dòng cho động cơ, tách khỏi nguồn logic của ESP32 |
| HC-SR04 | Đo khoảng cách, hỗ trợ phát hiện vật cản |
| MPU6050 | Đo gia tốc và vận tốc góc, phục vụ ước lượng độ nghiêng |
| Breadboard, dây nối, LED, biến trở và điện trở | Thực hành điện tử và kiểm tra GPIO/ADC |

**Lưu ý an toàn khi đấu nối:** GPIO ESP32 sử dụng mức logic 3,3V; không đưa tín hiệu 5V trực tiếp vào GPIO. Chân Echo của HC-SR04 cần được hạ áp trước khi nối với ESP32. Servo cần nguồn 5V riêng phù hợp với tải và phải nối chung GND với ESP32. Luôn kiểm tra nhãn GPIO trên board và sơ đồ đấu nối của đúng linh kiện trước khi cấp nguồn.

## Môi trường phát triển

### Bắt đầu với M0–M1

- **Hệ điều hành:** Ubuntu 24.04 LTS.
- **Ngôn ngữ và công cụ:** Python 3.11+, C/C++, Git, GitHub và Visual Studio Code.
- **Firmware ESP32:** Arduino IDE 2, board package `esp32` của Espressif và thư viện `ESP32Servo`.
- **Kết nối USB:** board sử dụng CP2102; Linux thường nhận driver CP210x sẵn.
- **Lưu ý về mô phỏng:** Velxio cung cấp board mô phỏng ESP32 DevKit V1. Đây là môi trường để kiểm tra logic firmware và mạch mẫu; vẫn cần đối chiếu pinout LuaNode32 thực tế và kiểm thử phần cứng trước khi cấp nguồn hoặc kết nối tải.
- **Mô phỏng mạch:** [Velxio](https://velxio.dev/) để dựng mạch, viết firmware và chạy thử trên board ESP32 mô phỏng ngay trong trình duyệt. Velxio có mô hình ESP32 DevKit V1 cùng các linh kiện như LED, servo, HC-SR04 và MPU6050.

### Công cụ ở các module sau

- **ROS 2 Jazzy** trên Ubuntu 24.04, cùng `colcon`, `rclpy` và `pyserial` từ M3.
- **URDF, TF2, RViz2 và `ros2_control`** để mô hình hóa và kiểm tra chuyển động robot từ M4.
- **NVIDIA Isaac Sim và Isaac Lab** để mô phỏng và huấn luyện RL từ M5–M6. Cần đối chiếu yêu cầu hệ điều hành, GPU và Python của phiên bản đang cài trước khi thiết lập.
- **Google Colab** có thể hỗ trợ một số thử nghiệm AI/RL và Computer Vision phù hợp với giới hạn tài nguyên.

Không cần mua Raspberry Pi để bắt đầu các module đầu tiên; laptop và ESP32 là đủ cho M0–M2.

## Cấu trúc repository

Cấu trúc định hướng cho mã nguồn và tài liệu của dự án:

```text
my-humanoid-journey/
├── ai/                  # Huấn luyện PPO, export ONNX và Computer Vision
├── docs/                # Ghi chú, nhật ký, log và kết quả thử nghiệm
├── firmware/
│   ├── m1_esp32/        # LED, ADC, servo, HC-SR04, MPU6050 và FSM
│   └── m2_otto_esp32/   # Chuyển động, calibration, Bluetooth và Serial
├── hardware/
│   ├── esp32_devkit/    # Thông tin board và pin map
│   ├── sensors/         # Sơ đồ kết nối cảm biến
│   └── otto/            # Cơ khí, lắp ráp và tài nguyên Otto DIY
├── guide_files/         # Tài liệu thực hành theo module
├── road_map/            # Lộ trình tổng thể
├── ros2/                # ROS 2 packages, serial bridge, URDF và controller
├── sim/                 # Tài nguyên và kịch bản mô phỏng
└── README.md
```

## Tiêu chí hoàn thành dự án

- Otto DIY có thể thực hiện các chuyển động cơ bản, né vật cản và nhận lệnh điều khiển.
- Otto nhận lệnh từ ROS 2 trên laptop qua USB Serial.
- Có mô hình humanoid 12 DoF trong RViz2/Isaac Sim và policy PPO được huấn luyện, đánh giá trong mô phỏng.
- Có thử nghiệm Sim-to-Real trên Otto, kèm số liệu độ trễ và phân tích sai khác giữa mô phỏng với thực tế.
- Có thử nghiệm perception, tài liệu tái hiện kết quả, mã nguồn và video demo.

Đây là lộ trình học tập và thử nghiệm, không phải tuyên bố về một humanoid vật lý hoàn chỉnh hay một hệ thống đã đạt chuẩn an toàn để vận hành gần con người.

## Tài liệu và tham khảo

- **Otto DIY:** [GitHub](https://github.com/OttoDIY) · [Website](https://ottodiy.com)
- **Arduino IDE:** [arduino.cc/en/software](https://www.arduino.cc/en/software)
- **Arduino-ESP32:** [Tài liệu Espressif](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
- **Velxio:** [velxio.dev](https://velxio.dev/) · [Tài liệu ESP32 DevKit V1](https://velxio.dev/docs/boards/reference/esp32/) · [Tài liệu bắt đầu](https://velxio.dev/docs/getting-started/welcome/)
- **ROS 2 Jazzy:** [docs.ros.org/en/jazzy](https://docs.ros.org/en/jazzy/)
- **NVIDIA Isaac Sim:** [Tài liệu chính thức](https://docs.isaacsim.omniverse.nvidia.com/)
- **Isaac Lab:** [GitHub](https://github.com/isaac-sim/IsaacLab)
- **Google Colab:** [colab.research.google.com](https://colab.research.google.com)
