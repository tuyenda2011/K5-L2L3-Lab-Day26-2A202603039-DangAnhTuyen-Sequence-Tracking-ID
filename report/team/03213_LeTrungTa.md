# Báo cáo cá nhân — Lê Trung Tá-03213

> Bản dữ liệu tham khảo đã đối chiếu với TEAM.md, backup P1 và các kết quả PowerShell được cung cấp. Thành viên tự viết phần nhận xét, xác nhận quyết định và hoàn thiện báo cáo theo RULES.md trước khi nộp.

## 1. Thông tin thành viên

- Họ tên: Lê Trung Tá
- MSSV: 2A202603213
- Email: 26ai.talt@vinuni.edu.vn
- STT trong nhóm (khớp tên tệp JSON): 3
- Khúc phụ trách (frame): 10–15 (6 frame, tính cả hai đầu).
- Vai trò trong nhóm: Gán cuboid và tracking; tổng hợp sổ quyết định và viết báo cáo nhóm.

## 2. Phần việc phụ trách

Thông tin phân công từ TEAM.md:

- Gán Cuboid 3D và tracking độc lập trên frame 10–15.
- Đối chiếu frame 10 với thành viên 2 và frame 15 với thành viên 4; sửa nhãn cá nhân theo phản hồi.
- Bàn giao kết quả, mô tả vật theo gid cục bộ và lỗi còn mở cho Trần Thọ Lâm.
- Tổng hợp QUYET_DINH.md và group_report.md từ các quyết định và số liệu thực tế của nhóm.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Chưa có biên bản hoặc số liệu xác nhận buổi hiệu chỉnh chung; thành viên tự bổ sung phần đã thực hiện.
- **Phase 1 (cuboid):** Bản backup P1 sau sửa có 102 Cuboid Shape, 0 Track, đúng frame 10–15; mỗi frame có 17 cuboid. Phân bố: 78 Pedestrian, 12 Car, 6 Van, 6 Cyclist, 0 Truck. Bản gốc và bản nộp đã được kiểm tra tồn tại.
- **Kiểm chéo & sửa lỗi:** Đã đối chiếu frame 10 với Nguyễn Cao Ngọc Đức: 16 và 17 cuboid; chênh lệch về số lượng Pedestrian, lớp Car/Van và kích thước. Commit bản gốc `77c4d47`; commit sau kiểm chéo `2d4eb1b`. Chưa có biên bản quyết định cuối cùng; chưa đối chiếu frame 15 do thiếu bài của thành viên 4 tại lần kiểm tra gần nhất.
- **Phase 2 (tracking & `gid`):** Đã thực hiện Merge và gán gid trên khúc cá nhân. Lần kiểm tra gần nhất có 17 Track (16 Track có keyframe hiện diện ở đủ sáu frame; 1 Track chỉ có keyframe Outside), 6 Shape, 6 mục thiếu gid, 0 gid trùng và 0 gid sai định dạng trong các giá trị đã điền. Các lỗi này được tạm hoãn; chưa có dữ liệu xác nhận đã khắc phục. Đã tạo `gid_LeTrungTa.csv` để hỗ trợ bàn giao; chưa xác nhận đã gửi Lâm. Phase 2 thực hiện từ P1 cá nhân, chưa xác nhận đồng bộ ID toàn chuỗi.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`.
- Bản sau sửa / bản nộp hiện có: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`.
- Kết quả Test-Path: cả 4 đường dẫn trả về True; chưa xác nhận chất lượng toàn bộ nhãn hoặc lịch sử push P2 từ riêng phép kiểm tra này.
- Commit Phase 1: `77c4d47`, `2d4eb1b`.
- Tài liệu liên quan: `QUYET_DINH.md`, `gid_LeTrungTa.csv`, `report/team/group_report.md`.
- `SO_ID.csv` và `KIEM_CHEO.md` ở thư mục gốc chưa có tại lần kiểm tra được cung cấp.

## 5. Tự đánh giá và bài học rút ra

Thành viên tự viết dựa trên trải nghiệm thực tế: cách căn cuboid theo hình chiếu, xử lý bất đồng frame gối, nhận diện cùng một vật khi Merge, kiểm soát Outside và gid, và bài học từ lỗi còn tồn tại. Nêu rõ điều đã làm tốt, điều chưa đạt và cách cải thiện; không ghi nhận lỗi đã sửa nếu chưa xác minh.
