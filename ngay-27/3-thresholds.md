# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

Số dùng từ Khối 1 (bài C): nhà xe trả 1.200đ/phút · chia nền tảng 50% · chi phí AI 380đ/phút · mục tiêu lãi gộp sau chia ≥ 40%. Mức NGÀNH lấy từ slide "Bộ chỉ số B2B2C" của deck Day 27 (L1, O4). Deck cũng có mức cho lãi gộp sau chia (xanh > 50%, đỏ < 35%), nhưng G2 dùng mức TỰ TÍNH từ mục tiêu 40% của chính công ty trong Khối 1, chặt hơn mức đỏ của deck. Các chỉ số còn lại không có trong Khối 1 hay deck, nên để TỰ ĐO, không bịa số.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Partner activation 30 ngày | > 60% | 30–60% | < 30% | NGÀNH: deck Day 27, slide "Bộ chỉ số B2B2C", mức đèn của "% đối tác đã ký có người dùng thật trong 30 ngày" · kiểm tra 14/12/2026 | Dùng nguyên mức của deck (chú thích cuối slide nói các mức này là số người làm deck đo và suy ra, không phải khảo sát ngành rộng) vì đây là đèn bật trước của mô hình, và định nghĩa của mình chặt hơn deck (phải đủ 30 cuộc gọi thật, không chỉ có một người dùng) nên khó xanh hơn, không dễ hơn |
| L2 | Tỷ lệ đặt vé thành công qua bot | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, cần 2 tuần gắn nhãn ý định và sự kiện "vé đã tạo" đến 28/12/2026, đo 2 chu kỳ từ 28/12/2026, dự kiến có mốc ngày 11/01/2027 | Chỉ số này hôm nay chưa đo được (Trạm 1), đặt mức trước khi có một con số nào là đoán |
| O1 | Chi phí AI mỗi phút đàm thoại (theo ngày, trung bình 7 ngày) | ≤ 360đ/phút | 361–380đ/phút | > 380đ/phút | TỰ TÍNH: xem phép tính O1 | 360đ là mức trần để lãi gộp sau chia đạt 40%, còn 380đ là mức Khối 1 đã dùng để lập kế hoạch, vượt mức đó là đang xấu đi so với chính kế hoạch |
| O2 | Tỷ lệ chuyển nhân viên hoặc cúp máy giữa chừng | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026 (tuần 14/12 và 21/12, log tổng đài đã có), dự kiến có mốc ngày 28/12/2026 | Log đã có sẵn nên chỉ cần hai tuần là có mốc, không cần đoán |
| O3 | Giữ chân nhà xe tuần 8 | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026 (nhóm ký tuần 14/12 và 21/12, mỗi nhóm cần đủ 8 tuần), dự kiến có mốc ngày 15/02/2027 | Deck không có mức cho giữ chân đối tác và Khối 1 không có số để suy ra, nên phải chờ hai nhóm đầu đi hết tuần thứ 8 |
| O4 | Ký xong bao lâu có hành khách thật đầu tiên | < 30 ngày | 30–60 ngày | > 60 ngày | NGÀNH: deck Day 27, slide "Bộ chỉ số B2B2C", mức đèn của "Ký xong bao lâu thì có người dùng cuối đầu tiên" (deck chỉ ghi xanh và đỏ, vàng là khoảng giữa) · kiểm tra 14/12/2026 | Mốc xanh 30 ngày khớp cửa sổ của L1: nhà xe nào quá 30 ngày chưa có cuộc gọi thật thì chắc chắn rơi khỏi L1 |
| G1 | Doanh thu thuần sau chia | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 01/12/2026 (tháng 12/2026 và 01/2027), dự kiến có mốc ngày 05/02/2027 khi chốt đối soát tháng 1 | Khối 1 không có mục tiêu doanh thu hay chi phí cố định, nên không suy ngược được mức doanh thu cần đạt |
| G2 | Lãi gộp sau chia | ≥ 40% | 36,7% – dưới 40% | < 36,7% | TỰ TÍNH: xem phép tính G2 | 40% là mục tiêu công ty trong Khối 1, còn 36,7% là lãi gộp khi chi phí AI đúng 380đ/phút như kế hoạch, thấp hơn mức đó nghĩa là chi phí đã vượt kế hoạch |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### O1

- Doanh thu thuần sau chia mỗi phút = 1.200đ × (1 − 50%) = 600đ
- Muốn lãi gộp sau chia ≥ 40% thì chi phí AI tối đa mỗi phút = 600đ × (1 − 40%) = 360đ → **Xanh ≤ 360đ/phút**
- Chi phí AI trong Khối 1 = 380đ/phút → lãi gộp = (600 − 380) ÷ 600 = 220 ÷ 600 ≈ 36,7%, tức đang hụt mục tiêu ngay từ đầu
- Khoảng phải giảm = 380 − 360 = 20đ/phút ≈ 5,3% chi phí AI hiện tại
- **Vàng 361–380đ/phút**: chưa đạt mục tiêu nhưng chưa tệ hơn kế hoạch. **Đỏ > 380đ/phút**: tệ hơn chính con số Khối 1 đã dùng để lập kế hoạch
- Độ nhạy: mỗi 10đ/phút chi phí AI tăng thêm làm lãi gộp giảm 10 ÷ 600 ≈ 1,7 điểm %
- Đo theo ngày (trung bình 7 ngày) để bắt trước khi hoá đơn tháng về, tức sớm hơn G2 khoảng 4–5 tuần

### G2

- Lãi gộp sau chia = (doanh thu thuần sau chia − chi phí AI) ÷ doanh thu thuần sau chia
- Mục tiêu công ty trong Khối 1: ≥ 40% → **Xanh ≥ 40%** (tương đương chi phí AI ≤ 600 × 60% = 360đ/phút)
- Ở chi phí AI theo kế hoạch 380đ/phút: (600 − 380) ÷ 600 ≈ 36,7% → **Vàng 36,7% – dưới 40%**
- **Đỏ < 36,7%**: tương đương chi phí AI > 380đ/phút, tức đã vượt kế hoạch
- Kiểm chéo với O1: ngưỡng của O1 và G2 cùng suy từ một phép tính, nên O1 đỏ hôm nay sẽ hiện thành G2 đỏ khi hoá đơn tháng về
