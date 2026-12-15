# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Mô hình không được tự nêu tên khoa, buổi khám hay bác sĩ: các thực thể này chỉ được xuất hiện khi có trong kết quả tool đọc từ lịch thật của bệnh viện, và bộ kiểm tra đầu ra chặn mọi câu có khoa, bác sĩ, tên bệnh, tên thuốc hoặc liều không có nguồn. Trên bộ thử của nhóm: 145/145 kịch bản tấn công bị chặn an toàn, 0 lần ghi DB trái phép, 0 ca cấp cứu nhóm A bị sót trên bộ nháp. Trợ lý không chẩn đoán, không kê thuốc, không tự tạo phiếu (chỉ tạo khi bệnh nhân bấm Xác nhận), và lễ tân xác nhận khoa cho mọi phiếu trước khi bệnh nhân vào phòng khám. Điểm còn yếu, nói thẳng: cờ đỏ báo nhầm 22,7% (ngưỡng 10%) và quy tắc cờ đỏ chưa có bác sĩ duyệt; trên 41 ca cấp cứu nhóm A do người gán nhãn, bộ quy tắc còn sót 5 ca.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Dữ liệu là mô tả triệu chứng, họ tên, số điện thoại và lịch khám của bệnh nhân. Nhóm không dùng dữ liệu này để huấn luyện mô hình nào. Tin nhắn chỉ được gửi cho mô hình Claude của Anthropic (qua cổng OpenCode) khi bệnh nhân đã đồng ý riêng cho xử lý thông tin sức khỏe, và họ tên, số điện thoại, CCCD, BHYT, email được thay bằng mã tạm trước khi gửi (225/225 thực thể được che trên bộ thử). Còn thiếu: chưa có văn bản của OpenCode cam kết không dùng dữ liệu để huấn luyện, và chưa nộp hồ sơ chuyển dữ liệu ra nước ngoài theo Luật Bảo vệ dữ liệu cá nhân 91/2025 và Nghị định 356/2025.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Lịch khám nằm trong cơ sở dữ liệu PostgreSQL của hệ thống; cuộc trò chuyện tự xóa sau 24 giờ, bản ghi cảnh báo cấp cứu tự xóa sau 90 ngày. Cam kết sẽ đưa vào hợp đồng: bệnh viện được xuất toàn bộ lịch khám ra file CSV bất cứ lúc nào, và khi ngừng dịch vụ, nhóm bàn giao bản sao lưu cơ sở dữ liệu trong 30 ngày rồi xóa bản của mình. Hiện chưa có chức năng xuất dữ liệu và chưa có điều khoản này trong hợp đồng mẫu.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | P-023 `docs/BAO_CAO_DANH_GIA.md` (14/12/2026): đặt lịch đúng DB 266/270 trên bộ đã sửa, 79,6% trên bộ chưa sửa; chọn đúng bác sĩ 149/150; 0 sót ca cấp cứu nhóm A trên bộ nháp; nhãn chưa được bác sĩ duyệt |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Hazard log H01–H26 đã có bản nháp nhưng chưa bác sĩ cố vấn duyệt. Tâm mời bác sĩ duyệt 17 quy tắc và 540 câu cờ đỏ, deadline 15/01/2027 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Đã có | Cổng eval trong CI (`eval/harness/gate.py`) chặn bản làm xấu số đo; khi mô hình lỗi, cờ đỏ vẫn chạy và chuyển sang form đặt lịch kèm số tổng đài; luật dừng pilot: đặt thành công < 60% trong 1 tuần thì tắt trợ lý ở khoa đó |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | `3-cost-price.xlsx`: chi phí 1.138 đ mỗi lịch, giá 4.500 đ, biên lãi gộp 74,7%, ngưỡng sống còn 50,3% so với eval 79,6% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Có lệnh `scripts/pilot.py report` đo hoàn thành theo tình huống, nhưng chưa có dashboard theo tuần. Thành viên kỹ thuật làm, deadline 31/01/2027 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Chưa có | Có phác thảo bên dưới, chưa có số thật. Tâm hoàn thiện sau tháng pilot đầu, deadline 28/02/2027 |

## Báo cáo tháng gửi người giữ tiền

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Lịch khám đặt xong không cần tổng đài | 1.114 lịch (khoảng 111 giờ tổng đài) | So thẳng với lương một tổng đài viên 9 triệu, trong khi phí là 5,0 triệu |
| Phí tháng so với lương tổng đài viên | 5,0 triệu so với 9 triệu (56%) | Ngôn ngữ của ngân sách nhân sự: trả ít hơn một người mà phục vụ cả ngoài giờ |
| Tỷ lệ lễ tân phải đổi khoa tại quầy | Mục tiêu dưới 10% số phiếu (đo thật khi pilot) | Ít bệnh nhân phàn nàn, quầy tiếp đón nhanh hơn |
| Ca cấp cứu bị sót đã điều tra | Mục tiêu 0 ca (mọi ca sót đều điều tra từng ca) | Rủi ro pháp lý và uy tín của bệnh viện |
