# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Cao | Mỗi phiếu đặt qua trợ lý ghi nguồn trong database; eval P-023 chấm bằng trạng thái DB (EM-06), không cần hỏi ý kiến bệnh nhân |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Đặt thành công 79,6% trên bộ kịch bản chưa sửa (eval 14/12/2026); lễ tân vẫn xác nhận khoa mọi phiếu (FR-09); quy tắc cờ đỏ chưa có bác sĩ duyệt |

## Hai sản phẩm thật để so

Cả hai đều đã đọc trên trang chính thức. Thị trường Việt Nam gần như không công khai giá bán cho cơ sở y tế, nên ghi đúng những gì trang có.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| BookingCare (nền tảng đặt lịch khám, Việt Nam) | Bệnh nhân tìm bác sĩ, chọn khoa và đặt lịch khám tại bệnh viện, phòng khám | Bệnh nhân: miễn phí; cơ sở y tế trả phí dịch vụ (trang không nêu đơn vị) | Miễn phí cho bệnh nhân; mức phí cho cơ sở y tế không công khai | https://bookingcare.vn/page/cau-hoi-thuong-gap-p3 | 15/12/2026 |
| YouMed Doctor Workspace (Việt Nam) | Hệ thống đặt khám thông minh và quản lý phòng khám cho bác sĩ | Theo năm (trang không nói theo phòng khám hay theo bác sĩ) | Đặt khám miễn phí; công cụ quản lý phòng khám 3.000.000 VNĐ/năm | https://youmed.vn/tin-tuc/phan-mem-quan-ly-phong-kham/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage theo kết quả đếm được: một lịch khám đặt thành công qua trợ lý (định nghĩa ở Trạm 1), giá 4.500đ mỗi lịch.
2. Attribution và autonomy, bằng chứng: Attribution cao vì mỗi lịch có bản ghi trong DB do chính trợ lý tạo; autonomy trung bình vì chỉ 79,6% kịch bản đặt xong và lễ tân vẫn xác nhận khoa, nên không bán theo kết quả khám (khỏi bệnh, đúng khoa) mà chỉ theo lịch đã tạo.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Ma trận gợi ý outcome khi attribution cao, nhưng mình dừng ở "lịch đã tạo" thay vì "bệnh nhân đến khám" vì việc bệnh nhân có đến hay không không do AI quyết định; và ở Việt Nam phần mềm đặt lịch gần như miễn phí (BookingCare miễn phí cho bệnh nhân, YouMed tặng công cụ đặt khám, chỉ thu 3 triệu/năm cho quản lý phòng khám), nên không bán như phần mềm theo năm mà tính theo mỗi lịch, neo vào lương tổng đài viên.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid
