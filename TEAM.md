# Team

## Thông tin nhóm

- Tên nhóm:
- Lớp / Level:
- Số thành viên: 5
- Repo nhóm: `K5-<Level>-DAY26-<TenNhom>-SequenceTrackingID`

## Thành viên

Nhóm gồm 5 người, mỗi người gán cuboid và tracking độc lập trên khúc được phân công. Lê Trung Tá phụ trách tổng hợp báo cáo và sổ quyết định; Trần Thọ Lâm phụ trách ghép, thống nhất ID và kiểm tra kỹ thuật. Đây là phương án phân công riêng đã thống nhất của nhóm.

STT của cả 5 người khớp với tên tệp cá nhân `1.json` đến `5.json` ở mỗi phase.

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------- |
|   1 | Đặng Anh Tuyền | 03039 | 26ai.tuyenda@vinuni.edu.vn | 0–5 | Nhóm trưởng, phân chia công việc; phụ trách cuboid và tracking khúc 0–5 |
|   2 | Nguyễn Cao Ngọc Đức | 03178 | 26ai.ducncn@vinuni.edu.vn | 5–10 | Gán cuboid và tracking độc lập |
|   3 | Lê Trung Tá | 03213 | ... | 10–15 | Gán cuboid và tracking; tổng hợp sổ quyết định và viết báo cáo nhóm |
|   4 | Nguyễn Thanh Quang | 03083 | 26ai.quangnt@vinuni.edu.vn | 15–20 | Gán cuboid và tracking độc lập |
|   5 | Trần Thọ Lâm | 03025 | ... | 20–24 | Gán cuboid và tracking; thống nhất gid, giữ sổ ID và kiểm chéo, ghép bài và kiểm tra kỹ thuật |

## Cách làm và bàn giao

- Cả 5 người làm độc lập cả Phase 1 (cuboid) và Phase 2 (tracking) trên khúc của mình, tính cả hai đầu. Người 1–4 mỗi người gán **6 frame**; Lâm gán **5 frame** và có thể làm sau khi rảnh, nhưng phải hoàn thành trước khi chốt bản ghép.
- Các frame **5, 10, 15, 20** được cả hai người liền kề cùng gán để đối chiếu khi ghép.
- Phase 1 để trống `gid`. Phase 2 có thể dùng `gid` riêng trong từng khúc; người 5 đối chiếu cùng một vật và đổi thành `gid` chung, không gộp vật chỉ vì trùng số ID cục bộ.
- Mỗi người chuẩn bị đủ 4 tệp: `nop_bai/p1/<STT>.json`, `nop_bai/p1/goc/<STT>.json`, `nop_bai/p2/<STT>.json`, `nop_bai/p2/goc/<STT>.json`. Giữ nguyên bản gốc trước sửa.
- Khi bàn giao cho Lâm, gửi kèm frame đã hoàn thành, mô tả vật ứng với từng `gid` cục bộ, các ca khó và lỗi chưa xử lý. Lâm cũng chuẩn bị đủ các tệp và ghi chú tương ứng cho khúc của mình.
- Lâm nhận bài đủ sớm để so frame trùng, tổng hợp khác biệt về lớp/kích thước/hướng, nối Track và thống nhất `gid`, rồi ghép thành `nop_bai/p1/nhom.json` và `nop_bai/p2/nhom.json`.
- Lâm kiểm tra toàn chuỗi 25 frame, chạy công cụ kiểm tra, cập nhật `SO_ID.csv` và `KIEM_CHEO.md` từ kết quả thực tế. Lâm gửi Tá số liệu bất đồng trước/sau ghép, kết quả kiểm tra và các lỗi còn mở; ca chưa rõ cần trao đổi lại với người gán.
- Tá nhận ghi chú ca khó và các quyết định đã được nhóm chốt để cập nhật `QUYET_DINH.md`; nhận báo cáo cá nhân của các thành viên và số liệu từ Lâm để viết `report/team/group_report.md`. Báo cáo nêu quy trình, số liệu bất đồng trước/sau, các ca khó và đóng góp từng người. Tá có thể chuẩn bị báo cáo song song, sau đó cập nhật số liệu cuối từ Lâm.
- Ai gán khúc nào chịu trách nhiệm về chất lượng và tự sửa lỗi nhãn trong khúc đó khi được phản hồi, kể cả frame gối. Lâm chịu trách nhiệm tổng hợp, đối chiếu, thống nhất ID và sửa lỗi ghép; các quyết định về vật chưa rõ phải xác nhận với người gán.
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
- **Bằng chứng gán nhãn của mỗi người:** `nop_bai/p1/goc/<STT>.json`, `nop_bai/p2/goc/<STT>.json`, ghi chú và các sửa đổi thực tế.
- **Bằng chứng tổng hợp bổ sung của Tá:** `QUYET_DINH.md` và `report/team/group_report.md`.
- **Bằng chứng kỹ thuật bổ sung của Lâm:** bản ghép `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, các dòng đã tổng hợp trong `KIEM_CHEO.md` / `SO_ID.csv` và số liệu kiểm tra bàn giao cho Tá.
