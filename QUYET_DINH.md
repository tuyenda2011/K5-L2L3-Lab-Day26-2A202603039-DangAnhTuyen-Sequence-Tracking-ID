# Sổ quyết định

> Bản đối chiếu dữ liệu để thành viên hoàn thiện. Các dòng dưới đây là ca cần chốt, không phải biên bản đồng thuận đã được xác nhận. Người giữ sổ bổ sung quyết định và lý do thực tế trước khi nộp.

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 10 – Pedestrian | Đức có 11 Pedestrian, Tá có 13. Tá có bốn tâm X âm không có trong bản của Đức; Đức có hai tâm gần (23.32, 8.59) và (23.45, 7.93) không có trong bản của Tá. Những vật nào đủ điều kiện gán? | Chờ thành viên ghi quyết định thực tế sau đối chiếu camera và point cloud. | Lê Trung Tá (phụ trách sổ) |
| 2 | Frame 10 – phương tiện gần (32.16, 3.57) | Đức gán Car, Tá gán Van. Lớp nào đúng? | Chưa có xác nhận chốt class; bản P1 của Tá vẫn có 2 Car và 1 Van tại frame 10. | Lê Trung Tá (phụ trách sổ) |
| 3 | Frame 10 – Van gần (31.40, 0.34) | Có trong bản của Đức nhưng không có trong bản của Tá. Có đủ điều kiện gán nhãn không? | Chờ ghi kết quả xác minh thực tế. | Lê Trung Tá (phụ trách sổ) |
| 4 | Frame 10 – Pedestrian gần (14.27, -8.29) | Chiều đo đầu của kích thước là 0.46 m ở bản Đức và 1.08 m ở bản Tá trước sửa; chênh lệch vượt ngưỡng kiểm chéo 15%. | Tá đã cập nhật P1 (commit `2d4eb1b`); chưa có thông tin chốt kích thước của nhóm. | Lê Trung Tá (phụ trách sổ) |
| 5 | Frame 10–15 – Pedestrian gần (22.28, -9.16) ở frame 10 | Sáu Shape còn lại có phải cùng một vật? Tâm Z tăng từ -0.85 m lên 0.06 m; cần kiểm tra đáy Cuboid tại frame 13–15. | Lần kiểm tra P2 gần nhất còn 6 Shape; chưa xác nhận đã Merge hoặc sửa độ cao. | Lê Trung Tá (phụ trách sổ) |
| 6 | Frame 10–13 – Pedestrian gần (32.99, -5.30) | Track không có gid, mọi keyframe đều Outside; tại frame 10, tâm XY chỉ cách Track gid=16 khoảng 0.03 m. Có phải Track dư không? | Tạm hoãn xử lý kỹ thuật; chưa có bằng chứng xóa Track hoặc quyết định chung của nhóm. | Lê Trung Tá (phụ trách sổ) |
