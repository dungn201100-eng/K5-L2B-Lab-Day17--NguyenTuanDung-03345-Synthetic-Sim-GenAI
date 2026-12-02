# Ảnh sinh bằng AI

- **Model / công cụ:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (`diffusers.StableDiffusionPipeline`, `torch.float16`) chạy trên Google Colab GPU T4, kích thước ảnh `768×432`.
- **Prompt (5 nhóm G1–G5):**
  - **G1** (Trẻ em xuất hiện từ sau xe buýt đang đỗ): `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
  - **G2** (Đêm mưa, người băng qua đường): `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
  - **G3** (Ngõ hẹp ban ngày, nhiều người và xe đỗ): `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
  - **G4** (Sương mù hoặc ngược sáng): `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
  - **G5** (Giờ tan tầm đông đúc): `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`

## Thống kê số ảnh sinh ra và giữ lại

Ban đầu sinh 6 ảnh cho mỗi nhóm (tổng 30 ảnh), sau khi rà soát đã loại 6 ảnh lỗi nặng và giữ lại **24 ảnh** đưa vào gán nhãn (`ai_images/boxes.xml`):

| Nhóm | Kịch bản | Số ảnh sinh | Số ảnh giữ lại | Số ảnh loại | Danh sách file giữ lại |
|---|---|---:|---:|---:|---|
| **G1** | Trẻ em sau xe buýt đỗ | 6 | 5 | 1 | `g1_01`, `g1_02`, `g1_04`, `g1_05`, `g1_06` |
| **G2** | Đêm mưa, người băng qua | 6 | 5 | 1 | `g2_01`, `g2_02`, `g2_04`, `g2_05`, `g2_06` |
| **G3** | Ngõ hẹp ban ngày | 6 | 5 | 1 | `g3_02`, `g3_03`, `g3_04`, `g3_05`, `g3_06` |
| **G4** | Sương mù | 6 | 4 | 2 | `g4_01`, `g4_02`, `g4_03`, `g4_06` |
| **G5** | Giờ tan tầm đông đúc | 6 | 5 | 1 | `g5_01`, `g5_02`, `g5_03`, `g5_04`, `g5_06` |
| **Tổng** | **5 nhóm** | **30** | **24** | **6** | **Đạt yêu cầu ≥ 4 ảnh/nhóm** |

## Thống kê bounding box trong `ai_images/boxes.xml`

Tổng cộng **125 bounding box** được gán nhãn trên 24 ảnh (tất cả đều có `occluded="0"`):

| Nhóm | `person` | `car` | `bus` | Tổng box |
|---|---:|---:|---:|---:|
| **G1** (5 ảnh) | 7 | 7 | 3 | 17 |
| **G2** (5 ảnh) | 5 | 5 | 0 | 10 |
| **G3** (5 ảnh) | 10 | 2 | 0 | 12 |
| **G4** (4 ảnh) | 3 | 1 | 1 | 5 |
| **G5** (5 ảnh) | 21 | 52 | 8 | 81 |
| **Tổng cộng** | **46** | **67** | **12** | **125** |

## Lỗi thường gặp ở ảnh AI

1. **Biến dạng hình học ở người và phương tiện:** Ở các cảnh đông đúc (G5) hoặc chủ thể nhỏ/xa (G1, G4), Stable Diffusion v1.5 dễ làm méo chi tay chân người, biến dạng đầu/đuôi ô tô, hoặc khiến người đi xe máy dính liền vào thân xe.
2. **Sai lệch góc nhìn camera hành trình (dashcam):** Một số ảnh bị nâng góc máy lên cao như góc nhìn từ tầng 2 hoặc cầu vượt (ví dụ `g5_01.png`) thay vì góc dashcam ngang tầm mắt lái xe.
3. **Không bám sát đủ chi tiết trong prompt:** Một số ảnh G1 không có xe buýt mà thay bằng ô tô con đỗ lề đường (`g1_01.png`), hoặc nhóm G4 chỉ có 1 xe ở xa mà thiếu hẳn xe buýt.
4. **Chi tiết văn bản và vật thể nhỏ bị nhòe/ảo:** Biển số xe, biển hiệu đường phố, dây điện chằng chịt trong ngõ (G3) bị biến thành ký tự vô nghĩa; ảnh đêm mưa (G2) bị bokeh/nhòe nặng ở hậu cảnh khiến người và xe phía xa khó phân biệt ranh giới để kẻ box.

## So sánh ảnh AI với lô CARLA S-01

| Tiêu chí | Lô CARLA S-01 (`carla_review.md`) | Lô ảnh AI (Stable Diffusion v1.5) |
|---|---|---|
| **Bối cảnh & độ đa dạng** | Gò bó trong bản đồ Town03 kiểu Âu–Mỹ; 30/30 frame lặp lại bố cục 1 xe buýt Fuso Rosa ngang 90° + 1 người áo đỏ. | Bối cảnh Việt Nam đa dạng và tự nhiên hơn hẳn: ngõ hẹp dây điện (G3), đường phố đông xe máy/ô tô (G5), khu dân cư (G1), đường sương mù (G4). |
| **Hiệu ứng thời tiết** | Chưa đạt kịch bản: mặt đường chỉ hơi ẩm bóng, hoàn toàn thiếu hạt mưa rơi và sương mù. | Tái hiện tốt phản chiếu mặt đường đêm mưa (G2) và màn sương mù dày làm giảm tầm nhìn (G4). |
| **Tính nhất quán vật lý & góc máy** | Rất ổn định: góc camera cố định chuẩn dashcam (cao 1,6 m, FOV 90°), tỷ lệ hình học xe/người chuẩn xác (chỉ lỗi xuyên vật thể ở vài frame). | Không đồng đều: dễ méo hình người/xe ở xa, đôi khi lệch góc camera lên cao hoặc thiếu đối tượng chính trong prompt, phải lọc bỏ 6/30 ảnh hỏng. |
| **Nhãn (Annotation)** | Tự động sinh kèm 2D box + segmentation mask + `visibility`; rất nhanh nhưng dính box rác dưới gầm xe (`vis < 0.1`, chiều cao vài px). | Phải gán nhãn 2D box thủ công hoàn toàn (`boxes.xml`), không có mask hay độ che khuất tự động; bù lại kiểm soát sạch 100% đối tượng nhìn thấy được. |
| **Mật độ & phân bố lớp** | Thưa thớt so với ngưỡng 40 xe / 20 người (chủ yếu 1 `bus` + 1 `person`, rất ít `car`). | Phân bố phong phú hơn hẳn ở nhóm đông đúc (riêng G5 đóng góp 52 `car`, 21 `person`, 8 `bus`), giúp bổ sung tốt ca giao thông dày đặc mà CARLA thiếu. |
