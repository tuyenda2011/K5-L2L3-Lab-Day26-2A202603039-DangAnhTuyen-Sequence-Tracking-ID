# Báo cáo cá nhân — Đặng Anh Tuyền — 03039

## 1. Thông tin thành viên

- Họ tên: Đặng Anh Tuyền.
- MSSV: 03039.
- Email: 26ai.tuyenda@vinuni.edu.vn.
- STT trong nhóm: 1, tương ứng tệp `1.json` ở mỗi phase.
- Khúc phụ trách: frame 0–5, tính cả hai đầu.
- Vai trò: nhóm trưởng, phân chia công việc và phụ trách gán nhãn khúc 0–5.

## 2. Phân chia công việc và điều phối

Tôi đảm nhận vai trò nhóm trưởng, xây dựng và chốt phương án phân công cho 5 thành viên, ghi nhận trong `TEAM.md`. Mỗi người phụ trách cả cuboid và tracking trên cùng khúc frame của mình; các đoạn liền kề có một frame chung để đối chiếu khi ghép.

| Thành viên | Frame phụ trách | Phần việc |
|---|---|---|
| Đặng Anh Tuyền | 0–5 | Nhóm trưởng, phân chia công việc; phụ trách gán nhãn khúc 0–5 |
| Nguyễn Cao Ngọc Đức | 5–10 | Cuboid và tracking trong khúc được giao |
| Lê Trung Tá | 10–15 | Cuboid và tracking; tổng hợp sổ quyết định và viết báo cáo nhóm |
| Nguyễn Thanh Quang | 15–20 | Cuboid và tracking trong khúc được giao |
| Trần Thọ Lâm | 20–24 | Cuboid và tracking; thống nhất gid, giữ sổ ID và kiểm chéo, ghép và kiểm tra kỹ thuật |

Tôi thống nhất các frame gối là 5, 10, 15 và 20; quy định mỗi người bàn giao JSON hai phase, bản sao trong `goc/`, mô tả gid và ghi chú ca khó. Người gán chịu trách nhiệm sửa lỗi nhãn trong khúc của mình. Tôi phân phần tổng hợp tài liệu và kỹ thuật cho hai người để giảm tải: Tá giữ sổ quyết định và viết báo cáo nhóm; Lâm giữ sổ ID, biên bản kiểm chéo, ghép và kiểm tra kết quả. Lâm gửi Tá số liệu bất đồng trước/sau và kết quả kiểm tra để hoàn thiện báo cáo. Lâm có thể thực hiện khúc cuối sau khi rảnh, trước khi nhóm chốt bản ghép.

## 3. Đóng góp và kết quả cá nhân

- **Phase 1:** tôi trực tiếp vẽ cuboid dạng Shape trên CVAT cho frame 0–5. Bản xuất có 107 Shape và không có Track.
- **Phase 2:** kết quả hiện tại có 19 Track, gid từ 1 đến 19, được lưu trong tệp JSON bàn giao.
- **Chuẩn bị bàn giao:** đã có tệp kết quả và bản sao trong `goc/` cho cả hai phase. Theo yêu cầu của tôi, bản P2 trong `goc/` đã được đồng bộ sau khi nối gid 15; nó không còn lưu trạng thái trước lần sửa này.
- **Hiệu chỉnh frame 0 và 12:** chưa có thông tin xác nhận hoàn thành buổi hiệu chỉnh chung của nhóm trong báo cáo này.
- **Kiểm chéo và ghép nhóm:** chưa xác nhận hoàn tất. Khúc của tôi cần được đối chiếu với Đức tại frame 5 trước khi chốt bản ghép.

Số lượng Shape theo frame trong bản Phase 1:

| Frame | Số Shape |
|---|---:|
| 0 | 14 |
| 1 | 18 |
| 2 | 19 |
| 3 | 19 |
| 4 | 18 |
| 5 | 19 |
| Tổng | 107 |

## 4. Bằng chứng

- Phân công nhóm: [TEAM.md](../../TEAM.md).
- Phase 1: [kết quả](../../nop_bai/p1/1.json), [bản gốc](../../nop_bai/p1/goc/1.json).
- Phase 2: [kết quả](../../nop_bai/p2/1.json), [bản sao đã đồng bộ](../../nop_bai/p2/goc/1.json).
- CVAT Phase 1: Task 43, Job 42.
- CVAT Phase 2: Task 44, Job 43.

## 5. Các điểm cần kiểm tra trước khi chốt

- Người đi bộ gid 15 có khối tại frame 1, 2, 3 và 5; frame 4 hiện được nội suy. Chưa xác nhận khối bị bỏ sót, vật bị che hay ra khỏi vùng gán, nên chưa chốt trạng thái Occluded/Outside cho frame này.
- Cần rà độ ổn định kích thước và hướng của từng Track; bản nối giữ hình học từ các Shape ban đầu.
- Cần đối chiếu và thống nhất gid với Đức tại frame 5; gid trong khúc cá nhân chưa mặc nhiên là gid cuối cùng của cả nhóm.
- Chỉ khúc 0–5 thuộc phạm vi bàn giao của tôi; không coi nội suy Track ngoài khúc là kết quả đã kiểm tra.

## 6. Tự đánh giá

Phần phân công và các tệp gán nhãn cá nhân đã được chuẩn bị. Tôi cần hoàn tất kiểm tra các điểm còn mở ở trên và ghi nhận kết quả kiểm chéo trước khi xác nhận chất lượng cuối cùng. Nhận xét cá nhân về khó khăn và bài học sẽ được tôi bổ sung sau khi rà soát.
