# Hệ thống phân loại chất lượng trái cây ứng dụng Computer Vision và Edge AI

Đồ án môn **IoT trong nhà máy**, Khoa Viễn thông II, Học viện Công nghệ Bưu chính Viễn thông (cơ sở TP. HCM), 06/2026.

Hệ thống phân loại **chuối** theo 4 trạng thái từ hình ảnh bề mặt. Mô hình được huấn luyện trên Azure Custom Vision, suy luận ngay tại thiết bị biên Qualcomm AI Box (QCS6490), kết quả được giám sát theo thời gian thực trên Web Dashboard.

| Nhãn | Trạng thái |
|---|---|
| `unripe` | Chưa chín, vỏ xanh |
| `ripe` | Chín đạt chuẩn, vỏ vàng đều |
| `overripe` | Chín quá, xuất hiện đốm |
| `rotten` | Hư hỏng, biến đổi cấu trúc hoặc màu sắc |

Kết quả có độ tin cậy dưới ngưỡng được ghi là `Unknown`.

<p align="center">
  <img src="docs/images/web-dashboard.png" alt="Web Dashboard giám sát theo thời gian thực" width="800">
  <br><em>Web Dashboard giám sát theo thời gian thực</em>
</p>

## Mục lục

- [Tính năng](#tính-năng)
- [Kiến trúc hệ thống](#kiến-trúc-hệ-thống)
- [Phần cứng](#phần-cứng)
- [Mô hình AI](#mô-hình-ai)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Cài đặt và chạy](#cài-đặt-và-chạy)
- [Cấu hình](#cấu-hình)
- [API](#api)
- [Hạn chế và hướng phát triển](#hạn-chế-và-hướng-phát-triển)
- [Nhóm thực hiện](#nhóm-thực-hiện)

## Tính năng

- Phân loại ảnh tại biên bằng TensorFlow Lite, không cần Internet khi suy luận.
- Truyền video trực tiếp từ camera lên Dashboard qua Socket.IO.
- Bật/tắt nhận diện từ Dashboard (**Start AI** / **Stop AI**).
- Thống kê số lượng theo từng nhãn, tỷ lệ đạt và xu hướng theo ngày.
- Lưu lịch sử kèm ảnh chụp vào SQLite; cho phép gán lại nhãn thủ công và xoá bản ghi.
- Phân loại ảnh tải lên từ trình duyệt (tối đa 10 ảnh mỗi lần).

## Kiến trúc hệ thống

```mermaid
flowchart LR
    subgraph Cloud["Azure (huấn luyện)"]
        CV[Custom Vision] -->|export| TFL[model.tflite]
    end
    subgraph Edge["Qualcomm AI Box (QCS6490)"]
        CAM[Camera USB] --> RT["realtime.py (OpenCV)"]
        RT -->|HTTP POST ảnh JPEG| API["Flask + TFLite (Docker)"]
        API -->|JSON nhãn, xác suất| RT
    end
    subgraph Server["Máy giám sát"]
        BE[Node.js + Express] --> DB[(SQLite)]
        FE[React Dashboard]
    end
    TFL -.->|đóng gói container| API
    RT -->|REST: kết quả, telemetry| BE
    RT -->|Socket.IO: video| BE
    BE -->|Socket.IO: video, trạng thái| FE
    FE -->|REST /api/v1| BE
```

<p align="center">
  <img src="docs/images/system-layers.jpg" alt="Sơ đồ khối tổng quát theo 5 lớp (theo báo cáo)" width="700">
  <br><em>Sơ đồ khối tổng quát theo 5 lớp (theo báo cáo)</em>
</p>

<p align="center">
  <img src="docs/images/edge-deployment.jpg" alt="Huấn luyện trên Azure và triển khai xuống thiết bị biên (thiết kế trong báo cáo)" width="800">
  <br><em>Huấn luyện trên Azure và triển khai xuống thiết bị biên (thiết kế trong báo cáo)</em>
</p>

Luồng hoạt động:

1. `realtime.py` đọc khung hình từ camera USB và đẩy video lên backend.
2. Khi nhận diện đang bật, mỗi 5 giây một khung hình được gửi tới API suy luận trong container.
3. Model trả về xác suất cho 4 nhãn; nhãn cao nhất được chọn, hoặc `Unknown` nếu dưới ngưỡng.
4. Kết quả và ảnh được gửi về backend để lưu vào SQLite.
5. Dashboard hiển thị video và số liệu. Người vận hành tự gạt sản phẩm lỗi khỏi băng chuyền.

| Tầng | Công nghệ |
|---|---|
| Huấn luyện | Azure Custom Vision |
| Suy luận | Python 3.9, TensorFlow Lite Runtime, Flask, Docker |
| Thu nhận ảnh | Python, OpenCV, Socket.IO client |
| Triển khai biên | Azure IoT Edge, Azure Container Registry |
| Backend | Node.js, Express, Socket.IO, better-sqlite3 |
| Frontend | React, Vite, Tailwind CSS, Recharts |

## Phần cứng

- **Qualcomm AI Box (QCS6490):** Ubuntu 20.04, tản nhiệt thụ động, Ethernet RJ45, USB 3.0.
- **Camera USB:** gắn cố định trên giá đỡ chữ U, nhìn vuông góc xuống mặt băng chuyền.
- **Băng chuyền mô hình:** khoảng 30 × 30 cm, truyền động bằng tay quay.
- **Máy giám sát:** laptop hoặc PC chạy Web Dashboard.

Nguyên mẫu **không có cảm biến hay servo**: camera quét liên tục và việc gạt sản phẩm được thực hiện thủ công.

<p align="center">
  <img src="docs/images/qualcomm-ai-box.jpg" alt="Qualcomm AI Box" width="420">
  <br><em>Qualcomm AI Box</em>
</p>

<p align="center">
  <img src="docs/images/conveyor-model-3d.jpg" alt="Mô hình 3D băng chuyền" width="420">
  <br><em>Mô hình 3D băng chuyền</em>
</p>

<p align="center">
  <img src="docs/images/conveyor-prototype.jpg" alt="Nguyên mẫu băng chuyền quay tay" width="800">
  <br><em>Nguyên mẫu băng chuyền quay tay</em>
</p>

<p align="center">
  <img src="docs/images/hardware-setup.jpg" alt="AI Box, camera USB và máy giám sát" width="800">
  <br><em>AI Box, camera USB và máy giám sát</em>
</p>

## Mô hình AI

- **Dữ liệu:** bộ "Banana Classification" trên Kaggle, gán nhãn theo thư mục.
- **Số ảnh trên Custom Vision:** `ripe` 3522, `unripe` 1902, `overripe` 2349, `rotten` 4020.
- **Loại bài toán:** phân loại ảnh đa lớp (mỗi ảnh một nhãn), miền Food (compact).
- **Xuất mô hình:** TensorFlow Lite, đặt tại `firmware/app/model.tflite` cùng `labels.txt`.

<p align="center">
  <img src="docs/images/training-dataset.png" alt="Tập ảnh được gán nhãn trên Azure Custom Vision" width="800">
  <br><em>Tập ảnh được gán nhãn trên Azure Custom Vision</em>
</p>

Chỉ số trên Azure Custom Vision (Iteration 2, ngưỡng xác suất 50%):

| Precision | Recall | AP |
|:---:|:---:|:---:|
| 97.5% | 97.4% | 99.6% |

<p align="center">
  <img src="docs/images/model-performance.png" alt="Kết quả đánh giá Iteration 2" width="800">
  <br><em>Kết quả đánh giá Iteration 2</em>
</p>

Đây là số liệu đánh giá trên tập dữ liệu huấn luyện của Azure. Độ chính xác trên băng chuyền thực tế, với nhiều điều kiện ánh sáng và góc chụp, chưa được kiểm chứng đầy đủ.

## Cấu trúc thư mục

```
.
├── firmware/              # Mã chạy trên thiết bị biên
│   ├── app/               # API suy luận (app.py, predict.py, model.tflite, labels.txt)
│   ├── azureml/           # Script chấm điểm do Custom Vision xuất ra
│   ├── Dockerfile         # Đóng gói API suy luận
│   ├── deployment.json    # Manifest triển khai Azure IoT Edge
│   ├── realtime.py        # Đọc camera, gọi model, gửi dữ liệu về backend
│   ├── mock_ai.py         # Model giả lập (kết quả ngẫu nhiên) để thử nghiệm
│   └── check_cam_index.py # Dò index camera
├── web-app/
│   ├── backend/           # API Express + Socket.IO
│   ├── frontend/          # Dashboard React
│   └── database/          # File SQLite (tự tạo khi chạy)
├── docs/images/           # Hình minh hoạ trích từ báo cáo
├── ai/                    # (để trống)
└── hardware/              # (để trống)
```

## Cài đặt và chạy

Yêu cầu: Node.js 20 trở lên, Python 3.9 trở lên, Docker (nếu chạy model thật).

### 1. Web Dashboard

```bash
cd web-app
npm install
npm run dev
```

Dashboard chạy tại <http://localhost:3000>, backend tại cổng `5000`.

### 2. API suy luận

Chạy model thật bằng Docker (trên AI Box hoặc máy có Docker), từ thư mục gốc của repo:

```bash
docker build -t fruit-classifier firmware
```

```bash
docker run -d -p 8080:8080 fruit-classifier
```

Kiểm tra với ảnh mẫu:

```bash
curl -X POST http://localhost:8080/image -F imageData=@firmware/banana_test.jpg
```

Nếu chỉ muốn thử giao diện mà không cần model, dùng bản giả lập (cổng `5001`):

```bash
pip install flask
```

```bash
python firmware/mock_ai.py
```

### 3. Thu nhận ảnh từ camera

```bash
pip install opencv-python numpy requests "python-socketio[client]"
```

Trước khi chạy, sửa phần `CONFIG` trong `firmware/realtime.py` cho đúng mạng của bạn (xem [Cấu hình](#cấu-hình)).

Trên AI Box với camera USB:

```bash
python firmware/realtime.py
```

Trên laptop với webcam:

```bash
python firmware/realtime.py --laptop
```

Sau đó mở tab **Dashboard** và bấm **Start AI**.

## Cấu hình

Trong `firmware/realtime.py`:

| Biến | Giá trị hiện tại | Ghi chú |
|---|---|---|
| `BACKEND_API_URL` | `http://10.42.0.1:5000/api/v1/inferences` | Đổi sang IP máy giám sát, hoặc `localhost` nếu chạy cùng máy |
| `BACKEND_SOCKET_URL` | `http://10.42.0.1:5000` | Như trên |
| `MODEL_URL` | `http://localhost:8080/image` | Dùng `http://127.0.0.1:5001/image` cho bản giả lập |
| `INFERENCE_INTERVAL` | `5.0` | Số giây giữa hai lần phân loại |
| `CONFIDENCE_THRESHOLD` | `0.50` | Ngưỡng cho luồng camera |

Biến môi trường của backend (có thể đặt trong `web-app/backend/.env.development`):

| Biến | Mặc định | Ghi chú |
|---|---|---|
| `PORT` | `5000` | Frontend đang trỏ cố định tới cổng này |
| `AI_MODEL_URL` | `http://10.42.0.10:8080/image` | Model dùng cho tab **Classify** |
| `CONFIDENCE_THRESHOLD` | `0.70` | Ngưỡng cho tab **Classify** |

## API

Tiền tố `/api/v1`:

| Phương thức | Đường dẫn | Chức năng |
|---|---|---|
| `GET` | `/stats` | Tổng số, tỷ lệ đạt, số lượng theo nhãn |
| `GET`, `POST` | `/telemetry` | Trạng thái và FPS của thiết bị |
| `GET`, `POST` | `/inferences` | Đọc lịch sử, ghi kết quả mới |
| `PATCH`, `DELETE` | `/inferences/:id/label` | Gán hoặc bỏ nhãn thủ công |
| `DELETE` | `/inferences/:id`, `/inferences`, `/inferences/all` | Xoá một, nhiều hoặc toàn bộ bản ghi |
| `POST` | `/inferences/cleanup` | Dọn bản ghi không còn ảnh |
| `POST` | `/snapshots` | Lưu ảnh chụp từ Dashboard |
| `POST` | `/classify` | Phân loại ảnh tải lên |

## Hạn chế và hướng phát triển

**Hạn chế**

- Dữ liệu huấn luyện chưa đủ đa dạng về điều kiện ánh sáng và góc chụp.
- Băng chuyền và cơ cấu gạt còn thủ công.
- Hệ thống mới được thử trong môi trường có kiểm soát, chưa đánh giá trong sản xuất thực tế.
- Chỉ đánh giá đặc trưng bề mặt của chuối, không xét chất lượng bên trong quả.

**Hướng phát triển**

- Mở rộng dữ liệu và hỗ trợ thêm nhiều loại nông sản.
- Dùng nhiều camera và cảm biến để loại bỏ điểm mù.
- Đồng bộ dữ liệu lên đám mây để phân tích xu hướng chất lượng.
- Tự động hoá cơ cấu chấp hành, giao tiếp qua PLC hoặc Modbus.

## Nhóm thực hiện

Lớp D22CQCI01-N. Giảng viên hướng dẫn: **Nguyễn Văn Hiền**.

| Thành viên | Vai trò |
|---|---|
| Nguyễn Ngọc Hồng Ánh (nhóm trưởng) | Edge AI & Firmware |
| Phan Ngọc Ngân | Frontend |
| Nguyễn Thiện Hưng | Backend |
| Võ Thị Kim Thoa | Hardware |

## Giấy phép

Dự án phục vụ mục đích học tập và nghiên cứu.
