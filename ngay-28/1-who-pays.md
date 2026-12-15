# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được.

Sản phẩm: CareRoute, trợ lý AI điều hướng chuyên khoa và đặt lịch khám (dự án P-023). Khách hàng: một bệnh viện tư hoặc phòng khám đa khoa cỡ vừa, tính theo một khoa khám (khoảng 1.400 lượt hỏi đặt lịch mỗi tháng).

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI đặt lịch khám và gợi ý chuyên khoa cho bệnh viện | Phần mềm | Trưởng phòng Công nghệ thông tin | Phần mềm đặt lịch có sẵn trong HIS, app bệnh viện, các nền tảng đặt lịch như BookingCare, YouMed (thường rẻ hoặc đi kèm) |
| Câu B · nhận một phần việc đang có người làm | Nhân viên tổng đài trực đặt lịch 24/7: hỏi triệu chứng, chọn đúng khoa, chọn buổi và bác sĩ, nhắc 115 khi có dấu hiệu cấp cứu | Nhân sự | Giám đốc vận hành (hoặc Trưởng phòng Kế hoạch tổng hợp) | Lương một lễ tân/tổng đài viên khoảng 9 triệu/tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Bán vào túi nhân sự thì bị so với lương một tổng đài viên 9 triệu/tháng, nên giá 4,5–5 triệu/tháng trông như tiết kiệm một nửa; bán vào túi phần mềm thì bị so với tính năng đặt lịch đã đi kèm HIS hoặc app (gần như miễn phí) và phải qua phòng CNTT vốn ưu tiên tích hợp hơn hiệu quả. Giám đốc vận hành là người đang chịu cuộc gọi nhỡ và lễ tân quá tải, nên gật đầu nhanh hơn.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Nhận yêu cầu đặt khám, hỏi triệu chứng để chọn đúng khoa, chọn buổi và bác sĩ còn lịch, gọi xác nhận và xử lý lịch đặt lỗi |
| 2. Hôm nay ai làm | Lễ tân và tổng đài viên; ngoài giờ hành chính thì không ai làm, bệnh nhân tự chọn khoa trên app (3/4 app bệnh viện khảo sát không gợi ý khoa, theo P-023) |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Khoảng 9 triệu/tháng cho một tổng đài viên; mỗi lịch tốn khoảng 6 phút gọi và xác nhận (khoảng 111 giờ công/tháng cho 1.114 lịch); app hiện có mất 2–7 phút và 3–4 bước mỗi lần đặt; bệnh nhân đặt sai khoa phải đổi khoa tại quầy |
| 4. Ai duyệt khoản đó | Giám đốc vận hành bệnh viện, theo đề xuất của Trưởng phòng Chăm sóc khách hàng |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Hỏi triệu chứng, gợi ý khoa nên khám | Sản phẩm nhận | Chỉ gợi ý khoa từ bảng ánh xạ, không chẩn đoán, không kê thuốc |
| Chọn ngày, buổi, bác sĩ còn lịch và tạo phiếu | Sản phẩm nhận | Phiếu chỉ tạo khi bệnh nhân bấm Xác nhận |
| Đổi và hủy lịch theo yêu cầu bệnh nhân | Sản phẩm nhận | |
| Nhận ra dấu hiệu cấp cứu và nhắc gọi 115 | Sản phẩm nhận | Bộ quy tắc chạy trước LLM; quy tắc chưa được bác sĩ duyệt |
| Xác nhận khoa khi bệnh nhân đến quầy, đổi khoa nếu sai | Vẫn để người | Lễ tân xác nhận mọi phiếu (FR-09) |
| Ca mơ hồ, bệnh nhân lớn tuổi muốn nói chuyện với người | Vẫn để người | Khoảng 20% ca không đặt xong, chuyển tổng đài |
| Mọi quyết định chuyên môn khám chữa | Vẫn để người | Bác sĩ và điều dưỡng |

## Định nghĩa một job

- Một job là: một lịch khám được tạo thành công trong hệ thống sau khi bệnh nhân bấm "Xác nhận đặt" trong cuộc trò chuyện với trợ lý, không bị hủy trong 15 phút sau đó.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có: mỗi lịch là một cuộc gọi tổng đài bệnh viện không phải nhận, và là một lượt khám có doanh thu |
| Đếm tự động được không? Đếm bằng gì? | Có: đếm số phiếu trong bảng đặt lịch có nguồn là trợ lý (cùng cách chấm EM-06 trong eval P-023) |
| Viết thành câu chặt được không? | Có: "phiếu có trạng thái đã xác nhận, tạo qua trợ lý, không bị hủy trong 15 phút" |
