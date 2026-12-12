# Báo cáo cá nhân — Nguyễn Thanh Quang

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thanh Quang
- MSSV: 2A202603083
- Email: 26ai.quangnt@vinuni.edu.vn
- STT trong nhóm: 4
- Khúc phụ trách: frame 15–20, gồm hai frame gối 15 và 20
- Vai trò: gán cuboid, tracking và tự kiểm tra chất lượng khúc phụ trách

## 2. Phần việc phụ trách

Thực hiện trên Task 3 / Job 3 cho Phase 1 và Task 4 / Job 4 tạo từ backup gốc cho Phase 2. Phân tích camera và LiDAR, ghi nhãn cuboid 3D, gắn track và `gid`, sau đó kiểm tra JSON xuất ra. Dữ liệu được rà soát bằng camera, point cloud và các hình chiếu BEV, Top, Side, Front.

## 3. Đóng góp cụ thể

- **Phase 1 (cuboid):** 39 cuboid trên sáu frame: Car 5, Van 6, Truck 6, Pedestrian 22. Cyclist không xuất hiện đủ điều kiện: xe đạp thấy trong camera đang đỗ, không có người đạp nên không gán Cyclist.
- **Điều kiện khoảng cách và điểm:** tâm cuboid được ghi nhận trong khoảng 10,5–26,5 m; mọi cuboid đang hiển thị chứa ít nhất 18 điểm LiDAR, dưới ngưỡng cho phép 40 m và trên ngưỡng tối thiểu 10 điểm. Điểm nằm trong khối được đếm từ PCD từng frame.
- **Hình học và thuộc tính:** dùng kích thước tham khảo Car 4,2 × 1,8 × 1,5 m; Van 4,8 × 1,9 × 2,0 m; Truck 6,0 × 2,3 × 2,8 m; Pedestrian 0,6–0,65 × 0,6–0,65 × 1,75 m. Rà vị trí, cao độ, hướng, độ khít và các thuộc tính `occlusion`, `truncated`, `uncertain`. Van được đánh dấu `truncated=có` ở frame 20; một pedestrian lề trái được đánh dấu `occlusion=2` ở frame 17–18 và ra khỏi vùng ở frame 19.
- **Phase 2 (tracking & `gid`):** 7 Track, 41 keyframe cuboid. GID cục bộ: 1 Car, 2 Van, 3 Truck, 4–6 ba Pedestrian bên phải, 7 Pedestrian lề trái. Không có GID lặp hoặc phân mảnh trong khúc; Car Outside ở frame 20 và pedestrian lề trái Outside ở frame 19.
- **Kiểm chéo:** đã tự rà sáu frame ở camera, BEV, Top, Side, Front; kiểm tra điểm LiDAR trong từng khối, các thuộc tính và tính liên tục Track. Đối chiếu chéo seam với JSON của thành viên 3 và 5 chưa thực hiện được vì hiện chưa có tệp của hai khúc đó trong workspace. GID ở frame 15/20 là GID cục bộ để người tổng hợp đối chiếu trước khi ghép.

## 4. Bằng chứng

- Phase 1 trước tự rà: `nop_bai/p1/goc/4.json`
- Phase 1 sau tự rà: `nop_bai/p1/4.json`
- Phase 2 trước tự rà: `nop_bai/p2/goc/4.json`
- Phase 2 sau tự rà: `nop_bai/p2/4.json`
- Task 3 / Job 3: 39 cuboid, 0 Track
- Task 4 / Job 4: 7 Track, 41 keyframe; GID 1–7 duy nhất
- Backup gốc `cvat/d26_nhom_backup.zip` được giữ nguyên

## 5. Tự đánh giá và bài học rút ra

Các xe và nhóm người đi bộ có điểm LiDAR đủ ngưỡng, nhưng người ở xa và người bị che cần được rà trong từng hình chiếu. Xe đạp đỗ không đồng nghĩa với Cyclist. GID trong khúc riêng chỉ là ID bàn giao; cần so sánh frame gối với hai thành viên kề trước khi xem là GID thống nhất của cả nhóm.

## 6. Kết quả rà soát bổ sung

- Đối chiếu bản sao JSON cá nhân với bản xuất annotation chính thức của Task 3 và Task 4: số lượng cuboid, Track, keyframe, lớp và thuộc tính khớp sau khi quy đổi định dạng.
- Task 3 có 39 cuboid và không có Track. Task 4 có 7 Track, 41 keyframe và GID cục bộ từ 1 đến 7.
- Sáu frame 15–20 có dữ liệu camera liên kết và point cloud. Point cloud có các trường XYZ và intensity. Không tìm thấy thông số nội tại camera, ngoại tại camera hoặc ma trận biến đổi LiDAR–camera; vì vậy chưa xác minh được phép chiếu hay liên kết camera–LiDAR.
- Checker Phase 1 báo 12 lỗi và Phase 2 báo 25 lỗi, tập trung ở hồ sơ nhóm và dữ liệu các thành viên khác còn thiếu. Không có lỗi cấu trúc trên hai JSON cá nhân số 4 trong lần chạy này.
- Không sửa bốn JSON cá nhân hoặc bản gốc trong lần rà soát bổ sung; số liệu baseline nêu trên được giữ nguyên. Việc đối chiếu GID tại frame gối với thành viên 3 và 5 vẫn chờ dữ liệu của hai khúc.
