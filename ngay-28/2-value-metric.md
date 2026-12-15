# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Cao | Mỗi phiếu đặt qua trợ lý ghi nguồn trong database; eval P-023 chấm bằng trạng thái DB (EM-06), không cần hỏi ý kiến bệnh nhân |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Đặt thành công 79,6% trên bộ kịch bản chưa sửa (eval 14/12/2026); lễ tân vẫn xác nhận khoa mọi phiếu (FR-09); quy tắc cờ đỏ chưa có bác sĩ duyệt |

## Hai sản phẩm thật để so

Giá dưới đây lấy từ nguồn thứ ba. Trang giá chính thức chặn truy cập tự động: **phải tự mở link kiểm lại trước khi nộp**.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Zocdoc Zo (trợ lý AI nghe điện thoại đặt lịch, Mỹ) | AI nhận yêu cầu và đặt lịch khám cho phòng khám | Mỗi cuộc gọi đặt lịch thành công | Khoảng 2 USD mỗi lịch (chưa xác minh trên trang chính thức) | https://www.zocdoc.com/about/zo/ | 15/12/2026 |
| Doctolib (agenda và đặt lịch trực tuyến, Pháp) | Bệnh nhân tự đặt lịch, phòng khám quản lý lịch | Mỗi bác sĩ mỗi tháng (ghế) | Khoảng 139–149 EUR/bác sĩ/tháng (chưa xác minh trên trang chính thức) | https://info.doctolib.fr/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage theo kết quả đếm được: một lịch khám đặt thành công qua trợ lý (định nghĩa ở Trạm 1), giá 4.500đ mỗi lịch.
2. Attribution và autonomy, bằng chứng: Attribution cao vì mỗi lịch có bản ghi trong DB do chính trợ lý tạo; autonomy trung bình vì chỉ 79,6% kịch bản đặt xong và lễ tân vẫn xác nhận khoa, nên không bán theo kết quả khám (khỏi bệnh, đúng khoa) mà chỉ theo lịch đã tạo.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Ma trận gợi ý outcome khi attribution cao, nhưng mình dừng ở "lịch đã tạo" thay vì "bệnh nhân đến khám" vì việc bệnh nhân có đến hay không không do AI quyết định; cách đếm theo mỗi lịch cũng giống Zocdoc, và giá mỗi lịch đi theo chi phí, vì bệnh viện đông bệnh nhân thì trả nhiều hơn.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid
