# Team

## Thông tin nhóm

- Tên nhóm:
- Lớp / Level:
- Số thành viên: 5
- Repo nhóm: `K5-<Level>-DAY26-<TenNhom>-SequenceTrackingID`

## Thành viên

Nhóm gồm 5 người: người 1–4 gán nhãn độc lập, người 5 tổng hợp và ghép kết quả. Đây là phương án phân công riêng đã thống nhất của nhóm.

STT của người 1–4 khớp với tên tệp cá nhân `1.json` đến `4.json` ở mỗi phase. Người 5 phụ trách kết quả ghép, không có khúc frame gán riêng.

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------- |
|   1 | Đặng Anh Tuyền | 03039 | 26ai.tuyenda@vinuni.edu.vn | 0–6 | Gán cuboid và tracking độc lập |
|   2 | Nguyễn Cao Ngọc Đức | 03178 | 26ai.ducncn@vinuni.edu.vn | 6–12 | Gán cuboid và tracking độc lập |
|   3 | Lê Trung Tá | 03213 | ... | 12–18 | Gán cuboid và tracking độc lập |
|   4 | Nguyễn Thanh Quang | 03083 | 26ai.quangnt@vinuni.edu.vn | 18–24 | Gán cuboid và tracking độc lập |
|   5 | Trần Thọ Lâm | 03025 | ... | Tổng hợp 0–24 | Xử lý frame trùng, thống nhất gid, ghép bài, kiểm tra và tổng hợp báo cáo nhóm |

## Cách làm và bàn giao

- Người 1–4 làm song song cả Phase 1 (cuboid) và Phase 2 (tracking) trên khúc của mình, tính cả hai đầu. Mỗi người gán đúng **7 frame**.
- Các frame **6, 12, 18** được cả hai người liền kề cùng gán để người 5 đối chiếu khi ghép.
- Phase 1 để trống `gid`. Phase 2 có thể dùng `gid` riêng trong từng khúc; người 5 đối chiếu cùng một vật và đổi thành `gid` chung, không gộp vật chỉ vì trùng số ID cục bộ.
- Mỗi người 1–4 bàn giao `nop_bai/p1/<STT>.json`, `nop_bai/p2/<STT>.json`, bản gốc tương ứng trong `goc/` và ghi chú các ca khó. Giữ nguyên bản gốc trước sửa.
- Người 5 nhận bài đủ sớm để so frame trùng, xử lý khác biệt về lớp/kích thước/hướng, nối Track và thống nhất `gid`, rồi ghép thành `nop_bai/p1/nhom.json` và `nop_bai/p2/nhom.json`.
- Người 5 kiểm tra toàn chuỗi 25 frame, chạy công cụ kiểm tra, tổng hợp `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` từ kết quả thực tế và viết `report/team/group_report.md`. Ca chưa rõ cần trao đổi lại với người gán.
- Mỗi thành viên tự viết báo cáo cá nhân, ghi đúng phần việc đã thực hiện.

## Cá nhân

Mỗi thành viên đồng thời tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/<MSSV>_<HoTen>.md
```

Ví dụ: `report/team/20241234_NguyenVanAn.md`.

### <HoVaTen>-<MSSV>

- **STT & khúc phụ trách:** ...
- **Vai trò & phần việc cụ thể:** ...
- **Bằng chứng người 1–4:** `nop_bai/p1/goc/<STT>.json`, `nop_bai/p2/goc/<STT>.json`, ghi chú và các sửa đổi thực tế.
- **Bằng chứng người 5:** bản ghép `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, các dòng đã tổng hợp trong `QUYET_DINH.md` / `KIEM_CHEO.md` / `SO_ID.csv` và `report/team/group_report.md`.
