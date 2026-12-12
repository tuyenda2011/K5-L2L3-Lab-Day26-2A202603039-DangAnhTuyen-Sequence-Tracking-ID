# Báo cáo cá nhân — Nguyễn Thanh Quang

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thanh Quang
- MSSV: 2A202603083
- Email: 26ai.quangnt@vinuni.edu.vn
- STT trong nhóm: 4
- Khúc phụ trách: frame 15–20, gồm hai frame gối 15 và 20
- Vai trò: gán cuboid, tracking và tự kiểm tra chất lượng khúc phụ trách

## 2. Phần việc phụ trách

Thực hiện trên Task 3 / Job 3 cho Phase 1 và Task 4 / Job 4 tạo từ backup gốc cho Phase 2. Tôi tự gán thủ công cuboid 3D trên CVAT bằng cách phân tích camera và LiDAR, gắn track và `gid`, sau đó kiểm tra JSON xuất ra. Dữ liệu được rà soát bằng camera, point cloud và các hình chiếu BEV, Top, Side, Front.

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

- Đã fetch `origin/main` tới `48ce562` và đọc `nop_bai/p1/2.json` trên main để đối chiếu định dạng. Tệp đó dùng `label` và thuộc tính `name`; không sao chép annotation.
- Đã xuất backup chính thức từ CVAT Task 3 và Task 4, lưu ngoài repo tại `D:\day26\member4-cvat-backups-20261212\`. Task 3 có 39 cuboid Shape, 0 Track; Task 4 có 7 Track, 41 keyframe. Sau khi đổi ID API sang tên theo schema Task, nhãn, hình học, source metadata và GID khớp giữa annotation API và backup. Mapping đầy đủ (label ID / attribute spec ID theo thứ tự `occlusion`, `truncated`, `uncertain`, `gid`): Task 3 Car 11/16–19, Van 12/20–23, Truck 13/24–27, Pedestrian 14/28–31, Cyclist 15/32–35; Task 4 Car 16/36–39, Van 17/40–43, Truck 18/44–47, Pedestrian 19/48–51, Cyclist 20/52–55. Task 4 có GID 1–7.
- Phát hiện chênh lệch giá trị thuộc tính: trong API annotation và bốn JSON cá nhân, `truncated`/`uncertain` có giá trị `khÃ´ng`; trong backup chính thức giá trị là `không`. Chênh lệch xuất hiện ở 39 cuboid và 41 keyframe, hai thuộc tính mỗi khối. Tôi xác nhận các cuboid và Track trong phần việc của mình được tự gán thủ công trên CVAT. JSON vẫn ghi `source: auto`; riêng metadata này không xác định được công cụ nào tạo annotation.
- Đã chạy `doc()` và `khoi()` từ `tools/ghep.py` trên bản sao riêng của cả bốn JSON cá nhân. `doc()` đọc được cả bốn; `khoi()` đều lỗi `KeyError: 'label'` vì JSON dùng `label_id`/`spec_id`, còn hàm ghép đang cần `label`/`name`. Do lỗi này chưa tạo được đầu ra ghép và chưa xác nhận việc bảo toàn Track/GID sau ghép. Không dùng dữ liệu lặp hoặc annotation giả để thử ghép.
- Checker chính thức nhóm 5 chạy với UTF-8: Phase 1 **CHƯA ĐẠT, 12 lỗi**; Phase 2 **CHƯA ĐẠT, 25 lỗi**. Các lỗi hiển thị tập trung ở hồ sơ nhóm và tệp của thành viên khác còn thiếu; kết quả này không chứng minh bốn JSON cá nhân ghép được. Mỗi phase có hai cảnh báo ZIP backup ngoài `cvat/`; không đưa các ZIP vào repo.
- Chất lượng cuboid bằng quan sát camera/point cloud, phép chiếu camera–LiDAR và seam với thành viên 3/5 chưa được xác minh lại trong đợt rà soát kỹ thuật này. Việc đối chiếu seam vẫn chờ JSON của hai khúc đó.
- Không sửa bốn JSON cá nhân hoặc bản gốc trong `goc/`. Do Phase 1 có thể đã qua checkpoint đóng băng, cách xử lý schema và chênh lệch thuộc tính đang chờ Lead xác nhận trên PR #1.
