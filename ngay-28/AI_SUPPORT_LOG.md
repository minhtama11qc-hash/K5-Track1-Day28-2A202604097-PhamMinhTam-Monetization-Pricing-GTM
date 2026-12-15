# Nhật ký hỗ trợ AI

Ghi mỗi lần dùng AI: prompt nào, AI nói gì, bạn **Chấp nhận**, **Từ chối** hay **Một phần**, và vì sao. Xem [ví dụ](../docs/08-tram-6-one-pager-va-nop.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5), ngày 15/12/2026. AI đọc repo dự án P-023 và file Day 24 của mình để lấy số; mọi số đưa vào bài đã đối chiếu bằng công thức trong `3-cost-price.xlsx` và `scripts/tom_tat.py`.

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Giải thích bài lab Day 28 | Tóm tắt 6 trạm, cách dùng ô vàng/xanh dương/xanh lá, các lỗi bị trừ điểm (chia cho job thử, retry = 0, nhiều hơn 1 kênh) | Chấp nhận | Đối chiếu đúng với README, RUBRIC và docs của đề |
| Lấy số liệu từ repo P-023 để làm bài | Token mỗi lần gọi 14.230 vào / 214 ra, 2,18 lần gọi mỗi lần đặt lịch, giá Haiku 5.5 0,10 / 0,50 USD mỗi 1 triệu token | Chấp nhận | Tự mở `eval/results/g3_2026-12-14/toi_da/summary.json` kiểm: 710 lượt × 0,83 ÷ 270 = 2,18; giá khớp bảng giá Anthropic |
| Chọn tỷ lệ hoàn thành cho cost!B7 | Có thể dùng 98,5% (266/270, lượt đo cuối) | Từ chối | Báo cáo P-023 ghi số này bị thổi phồng vì đã sửa kịch bản theo lỗi của chính bộ chấm; dùng 79,6% của lượt chưa sửa kịch bản để thận trọng |
| Giả định số lượt mỗi khách và hạ tầng | 1.400 lượt/tháng (từ Day 24) và hạ tầng 1 triệu/tháng cho một VM | Một phần | Giữ cả hai nhưng ghi rõ là giả định ở cột D; hạ tầng chiếm khoảng 79% chi phí nên phải tra giá AWS thật trước khi trình |
| Tra giá 2 sản phẩm thật cho Trạm 2 | Zocdoc Zo khoảng 2 USD mỗi lịch, Doctolib khoảng 139–149 EUR/bác sĩ/tháng | Từ chối | Trang giá chính thức chặn truy cập tự động nên không xác minh được; sản phẩm nước ngoài cũng xa thị trường Việt Nam |
| Thay bằng sản phẩm Việt Nam | BookingCare: miễn phí cho bệnh nhân, cơ sở y tế trả phí (không nêu mức); YouMed: đặt khám miễn phí, quản lý phòng khám 3.000.000 VNĐ/năm | Chấp nhận | Đã đọc trên trang chính thức của hai bên ngày 15/12/2026; một số trang đánh giá bên ngoài ghi giá YouMed khác (1–1,5 triệu) nên chỉ dùng số trên trang của YouMed |
| Viết công thức các ô xanh dương | 35 công thức theo gợi ý cột E, ngưỡng sống còn = chi phí tháng ÷ ((1 − 60%) × giá × số job thử) | Chấp nhận | Mọi ô tự kiểm báo Đạt; tự tính tay chi phí mỗi job 1.267.631 ÷ 1.114 ≈ 1.138 đ, khớp file |
| Chọn kênh 90 ngày | Đưa hai hướng Sales-led và Partner-led qua nhà cung cấp HIS | Một phần | Chọn Sales-led vì ngân sách CAC gấp 3,0 lần chi phí thật và chưa có tên đối tác HIS cụ thể; bỏ hướng partner-led |
| Viết nháp Trạm 1–6 | Nháp đủ các file `.md` dựa trên số trong file Excel và tài liệu P-023 | Một phần | Đã đọc lại và sửa; bỏ một con số "30% lịch ngoài giờ" AI đưa vào mà không có nguồn |
