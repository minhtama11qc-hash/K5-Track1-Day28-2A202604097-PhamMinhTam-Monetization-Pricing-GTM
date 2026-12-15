# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.138 đ | cost, B40 |
| Giá sàn (3 ×) | 3.413 đ | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 5.653 đ | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 4.500 đ | price, B6 |
| Biên lãi gộp | 74,7% | price, B21 |
| Ngưỡng sống còn | 50,3% | price, B34 |
| Eval hiện tại | 79,6% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0033 | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0033 | cost, B20 |
| Cache tiết kiệm | 0% | cost, B21 |
| Tổng chi phí một tháng | 1.267.631 đ | cost, B38 |
| Chi phí mỗi job thử | 905 đ | cost, B39 |

Cache bằng 0% vì sản phẩm chưa bật prompt cache (P-023 không có `cache_control`). Đây là việc tối ưu sau, không phải khoản tiết kiệm có sẵn.

Phần lớn chi phí không nằm ở mô hình: tiền gọi Claude Haiku 5.5 chỉ khoảng 121.553 đ/tháng (khoảng 10%), còn hạ tầng 1.000.000 đ/tháng chiếm khoảng 79%. Ô hạ tầng là giả định, cần tra giá máy chủ thật.

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Lễ tân và điều dưỡng của bệnh viện vốn đã xác nhận khoa cho mọi phiếu (FR-09) và xử lý khoảng 286 lượt không đặt xong mỗi tháng, vì quyết định chuyên môn y khoa không thuê ngoài cho startup được; nếu nhận về (biến thể B) mình sẽ tốn thêm khoảng 762.000 đ/tháng (cost, B36).

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công trần là 4,5–6,3 triệu/tháng (50–70% lương một tổng đài viên 9 triệu), theo giá trị chỉ 0,6–1,5 triệu/tháng vì mình mới tính 6 phút tổng đài tiết kiệm cho mỗi lịch; chọn theo nhân công vì giám đốc vận hành tự kiểm được ngay bằng bảng lương, còn giá trị thời gian tiết kiệm thì khó đo trước khi pilot.

## Ngưỡng sống còn

- Một câu: Tỷ lệ đặt lịch thành công phải ≥ 50,3% để biên lãi gộp còn 60% ở giá 4.500 đ; eval hiện tại 79,6% (bộ kịch bản chưa sửa, dữ liệu mô phỏng) nên đang dư 29,3 điểm, nhưng phải đo lại trên người dùng thật khi pilot vì số eval chưa phải đo mù.
