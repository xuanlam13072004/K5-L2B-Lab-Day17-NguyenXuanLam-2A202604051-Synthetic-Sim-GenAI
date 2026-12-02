# Ảnh sinh bằng AI

- Model / công cụ: `stable-diffusion-v1-5/stable-diffusion-v1-5` (chạy trên Google Colab T4 GPU với `diffusers`, `torch.float16`, kích thước `768×432`).
- Prompt (ghi các prompt đã dùng):
  - **G1 (Trẻ em xuất hiện từ sau xe buýt đang đỗ):** `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
  - **G2 (Đêm mưa, người băng qua đường):** `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
  - **G3 (Ngõ hẹp ban ngày, nhiều người và xe đỗ):** `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
  - **G4 (Sương mù hoặc ngược sáng):** `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
  - **G5 (Giờ tan tầm đông đúc):** `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
- Số ảnh sinh ra: 30 (6 ảnh/nhóm × 5 nhóm) — Số ảnh giữ lại: 24 (G1: 5, G2: 4, G3: 6, G4: 4, G5: 5). Đã loại 6 ảnh hỏng/không đạt (`g1_06.png` không có xe buýt và người bị dính biến dạng; `g2_03.png`, `g2_06.png` góc nhìn sát mặt nước nhòe ánh đèn không rõ vật thể; `g4_04.png`, `g4_05.png` đường trống hoàn toàn không có xe hay người; `g5_03.png` nhòe chuyển động và biến dạng xe/người nặng).
- Lỗi thường gặp ở ảnh AI:
  - Khuôn mặt, tay chân người đi bộ và chi tiết biển số xe bị mờ, méo hoặc dính vào xe hai bánh (nhất là ở G1, G3, G5).
  - Một số ảnh sai góc nhìn dashcam: góc máy bị hạ sát mặt đường/vũng nước ở cảnh đêm mưa (G2) hoặc bị nâng cao như góc cầu vượt ở cảnh giờ tan tầm (G5).
  - Thiếu đối tượng theo prompt: một số ảnh G4 chỉ sinh ra đường và cây cối trong sương mù mà bỏ quên xe buýt/người; ảnh G2 khó sinh rõ người băng qua đường giữa ánh đèn neon nhòe.
  - Hình dáng xe cộ ở cảnh đông đúc (G5) đôi khi bị biến dạng, pha trộn giữa ô tô và xe máy/xe ba bánh.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn CARLA:** Bối cảnh mang đậm đặc trưng đường phố Việt Nam (nhà ống, dây điện chằng chịt, biển hiệu, ngõ hẹp, xe cộ và trang phục đa dạng), không bị lặp lại một mẫu người hay một đoạn đường như Town03; tái hiện tốt các điều kiện thời tiết khắc nghiệt tự nhiên hơn (sương mù dày đặc ở G4, ánh đèn phản chiếu đêm mưa ở G2, mật độ giao thông đông đúc ở G5).
  - **Kém CARLA:** Không có nhãn tự động chính xác (pixel-perfect mask, bounding box, `visibility`) mà phải gán nhãn thủ công; hình học vật thể và giải phẫu người dễ bị biến dạng (artifact của Stable Diffusion 1.5), khó kiểm soát chính xác vị trí tương đối giữa các đối tượng (ví dụ khó ép trẻ em đứng ló nửa người từ sau xe buýt) và không có tính liên tục theo chuỗi frame (temporal consistency).
