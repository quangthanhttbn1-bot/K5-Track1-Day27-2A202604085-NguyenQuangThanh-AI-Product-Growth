# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Nhà xe trả tiền, 1.200đ mỗi phút đàm thoại (Khối 1). Nhà xe đến với chúng tôi qua nền tảng phần mềm bán vé, và nền tảng lấy 50% doanh thu từ những nhà xe mà họ giới thiệu. Hành khách không trả đồng nào cho chúng tôi.
- Ai dùng: Người nói chuyện với bot mỗi ngày là hành khách gọi hotline nhà xe để đặt vé. Nhà xe chỉ bật bot rồi xem vé được ghi vào phần mềm, họ không dùng bot hằng ngày. Người trả tiền (nhà xe) và người dùng (hành khách) là hai bên khác nhau.
- Chạm người dùng cuối: Có hai lớp trung gian: nền tảng phần mềm (kênh phân phối) và nhà xe (chủ hotline, chủ khách). Chúng tôi chạm hành khách trực tiếp qua chính cuộc gọi: bot của chúng tôi nghe, hỏi và chốt vé, nên chúng tôi có log cuộc gọi, ghi âm, thời lượng và kết quả từng cuộc. Bot nói dưới tên nhà xe nên hành khách không thấy thương hiệu của chúng tôi, và chúng tôi không có kênh nào khác để liên lạc với họ ngoài cuộc gọi họ tự gọi tới.

## Câu chốt loại

- Loại: B2B2C
- Câu chốt: Chúng tôi là B2B2C vì tiền đến từ nhà xe được nền tảng phần mềm bán vé giới thiệu (nền tảng hưởng 50%), người dùng thật là hành khách của nhà xe, và chúng tôi chạm được họ qua chính cuộc gọi hotline mà bot nghe và xử lý, có log cuộc gọi trong tay, dù họ không thấy tên chúng tôi.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Partner activation: % nhà xe được nền tảng giới thiệu đã bật bot và có cuộc gọi thật | Đo được hôm nay | Ghép danh sách nhà xe nền tảng gửi sang (bảng giới thiệu chung hai bên) với log tổng đài theo số hotline của từng nhà xe |
| Time-to-first-value: số ngày từ lúc nhà xe ký đến vé đầu tiên đặt thành công qua bot | Chưa đo được, làm được trong 2 tuần | Cần ghi ngày ký vào CRM (hiện chỉ có trong email) và gắn sự kiện "vé đã tạo" khi bot ghi vé vào phần mềm nền tảng qua API tích hợp sẵn |
| Số nhà xe mới nền tảng giới thiệu mỗi tháng | Đo được hôm nay | Bảng giới thiệu chung với nền tảng, mỗi dòng có ngày gửi |
| Phút đàm thoại mỗi nhà xe mỗi tuần | Đo được hôm nay | Log tổng đài (CDR), cũng là số dùng để xuất hoá đơn cho nhà xe |
| Giữ chân nhà xe: % nhà xe còn có cuộc gọi qua bot ở tuần thứ 4 sau khi bật | Chưa đo được, làm được trong 2 tuần | Log đã có; cần dựng bảng theo nhóm tuần bật bot, và với nhà xe mới phải chờ đủ 4 tuần mới có số đầu tiên |
| Tỷ lệ cuộc gọi đặt vé thành công: % cuộc gọi có ý định đặt vé kết thúc bằng vé được tạo | Chưa đo được, làm được trong 2 tuần | Cần gắn nhãn ý định cuộc gọi (đặt vé / hỏi giờ / khiếu nại) từ bản ghi lời thoại, rồi ghép với sự kiện "vé đã tạo" qua API |
| Tỷ lệ chuyển sang nhân viên và cúp máy giữa chừng | Đo được hôm nay | Log tổng đài có sự kiện chuyển cuộc gọi và thời điểm hành khách gác máy |
| Hành khách quay lại: % số gọi đến đã từng đặt vé thành công qua bot trước đó | Chưa đo được, làm được trong 2 tuần | Cần băm (hash) số điện thoại gọi đến trong log để không lưu số thật, rồi ghép với sự kiện "vé đã tạo" |
| Hài lòng của hành khách sau cuộc gọi | Chưa biết cách đo | Hành khách là khách của nhà xe, chúng tôi không có kênh hỏi lại họ; hỏi khảo sát cuối cuộc gọi sẽ kéo dài phút tính tiền cho nhà xe và nhà xe chưa đồng ý; nhà xe có nhận khiếu nại nhưng không chia sẻ cho chúng tôi |
| Doanh thu từ nhà xe (phút × 1.200đ) | Đo được hôm nay | Hoá đơn hằng tháng xuất cho nhà xe từ log tổng đài; giá lấy từ Khối 1 |
| Lãi gộp sau chia cho nền tảng | Đo được hôm nay | Doanh thu trừ 50% chia nền tảng (báo cáo đối soát tháng) trừ chi phí AI (hoá đơn nhà cung cấp); theo Khối 1: (1.200 − 600 − 380) / 600 ≈ 36,7% |
| Chi phí AI mỗi phút theo hoá đơn tháng | Đo được hôm nay | Hoá đơn tháng của nhà cung cấp nhận giọng nói, mô hình ngôn ngữ, đọc giọng nói, tổng đài, chia cho tổng phút; Khối 1: 380đ/phút. Chỉ có số sau khi hết tháng |
| Chi phí AI mỗi cuộc gọi theo ngày | Chưa đo được, làm được trong 2 tuần | Cần ghi số giây nhận giọng nói, số token mô hình ngôn ngữ và số ký tự đọc giọng nói vào log của từng cuộc gọi, nhân với đơn giá từng nhà cung cấp |
| Mức độ nền tảng còn chủ động đẩy sản phẩm (nhà xe họ giới thiệu là nhà xe tốt hay nhà xe "thừa") | Chưa biết cách đo | Đội bán của nền tảng là của họ; chúng tôi không thấy họ chọn nhà xe nào để giới thiệu, ưu tiên ra sao, hay đang đẩy sản phẩm nào khác |
