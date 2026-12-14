# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Tổng đài AI đặt vé qua nền tảng phần mềm nhà xe
- Loại: B2B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Partner activation 30 ngày · hiện 2/14 ≈ 14,3% · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Partner activation 30 ngày | 2/14 ≈ 14,3%: chỉ 2 nhà xe có cuộc gọi thật trong 30 ngày sau ký (ngày 9 và 21). Đọc lỏng không tính cửa sổ 30 ngày: 5/14 ≈ 35,7% | > 60% / 30–60% / < 30% | NGÀNH: deck Day 27 · kiểm tra 14/12/2026 | O3, G1 | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ đặt vé thành công qua bot | Khối 2 không có | chưa có mốc | TỰ ĐO | O3 | XÁM |
| VẬN HÀNH | O1 | Chi phí AI mỗi phút (theo ngày) | Khối 2 không có chi phí thật; hai nhà xe phàn nàn bot "nói dài" là dấu hiệu chi phí đọc giọng nói mỗi phút có thể tăng | ≤ 360 / 361–380 / > 380 đ/phút | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O2 | Tỷ lệ chuyển nhân viên hoặc cúp máy | 31% chuyển cho người (chưa có phần cúp máy, chưa có mốc để so) | chưa có mốc | TỰ ĐO | L2, O3 | XÁM |
| VẬN HÀNH | O3 | Giữ chân nhà xe tuần 8 | Khối 2 không chia theo nhóm tuần ký | chưa có mốc | TỰ ĐO | G1 | XÁM |
| VẬN HÀNH | O4 | Ký xong bao lâu có hành khách thật đầu tiên | trung vị của 9, 21, 34, 58, 75 = 34 ngày (9 nhà xe chưa có cuộc gọi nào không nằm trong trung vị) | < 30 / 30–60 / > 60 ngày | NGÀNH: deck Day 27 · kiểm tra 14/12/2026 | L1, O3 | VÀNG |
| KẾT QUẢ | G1 | Doanh thu thuần sau chia | 66.000 phút × 600đ = 39,6 triệu đồng/tháng (tổng 41.000 + 12.000 + 9.000 + 3.000 + 1.000) | chưa có mốc | TỰ ĐO | | XÁM |
| KẾT QUẢ | G2 | Lãi gộp sau chia | Khối 2 không có chi phí AI thật; nếu vẫn 380đ/phút thì (600 − 380) ÷ 600 ≈ 36,7% | ≥ 40% / 36,7–40% / < 36,7% | TỰ TÍNH | | XÁM |

Ngoài dashboard, hai chỉ số trong bộ B2B2C của deck tính được từ Khối 2, đều ĐỎ theo mức của deck: một nhà xe chiếm 41.000 ÷ 66.000 ≈ 62,1% tổng phút (đỏ > 60%), và lượng dùng tăng (66.000 − 38.000) ÷ 38.000 ≈ 73,7% so với tháng trước (đỏ > 40%). Doanh thu đang dựa vào một nhà xe trên một nền tảng.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 < 30% TRONG 2 nhóm tuần ký liên tiếp VÀ mỗi nhóm ≥ 5 nhà xe THÌ dừng nhận nhà xe mới 4 tuần, gọi từng nhà xe chưa kích hoạt để cài chuyển hotline cùng họ KHÔNG THÌ xin thêm nhà xe hay tìm nền tảng thứ hai để bù số, hay khoe "số nhà xe đã ký".
2. ⏹ NẾU O1 > 380đ/phút TRONG 2 tuần liên tiếp VÀ mỗi tuần ≥ 5.000 phút THÌ dừng đẩy thay đổi bot, tách chi phí 20 cuộc gọi đắt nhất theo khoản và loại cuộc gọi, quay về bản trước chỉ cho thay đổi gây tăng KHÔNG THÌ đổi ngay sang mô hình rẻ nhất chưa thử, hay tăng giá phút.
3. NẾU O4 > 60 ngày TRONG 2 tuần liên tiếp VÀ ≥ 3 nhà xe ký quá 30 ngày chưa có cuộc gọi THÌ gọi từng nhà xe đó, cài chuyển hotline cùng họ trong tuần, gửi checklist cài đặt khi ký KHÔNG THÌ tặng phút miễn phí hay giảm giá.
4. ⏹ NẾU G2 < 36,7% TRONG 2 tháng đối soát liên tiếp VÀ đã đối chiếu hoá đơn với log phút để loại chi phí ghi lệch kỳ THÌ đàm phán phần chia nền tảng xuống ≤ 47%, dừng nhận nhà xe mới tới khi ký phụ lục KHÔNG THÌ ký thêm nhà xe hay đẩy thêm phút để bù biên.
5. NẾU O2 cao hơn mốc của chính nó ≥ 5 điểm % TRONG 2 tuần liên tiếp VÀ mỗi tuần ≥ 1.000 cuộc gọi THÌ nghe 50 cuộc gọi chọn có chủ đích (20 cúp máy, 20 chuyển người, 10 dài bất thường), sửa luồng có lý do đứng đầu KHÔNG THÌ tắt nút chuyển sang nhân viên hay ép bot giữ yêu cầu đổi, huỷ vé.

