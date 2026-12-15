# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Người mua là giám đốc vận hành bệnh viện, nhưng cơn đau xuất hiện ở tổng đài và ở bệnh nhân.

| Phần | Của bạn |
|---|---|
| Mấy giờ | 7h–9h sáng thứ Hai, giờ cao điểm đặt khám; và 21h–23h khi tổng đài đã nghỉ |
| Khách đang làm gì | Tổng đài viên nghe máy liên tục, cuộc gọi nhỡ dồn lại; buổi tối bệnh nhân thấy đau nhưng không biết nên khám khoa nào |
| Đang nhìn vào app, kênh nào | Bệnh nhân đang mở Zalo OA hoặc app của bệnh viện để nhắn hỏi; trưởng phòng chăm sóc khách hàng đang xem báo cáo cuộc gọi nhỡ của tổng đài |

## Điểm nhúng

- Sản phẩm nằm ở: nút "Đặt khám với trợ lý" trong menu Zalo OA và trong app đặt lịch của bệnh viện, mở thẳng CareRoute (cài được lên màn hình điện thoại). Bệnh nhân đã đang nhắn Zalo OA đúng lúc cần đặt khám, nên không phải tìm đến một trang riêng. Lịch đặt xong hiện ngay trên màn hình tiếp đón ở quầy.

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 5.014.800 đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 192,9 | channel, B14 |
| Ngân sách CAC | 44.966.033 đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 15.000.000 đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 3,0 | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 74,7% | channel, B18 |

- Kết luận vùng chết: 192,9 USD/tháng một khách nằm trong vùng chết 50–1.000 USD, nghĩa là quá đắt để bệnh viện tự đăng ký kiểu PLG nhưng chỉ vừa đủ nuôi người đi bán; người bán chỉ sống được nếu chu kỳ bán ngắn, mỗi lần chốt bán được nhiều khoa của cùng một bệnh viện, và chi phí chốt không vượt 15 triệu.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Sales-led
- Lý do bằng số: Ngân sách CAC 44.966.033 đ gấp 3,0 lần chi phí thật 15 triệu để có một khách, nên trả được người đi bán; bệnh viện mua qua phòng mua hàng và cần demo, chạy thử trước khi ký, nên PLG không hợp; chưa có tên đối tác HIS cụ thể để làm partner-led.
- Tên công ty đối tác: Không áp dụng
- Đối tác được gì ngoài hoa hồng: Không áp dụng
- Nếu họ bỏ mình ngày mai, họ mất gì: Không áp dụng

## Kế hoạch 90 ngày

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | 1 bệnh viện tư, 1 khoa chạy thử miễn phí, ít nhất 1.000 lượt hỏi đặt lịch | Tâm (trưởng nhóm) đi gặp và ngồi cùng lễ tân | Đo tỷ lệ đặt thành công thật, tỷ lệ lễ tân phải đổi khoa, số cuộc gọi tổng đài giảm, thời gian đặt (mục tiêu trung vị ≤ 3 phút), báo nhầm cờ đỏ; bác sĩ duyệt quy tắc cờ đỏ trước khi mở cho bệnh nhân thật |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | Ký 3 khoa trả tiền (khoảng 15 triệu doanh thu/tháng), chu kỳ bán ≤ 6 tuần | Tâm bán hàng; thành viên kỹ thuật lo triển khai mỗi khoa trong ≤ 5 ngày | Dùng số tháng 1 làm tài liệu bán; đèn báo sớm: tỷ lệ đặt thành công < 60% trong 1 tuần thì dừng mở khoa mới; số ngày từ demo tới ký |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Chỉ mở bệnh viện thứ 2 khi 3 khoa đầu gia hạn và tỷ lệ đặt thành công ≥ 70% | Tâm | Điều kiện mở rộng: chi phí chốt mỗi khách thật ≤ 15 triệu, không khoa nào bỏ, chưa có sự cố sót ca cấp cứu |
