# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 Partner activation ⏹
- NẾU: L1 < 30% (đỏ)
- TRONG: 2 nhóm tuần ký liên tiếp (mỗi nhóm đã đủ 30 ngày)
- VÀ: mỗi nhóm có ít nhất 5 nhà xe đã ký; nhóm nào dưới 5 thì gộp với nhóm kế tiếp rồi mới tính
- THÌ: Dừng nhận nhà xe mới từ nền tảng trong 4 tuần; dồn đội triển khai gọi cho từng nhà xe đã ký mà chưa đủ 30 cuộc gọi thật, hẹn một buổi ngồi cùng nhân viên nhà xe chuyển hotline sang bot, và ghi lại lý do từng nhà xe chưa bật
- KHÔNG THÌ: Không xin nền tảng giới thiệu thêm nhà xe hay đi tìm nền tảng thứ hai để bù số; không đưa "số nhà xe đã ký" vào báo cáo tăng trưởng gửi sếp hay nhà đầu tư

## Luật 2 · O1 Chi phí AI mỗi phút ⏹
- NẾU: O1 > 380đ/phút (đỏ, trung bình 7 ngày)
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có ít nhất 5.000 phút tính tiền, để vài cuộc gọi dài bất thường không kéo lệch trung bình
- THÌ: Dừng đẩy thêm thay đổi prompt, mô hình hay giọng đọc; lấy 20 cuộc gọi có chi phí mỗi phút cao nhất, tách chi phí theo bốn khoản (nhận giọng nói, mô hình ngôn ngữ, đọc giọng nói, tổng đài) và theo loại cuộc gọi (hỏi giờ, đặt vé, đổi vé); quay về phiên bản trước chỉ cho thay đổi gây ra khoản tăng, chạy thử lại 50 cuộc gọi mẫu trước khi đẩy lên
- KHÔNG THÌ: Không đổi ngay sang mô hình hay dịch vụ nhận giọng nói rẻ nhất khi chưa chạy thử trên cùng tập cuộc gọi và so O2; không tăng giá phút với nhà xe để bù chi phí

## Luật 3 · O4 Ký xong bao lâu có hành khách thật đầu tiên
- NẾU: O4 > 60 ngày (đỏ)
- TRONG: 2 tuần liên tiếp
- VÀ: có ít nhất 3 nhà xe đã ký quá 30 ngày mà chưa có cuộc gọi thật nào
- THÌ: Gọi cho từng nhà xe ký quá 30 ngày chưa có cuộc gọi thật, đặt lịch đội triển khai cài chuyển hotline cùng họ trong tuần đó; viết checklist cài đặt một trang và gửi kèm ngay khi nhà xe ký
- KHÔNG THÌ: Không tặng phút miễn phí hay giảm giá để "dụ" nhà xe bật bot: nhà xe chậm vì khâu cài đặt hotline, không phải vì giá

## Luật 4 · G2 Lãi gộp sau chia ⏹
- NẾU: G2 < 36,7% (đỏ)
- TRONG: 2 tháng đối soát liên tiếp
- VÀ: đã đối chiếu hoá đơn nhà cung cấp với log phút của cùng tháng và loại được chi phí ghi lệch kỳ, tức mức đỏ là thật chứ không do hoá đơn về muộn
- THÌ: Đàm phán lại phần chia với nền tảng xuống tối đa 47% (với chi phí AI 380đ/phút thì doanh thu thuần cần ≥ 380 ÷ 60% ≈ 633đ/phút, tức phần chia ≤ (1.200 − 633) ÷ 1.200 ≈ 47%); dừng nhận nhà xe mới qua nền tảng cho tới khi ký phụ lục mới
- KHÔNG THÌ: Không cố bù bằng cách ký thêm nhà xe hay đẩy thêm phút: mỗi phút thêm vẫn mang cùng biên mỏng đó, bán nhiều hơn không làm biên dày lên

## Luật 5 · O2 Tỷ lệ chuyển nhân viên hoặc cúp máy
- NẾU: O2 cao hơn mốc TỰ ĐO của chính nó (trung bình 2 tuần 14/12–27/12/2026) từ 5 điểm % trở lên
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có ít nhất 1.000 cuộc gọi hành khách thật
- THÌ: Nghe lại 50 cuộc gọi chọn có chủ đích (20 cúp máy giữa chừng, 20 chuyển nhân viên, 10 bot tự xử lý nhưng dài bất thường), gắn nhãn lý do (không nghe rõ giọng, hiểu sai ý định, thiếu dữ liệu chuyến, lỗi API đặt vé, khách muốn gặp người, bot trả lời sai), sửa luồng cho lý do đứng đầu; đóng băng việc bật bot cho tuyến hay nhà xe có kịch bản mới cho tới khi O2 về lại dưới mức kích hoạt
- KHÔNG THÌ: Không tắt hay giấu nút chuyển sang nhân viên để kéo O2 xuống, và không ép bot giữ lại các yêu cầu cần người (đổi vé, huỷ vé, khiếu nại): hành khách sẽ kẹt với bot, nhà xe mất vé và rời đi

Ghi chú luật 5: O2 chưa có ngưỡng xanh / vàng / đỏ (TỰ ĐO, có mốc ngày 28/12/2026), nên luật dùng mức tăng so với chính mốc đó. Mức 5 điểm % là mức tăng đủ lớn để không phải dao động tuần thường; nó chỉ dùng tới khi có mốc thật ngày 28/12/2026.

## Guardrail

- Khi đẩy O1 (chi phí AI mỗi phút) xuống, O2 không được cao hơn mức tuần trước khi thay đổi quá 2 điểm %; vượt thì thay đổi đó không tính là thắng và phải quay về bản cũ, dù chi phí đã giảm.
- Khi đẩy L1 (kích hoạt nhà xe) lên, O2 của nhóm nhà xe mới không được cao hơn nhóm nhà xe cũ quá 3 điểm %; vượt nghĩa là đang bật bot cho nhà xe chưa sẵn sàng, kích hoạt đó không tính là thắng.
- Khi đẩy bất kỳ chỉ số nào ở trên, số cuộc gọi bot báo "đã đặt vé" mà phần mềm nền tảng không có mã vé tương ứng phải bằng 0. Chỉ cần một ca là tắt chức năng tự chốt vé, chuyển các cuộc đặt vé sang nhân viên ngay trong ngày, không chờ đủ 2 tuần hay đủ mẫu.
