# Ảnh sinh bằng AI

## Công cụ và dữ liệu

- Model / công cụ: OpenAI built-in image generator; ảnh được sinh dạng contact sheet 2x2 rồi cắt thành 20 ảnh dashcam riêng. Nếu đổi sang Gemini, giữ nguyên nhóm và cập nhật dòng này cùng prompt thực tế.
- Số ảnh sinh ban đầu: 5 contact sheet, tương đương 20 panel ảnh.
- Số ảnh giữ lại: 20 ảnh, gồm 4 ảnh cho mỗi nhóm G1–G5.
- Kích thước ảnh sau khi cắt: 960×540 px.
- Box: YOLO11n được dùng để đề xuất ban đầu; sau đó toàn bộ box được rà và chỉnh thủ công trên CVAT task #66/job #56 theo taxonomy `person`, `car`, `bus`. File cuối trong `ai_images/boxes.xml` có 100 box cho 20 ảnh: 36 `person`, 48 `car`, 16 `bus`.

## Prompt đã dùng

### G1 — Người trẻ xuất hiện từ sau xe buýt đang đỗ

`Photorealistic 2x2 contact sheet, four distinct separate 16:9 dashcam photographs for a road-safety dataset. Vietnamese residential street in daytime, parked city bus, a young pedestrian emerging from behind the bus, cars visible naturally. Realistic dashboard-camera perspective, varied positions and distances, anatomically correct people and vehicles, no text, no labels, no borders, no watermark.`

### G2 — Đêm mưa, người băng qua đường

`Photorealistic 2x2 contact sheet, four distinct separate 16:9 dashcam photographs for a road-safety dataset. Hanoi street at night in heavy rain, wet road reflections, adult pedestrians crossing, city bus and cars, realistic dashboard-camera perspective, varied positions and distances, no text, no labels, no borders, no watermark.`

### G3 — Ngõ hẹp ban ngày

`Photorealistic 2x2 contact sheet, four distinct separate 16:9 dashcam photographs for a road-safety dataset. Narrow Vietnamese alley in daytime, parked cars, several adult pedestrians walking, realistic dashboard-camera perspective, varied compositions, no text, no labels, no borders, no watermark.`

### G4 — Sương mù hoặc ngược sáng

`Photorealistic 2x2 contact sheet, four distinct separate 16:9 dashcam photographs for a road-safety dataset. Vietnamese road in dense fog or strong backlight, bus and cars ahead, adult pedestrian on roadside, realistic dashboard-camera perspective, varied visibility, no text, no labels, no borders, no watermark.`

### G5 — Giờ tan tầm đông đúc

`Photorealistic 2x2 contact sheet, four distinct separate 16:9 dashcam photographs for a road-safety dataset. Crowded Vietnamese city street at rush hour, buses, cars, adult pedestrians, realistic dashboard-camera perspective, varied positions and traffic density, no text, no labels, no borders, no watermark.`

## Kiểm tra theo nhóm

| Nhóm | Ảnh | Đặc điểm chính | Lỗi/nhận xét |
|---|---:|---|---|
| G1 | 4 | Bus đỗ bên phải, người trẻ bước ra, car ở nền | Bù ca person bị bus che; rà box person ở mép bus. |
| G2 | 4 | Đêm mưa, phản xạ đèn và người qua đường | Có chói sáng; rà box person nhỏ và car bị mưa che. |
| G3 | 4 | Ngõ hẹp, xe đỗ, nhiều người | Bù bối cảnh mà CARLA thiếu; rà box chồng lấn. |
| G4 | 4 | Sương mù/ngược sáng, bus và car xa | Ca visibility thấp; không mở rộng box ra vùng sương. |
| G5 | 4 | Giao thông đông, nhiều bus/car/person | Bù mật độ và tương tác nhiều lớp; rà box nhỏ/chồng lấn. |

### Kiểm tra định lượng sau khi rà box

| Nhóm | Số ảnh | `person` | `car` | `bus` | Ghi chú QA |
|---|---:|---:|---:|---:|---|
| G1 | 4 | 3 | 10 | 4 | `g1_01.png` không có person nhìn thấy; giữ như hard case và không tạo box giả. |
| G2 | 4 | 6 | 8 | 3 | Người qua đường và xe trong mưa đã được rà box theo phần nhìn thấy. |
| G3 | 4 | 16 | 9 | 0 | Đúng mục tiêu ngõ hẹp; nhóm này không bắt buộc phải có bus. |
| G4 | 4 | 3 | 7 | 4 | Vật thể xa/sương mù được kiểm tra, box không mở rộng ra vùng sương. |
| G5 | 4 | 8 | 14 | 5 | Có mật độ xe và người cao hơn, cần lưu ý các vật thể nhỏ ở xa. |

Tổng cộng có 20 ảnh và 100 bounding box hợp lệ: 36 `person`, 48 `car`, 16 `bus`. Các box đều nằm trong ảnh 960×540, có kích thước dương và chỉ dùng ba lớp theo taxonomy của bài. Việc giữ `g1_01.png` không có box `person` là chủ ý kiểm soát chất lượng: không gán nhãn cho vật thể không quan sát được, đồng thời ghi nhận đây là sai lệch nội dung so với prompt G1 để tránh thổi phồng kết quả.

## Lỗi thường gặp và cách xử lý

- Vật thể ở xa hoặc bị sương/mưa che có box nhỏ; kiểm tra thủ công và bỏ vật dưới khoảng 20×20 px nếu không đủ rõ.
- Các box cuối đã được kiểm tra thủ công trên CVAT; nếu cần chỉnh tiếp có thể mở lại task #66/job #56 hoặc chạy `python scripts/label_ai.py --resume ai_images/boxes.xml`.
- Không gán nhãn xe máy/xe đạp; chỉ giữ `person`, `car`, `bus`.

## So với CARLA

Ảnh AI đa dạng hơn về bối cảnh Việt Nam, sương mù, giao lộ, mật độ xe và góc nhìn dashcam; G2 có mưa và phản xạ đèn rõ hơn lô CARLA. Nhược điểm là không có ground truth mô phỏng, một số hình người/xe có thể sai chi tiết, box cần kiểm tra thủ công và phân phối không hoàn toàn đồng nhất với Town03. Ảnh AI dùng để bù ca thiếu, không thay thế toàn bộ dữ liệu CARLA.
