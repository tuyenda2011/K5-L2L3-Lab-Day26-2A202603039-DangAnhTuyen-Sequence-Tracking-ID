# Báo cáo nhóm — Day 26

> Bản dữ liệu tham khảo để nhóm tự hoàn thiện báo cáo theo RULES.md. Các kết quả chưa có biên bản hoặc chưa được Lâm tổng hợp được ghi rõ, không thay thế bằng số 0.

## 1. Thông tin nhóm

- Tên nhóm: Chưa được điền trong TEAM.md bản cung cấp; trưởng nhóm xác nhận.
- Số thành viên: 5.
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md).

| STT | Thành viên | MSSV | Frame | Vai trò theo phân công |
|---:|---|---|---|---|
| 1 | Đặng Anh Tuyền | 03039 | 0–5 | Trưởng nhóm, phân chia việc, cuboid và tracking |
| 2 | Nguyễn Cao Ngọc Đức | 03178 | 5–10 | Cuboid và tracking |
| 3 | Lê Trung Tá | 03213 | 10–15 | Cuboid, tracking, sổ quyết định và báo cáo nhóm |
| 4 | Nguyễn Thanh Quang | 03083 | 15–20 | Cuboid và tracking |
| 5 | Trần Thọ Lâm | 03025 | 20–24 | Cuboid, tracking, thống nhất gid, sổ ID, kiểm chéo, ghép và kiểm tra kỹ thuật |

## 2. Quy trình phối hợp và hiệu chỉnh

Dữ liệu phân công: nhóm làm độc lập trên các khúc; frame gối là 5, 10, 15 và 20. Phase 1 để trống gid; Phase 2 sử dụng gid cục bộ và Lâm phụ trách thống nhất ID toàn chuỗi. Bản gốc cá nhân được lưu riêng trước kiểm chéo.

Buổi hiệu chỉnh frame 0 và 12: chưa có biên bản, số điểm bất đồng ban đầu hoặc danh sách quy ước đã chốt. Nhóm tự bổ sung diễn biến thực tế.

Tiến độ theo lần kiểm kê file được cung cấp:

| STT | Phase 1 (file cá nhân chính) | Phase 2 (file cá nhân chính) |
|---:|---|---|
| 1 | Có | Có |
| 2 | Có | Chưa có |
| 3 | Có | Có |
| 4 | Chưa có | Chưa có |
| 5 | Có | Chưa có |

Tổng: P1 có 4/5 file chính, P2 có 2/5 file chính. Đây chỉ là tình trạng tồn tại file, không phải kết quả đạt chuẩn nhãn.

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | Chưa tổng hợp | Chưa tổng hợp | Chưa xác định tần suất; đã ghi nhận khác biệt số lượng, class, kích thước tại frame 10 |
| Phase 2 (`khac_biet_p2.csv`) | Chưa tổng hợp | Chưa tổng hợp | Chưa xác định tần suất; đã ghi nhận Track Outside, Shape chưa Merge và thiếu gid trong khúc 3 |

Chưa có hai CSV và bản ghép nhóm tại lần kiểm tra được cung cấp. Lâm cần bàn giao số liệu trước/sau ghép để nhóm tự cập nhật bảng.

Kết quả kiểm định kỹ thuật `python tools/kiem_tra.py --phase N --so-nguoi 5`:

| Phase | Lỗi | Cảnh báo | Kết quả |
|---|---:|---:|---|
| 1 | 5 | 1 | Chưa đạt |
| 2 | 17 | 1 | Chưa đạt |

Đây là số liệu kiểm định trước khi hoàn thiện tài liệu, không phải số dòng bất đồng của hai CSV. Lỗi ghi nhận gồm TEAM.md chưa đầy đủ, thiếu tệp cá nhân và bản ghép; Phase 2 còn thiếu sổ ID, biên bản kiểm chéo và báo cáo. Cảnh báo chung là sổ quyết định chưa có dòng quyết định.

## 4. Ba ca khó nhất

Ba ca có dữ liệu tham khảo từ khúc của Tá (nhóm cần xác nhận có phải ba ca khó nhất toàn nhóm và tự ghi cách chốt, lý do):

1. Frame 10 – số lượng đối tượng: Đức có 16 cuboid (11 Pedestrian, 3 Car, 1 Van, 1 Cyclist); Tá có 17 (13 Pedestrian, 2 Car, 1 Van, 1 Cyclist). Chưa có xác nhận đồng thuận về các vật khác nhau.
2. Frame 10 – class và kích thước: xe gần (32.16, 3.57) được gán Car và Van ở hai bản khác nhau; một số cuboid Pedestrian có kích thước lệch hơn 15%. Tá có commit cập nhật P1 `2d4eb1b`, nhưng chưa có biên bản chốt class/kích thước của nhóm.
3. Frame 10–15 – tracking: sáu Shape Pedestrian còn rời, một Track chỉ có keyframe Outside gần gid=16 và sáu mục thiếu gid tại lần kiểm tra P2 cá nhân gần nhất. Xử lý kỹ thuật được tạm hoãn, chưa xác nhận khắc phục hoặc chốt ID toàn nhóm.

## 5. Tổng hợp đóng góp

Chi tiết phân công nằm trong [TEAM.md](../../TEAM.md) và báo cáo cá nhân của từng thành viên. Tại thời điểm kiểm kê, đã xác nhận file chính của thành viên 1, 2, 3, 5 ở P1 và thành viên 1, 3 ở P2. Riêng Tá có đủ bốn tệp JSON cá nhân qua Test-Path, 102 Cuboid P1, và hai commit P1 đã xác nhận. Các đóng góp khác cần đối chiếu với báo cáo cá nhân và bằng chứng do từng thành viên cung cấp; không coi sự tồn tại file là đã hoàn thành kiểm định.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Nhóm tự thảo luận và ghi đề xuất thực tế. Các chủ đề có dữ liệu để xem xét: quy tắc xác định vật đủ điều kiện gán ở frame gối; cách chốt lớp Car/Van; cách kiểm kích thước và đáy cuboid; kiểm tra Track Outside, Shape chưa Merge và gid trước khi bàn giao; lưu số liệu bất đồng ở cả hai lần ghép. Chưa có xác nhận đây là đề xuất chính thức của nhóm.