- GUARDRAIL: Khi kéo O1 xuống, O2 không được tăng quá 2 điểm % so với tuần trước thay đổi; khi đẩy L1 lên, O2 của nhóm nhà xe mới không được cao hơn nhóm cũ quá 3 điểm %. Vượt thì không tính là thắng. Số lần bot báo "đã đặt vé" mà nền tảng không có mã vé phải bằng 0: một ca là tắt tự chốt vé ngay trong ngày.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, vì L1 = 2/14 ≈ 14,3% < 30% suốt 60 ngày đầu. Chia 14 nhà xe thành 2 nhóm 30 ngày (khoảng 7 nhà xe mỗi nhóm, đủ ≥ 5): chỉ có 2 nhà xe đạt, nên nhóm tốt nhất cũng chỉ 2/7 ≈ 28,6% < 30%, cả hai nhóm đều đỏ. Các luật khác chưa chạy: Luật 3 cần O4 > 60 ngày (đang 34); Luật 2, 4, 5 chưa có số chi phí AI thật hay mốc O2. Luật đã được red-team sau khi tô màu; chỉ sửa vế THÌ, VÀ và guardrail, không sửa ngưỡng hay vế NẾU, nên luật chạy đầu tiên không đổi.

Giới hạn của lập luận trên: Khối 2 không ghi ngày ký từng nhà xe, nên việc chia 2 nhóm 30 ngày là giả định; vài nhà xe ký gần đây có thể chưa đủ 30 ngày.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | Số nhà xe đã ký chưa bật bot được gọi và ghi lại lý do | 9/9 nhà xe có lý do ghi lại, trong đó ít nhất 5 nhà xe đã có buổi ngồi cài chuyển hotline | File bảng lý do 9 nhà xe (tên nhà xe, ngày gọi, lý do, người gọi) và lịch các buổi cài đặt | FIX: cử trưởng nhóm triển khai tự gọi các nhà xe còn thiếu trong 1 tuần; đây là lần FIX duy nhất cho vấn đề kích hoạt |
| Ngày 60 (12/02/2027) | L1 của nhóm ký sau 14/12/2026 | ≥ 30% (ra khỏi ĐỎ) | Bảng ghép danh sách giới thiệu với log tổng đài theo hotline từng nhà xe | PIVOT: thôi dựa vào nền tảng làm kênh chính, chuyển sang bán thẳng cho nhà xe giống 2 nhà xe đã kích hoạt nhanh nhất |
| Ngày 90 (14/03/2027) | G2 tính bằng hoá đơn nhà cung cấp AI thật | ≥ 40% | Hoá đơn tháng 2/2027 của nhà cung cấp nhận giọng nói, mô hình ngôn ngữ, đọc giọng nói, tổng đài và báo cáo đối soát với nền tảng | PIVOT: đổi điều khoản với nền tảng (chia ≤ 47%) hoặc đổi cách tính giá với nhà xe; không ký thêm nhà xe khi biên chưa đạt |

- KILL CRITERIA: Nếu đến 14/03/2027 L1 của các nhóm ký sau 14/12/2026 vẫn dưới 30% dù đã chạy Luật 1 và Luật 3, thì dừng kênh nền tảng phần mềm và không nhận thêm nhà xe qua nền tảng.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Tỷ lệ đặt vé thành công qua bot | Gắn nhãn ý định cuộc gọi và sự kiện "vé đã tạo" qua API của nền tảng | 11/01/2027 |
| O1 · Chi phí AI mỗi phút theo ngày | Ghi giây nhận giọng nói, token mô hình ngôn ngữ, ký tự đọc giọng nói vào log từng cuộc gọi, nhân đơn giá | 28/12/2026 |
| O2 · Tỷ lệ chuyển nhân viên hoặc cúp máy | Đã có 31% chuyển người; cần thêm số cúp máy giữa chừng từ log và 2 tuần làm mốc | 28/12/2026 |
| O3 · Giữ chân nhà xe tuần 8 | Bảng theo nhóm tuần ký, chờ hai nhóm đầu đi hết tuần thứ 8 | 15/02/2027 |
| G1 · Doanh thu thuần sau chia | Đã có 39,6 triệu đồng tháng này; cần đủ 2 tháng đối soát để làm mốc | 05/02/2027 |
| G2 · Lãi gộp sau chia | Hoá đơn tháng thật của nhà cung cấp AI (Khối 2 chỉ có phút, không có chi phí) | 05/01/2027 |
