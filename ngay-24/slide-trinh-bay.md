# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

<!-- Câu đầu tiên: quyết định + giá bán + 1 lý do bằng số. Ví dụ dạng câu: "Đề xuất [Làm / Thử nghiệm nhỏ … / Dừng], giá [số và cách tính tiền], vì [một con số chính]." Thử nghiệm nhỏ thì ghi quy mô và thời hạn. -->


Tôi đề xuất **Thử nghiệm nhỏ SổSạch với 12 văn phòng trong 3 tháng**, giá **1.990.000 đồng/tháng gồm 1.000 hóa đơn, vượt 2.200 đồng/hóa đơn**, vì NPV cơ sở dương **935,46 triệu** nhưng kịch bản xấu hết tiền **tháng 7**.

- Chỉ mở rộng khi doanh thu/khách ≥3,714 triệu/tháng, churn ≤3% và CAC ≤9 triệu.
- Từ tháng 1: hoãn tuyển, thu hẹp đội, giới hạn chi cố định 100 triệu/tháng; đây là kế hoạch, chưa tính vào NPV đã nêu.
- Nguồn: Đề bài 1 trong `docs/02-ba-de-gia-dinh.md`; mọi số đầu vào là giả định của đề.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704,37 đồng/hóa đơn | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,77% | Sheet 4, C7 |
| LTV ÷ CAC | 10,11 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,61 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,30 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,00 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,46 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −5.001,50 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 7 | Sheet 5, D47 |

Tiền mặt thấp nhất: cơ sở **173,35 triệu** (không hết tiền trong 24 tháng), xấu **−3.088,74 triệu**. LTV tính trên lợi nhuận gộp: cơ sở **91,01 triệu**, xấu **35,17 triệu**; dự án hoàn vốn ở tháng **21** trong cơ sở, xấu chưa hoàn vốn trong 24 tháng.

Người kiểm tra tốn **250 đồng/hóa đơn**, thấp hơn tiền gọi AI **254,37 đồng**. Khách lớn trả **8,59 triệu/tháng**, bằng **107,38%** lương một nhân viên; giá vốn/doanh thu **32,80%** đáng lo, còn gói không giới hạn có biên **−41,58%**. Tôi giữ cảnh báo vì chưa biết 4.000 hóa đơn cần mấy nhân viên; biên bình quân sau chia đối tác 0% là **68,77%**.

## Slide 3 · Rủi ro

<!-- Biến nguy hiểm nhất (sheet 5, B66) và vì sao nó dễ thay đổi; luật xử lý NẾU – TRONG – THÌ – KHÔNG THÌ (sheet 7, câu 4); mức cảnh báo bạn sẽ theo dõi. -->


- **Doanh thu bình quân giảm** là biến nguy hiểm nhất: giảm 20% khiến NPV giảm **2.900,55 triệu**, còn **−1.965,09 triệu** (sheet 5, dòng 58). Nhóm khách lớn chiếm **64,91% doanh thu**; nếu thay toàn bộ bằng khách thường, NPV còn **−3.827,45 triệu**, hết tiền tháng **7** (dòng 68).
- **NẾU** doanh thu/khách dưới **3,714 triệu/tháng**, **TRONG** 2 tháng liên tiếp trên ít nhất **12 văn phòng**, **THÌ** tôi dừng mở rộng, phỏng vấn khách và thiết kế lại hạn mức; **KHÔNG THÌ** không giảm phí vượt dưới giá sàn để kéo khách.
- Tôi theo dõi hằng tuần: doanh thu ≥**3.713.926 đồng/khách/tháng**, biên ≥**62,32%**, CAC ≤**11.097.587 đồng**, khách mới tháng đầu ≥**11** (ngưỡng tính **10,12**), chi cố định ≤**245.357.465 đồng/tháng**, chia đối tác ≤**6,45%**. Mỗi ngưỡng thay riêng một biến; đạt riêng lẻ chưa bảo đảm an toàn khi nhiều biến xấu cùng lúc.
- Tôi cần đo churn theo cohort và hỏi khách lớn về năng suất nhập liệu trước khi tăng đầu tư.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
