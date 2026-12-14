# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude (Claude Code, trong ứng dụng Claude trên máy tính), dùng một phiên duy nhất cho cả bài. Claude đọc đề trong repo, soạn nháp từng file, chạy `scripts/kiem_nop_bai.py` và commit, push theo yêu cầu của tôi. Tôi chọn bài, đưa slide deck, quyết định từng bước và cho phép commit.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài C và giải thích mục đích, đầu ra của lab | Tôi chọn bài C; Claude giải thích đề và mô hình 3 bên | Đối chiếu với docs/01, docs/02 và RUBRIC trong repo |
| Trạm 1: chốt B2B2C, bảng đo được / chưa đo được | Claude soạn nháp; tôi đưa ảnh slide "Bộ chỉ số B2B2C" của deck | Bản đầu Claude tự liệt kê chỉ số khi chưa có deck; sau khi tôi đưa slide, bổ sung đủ 6 chỉ số của deck vào bảng. Script báo Trạm 1 hết ✗ |
| Trạm 2: chọn 8 chỉ số, viết thẻ đèn | Claude soạn nháp, tôi duyệt | Khi có slide deck, đổi L1 từ cửa sổ 14 ngày sang 30 ngày cho khớp đèn ★ của deck; dời O3 từ tuần 4 sang tuần 8 vì trùng cửa sổ L1; đổi O4 sang "cuộc gọi thật đầu tiên" để đo được ngay từ log |
| Không đưa vào dashboard "một đối tác chiếm bao nhiêu % lượng dùng" và "lượng dùng chênh tháng trước" của deck | Claude đề xuất, tôi đồng ý | Bảng giới hạn 8 chỉ số; hai chỉ số này vẫn nằm trong bảng Trạm 1 và được tính riêng ở Trạm 5 (62,1% và 73,7%, đều đỏ theo deck) |
| Trạm 3: ngưỡng TỰ TÍNH cho O1 và G2 | Claude tính, Claude chạy lại bằng Python, tôi bấm máy tính lại | 1.200 × 50% = 600đ; 600 × 60% = 360đ; (600 − 380) ÷ 600 ≈ 36,7%; 10 ÷ 600 ≈ 1,7 điểm % cho mỗi 10đ. Kết quả khớp |
| Trạm 3: nguồn ngưỡng L1 và O4 | Claude đề xuất NGÀNH từ slide deck tôi đưa | Giữ nhãn NGÀNH vì docs/05 cho phép dùng mức đèn trong deck; ghi thật ở cột lý do rằng slide nói các mức này do người làm deck tự đo, tự tính |
| Từ chối dùng mức lãi gộp của deck (đỏ < 35%) cho G2 | Tôi quyết theo đề xuất của Claude | Giữ mức TỰ TÍNH từ mục tiêu 40% của chính công ty trong Khối 1, vì chặt hơn mức của deck |
| Không bịa số ngành cho L2, O2, O3, G1 | Claude và tôi | Khối 1 và deck không có số, nên để TỰ ĐO có ngày bắt đầu đo và ngày có mốc |
| Commit ngưỡng trước khi mở Khối 2 | Tôi yêu cầu, Claude chạy git | Script báo "Ngưỡng commit 24c29a4, dashboard tô màu ở commit sau (f194fd5)"; Claude chỉ đọc docs/08 sau khi đã push 24c29a4 |
| Trạm 4: 5 luật, 3 luật ⏹, guardrail | Claude soạn nháp dựa trên khung 2 luật mẫu trong slide tôi đưa | Luật 1 và 4 lấy ý từ slide nhưng viết lại cho bài C. Mức 47% ở Luật 4 tự tính: 380 ÷ 60% ≈ 633đ; (1.200 − 633) ÷ 1.200 ≈ 47%; kiểm ngược 1.200 × 53% = 636đ, (636 − 380) ÷ 636 ≈ 40,3% |
| Luật 5 dùng mức "tăng 5 điểm % so với mốc" | Claude đề xuất, tôi chấp nhận và biết đây là điểm yếu | O2 chưa có ngưỡng nên mức 5 điểm % là ước lượng, không có nguồn; ghi rõ trong 4-rules.md |
| Trạm 5: tô màu bằng Khối 2 | Claude tính, chạy lại bằng Python | L1 = 2/14 ≈ 14,3% (chỉ 2 nhà xe có cuộc gọi trong 30 ngày: ngày 9 và 21); trung vị 9, 21, 34, 58, 75 = 34; tổng phút 66.000, 66.000 × 600 = 39,6 triệu đồng; 41.000 ÷ 66.000 ≈ 62,1%; (66.000 − 38.000) ÷ 38.000 ≈ 73,7%. Tô theo đúng ngưỡng đã commit, không sửa ngưỡng |
| Chọn luật chạy đầu tiên và 3 cổng 90 ngày | Claude soạn nháp, tôi duyệt | Chỉ Luật 1 đủ NẾU, TRONG, VÀ; Luật 3 chưa chạy vì O4 = 34 ngày chưa vượt 60. Ghi rõ giả định chia 14 nhà xe thành 2 nhóm 30 ngày vì Khối 2 không có ngày ký từng nhà xe |
| Red-team 5 luật bằng prompt docs/06, sau khi đã tô màu | Một chat AI khác soi; tôi và Claude lọc từng điểm | Nguyên tắc: không sửa ngưỡng và vế NẾU sau khi đã thấy Khối 2, chỉ sửa vế THÌ, VÀ, guardrail; luật chạy đầu tiên vẫn là Luật 1 |
| AI red-team nói chia 47% chỉ cho biên 39,67% | AI tính sai, tôi bác | AI giữ mẫu số 600đ thay vì 636đ; tính lại (636 − 380) ÷ 636 ≈ 40,25%, chính AI cũng tự đính chính ở cuối. Giữ mức 47% |
| Luật 2: không quay về bản cũ toàn bộ, phải tìm nguyên nhân trước | AI đề xuất, tôi nhận | Sửa THÌ: tách chi phí 20 cuộc gọi đắt nhất theo khoản và loại cuộc gọi, chỉ quay về thay đổi gây tăng, chạy thử 50 cuộc gọi. Ví dụ trung bình che cuộc gọi đắt (0,8 × 250 + 0,2 × 875 = 375đ) tôi tính lại thấy đúng |
| Luật 4 phụ thuộc Luật 2, và hoá đơn về muộn gây báo nhầm | AI đề xuất, tôi nhận | Đổi vế VÀ thành đối chiếu hoá đơn với log phút cùng tháng, bỏ điều kiện "Luật 2 đã chạy" |
| Luật 5: lấy mẫu có chủ đích, phân loại lý do, không ép bot giữ yêu cầu cần người | AI đề xuất, tôi nhận | Sửa THÌ thành mẫu 20 cúp máy, 20 chuyển người, 10 dài bất thường với 6 nhãn lý do; thêm vào KHÔNG THÌ |
| Luật 5 và guardrail: thêm ngưỡng tuyệt đối O2 > 25% | AI đề xuất, tôi từ chối | 25% không có nguồn (O2 là TỰ ĐO, có mốc 28/12/2026); thêm sau khi thấy Khối 2 (O2 = 31%) là sửa luật theo số. Để chu kỳ sau |
| Luật 3: dùng trung vị che nhà xe bị bỏ quên; nên cảnh báo từ ngày 14 | AI đề xuất, tôi ghi nhận nhưng chưa sửa vế NẾU | Khối 2 cho thấy đúng lỗ hổng này (9 nhà xe chưa có cuộc gọi không nằm trong trung vị 34 ngày). Không sửa NẾU sau khi thấy số; sửa ở chu kỳ đo sau |
| Luật 1: báo nhầm vì nhu cầu thấp theo mùa; gọi 9 nhà xe là quá sức đội 3 người | AI đề xuất, tôi giữ nguyên | Tháng 12 đến 1 là mùa cao điểm trước Tết nên nhu cầu thấp khó là lý do; 9 cuộc gọi trong 4 tuần dừng nhận nhà xe là làm được. Cuộc gọi nội bộ, thử nghiệm đã nằm trong cột không đếm của L1 |
| Thêm Luật 6 về tỷ lệ đặt vé thành công ≥ 90% | AI đề xuất, tôi từ chối một phần | Không thêm luật thứ 6 vì đề yêu cầu 5 luật và 90% không có nguồn; L2 đã có trên dashboard (TỰ ĐO). Nhận ý "bot không được báo đã đặt vé khi nền tảng không có mã vé" và thêm thành guardrail mức 0 ca |
