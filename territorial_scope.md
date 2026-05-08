# Territorial Scope — ShopBot AI
**Date:** 08/05/2026

## Câu hỏi 1: User EU?
- Có user EU hiện tại: 0 (target VN SME theo Day16/Day17)
- Kế hoạch mở rộng EU 12 tháng: NO
- **Kết luận:** EU AI Act áp dụng = NO (hiện tại). Nếu có EU user => rà soát lại.

## Câu hỏi 2: Dữ liệu Việt Nam?
### Loại dữ liệu cá nhân đang xử lý:
1. Tên, SĐT, địa chỉ do khách gửi trong hội thoại.
2. Nội dung tin nhắn hội thoại (conversation history).
3. Thông tin đơn hàng/nhu cầu mua (size, màu, tỉnh giao).
4. Metadata liên quan đến người dùng (ID kênh Zalo/FB, thời gian, tần suất chat).
5. Dữ liệu catalog gắn với shop (tên sản phẩm, giá, tồn kho, ảnh) có thể chứa tên shop/brand.

### Có chuyển ra nước ngoài: YES
- Dùng Anthropic Claude Haiku 4.5 (API ngoài VN).
- Hạ tầng lưu trữ có khả năng ở ngoài VN (Airtable/Supabase theo PRD).

### Kết luận: PDPL áp dụng = YES + CTIA = YES

## Câu hỏi 3: Tầng rủi ro Luật AI VN?
- Phân loại: **Trung bình** (chatbot/gen AI tạo nội dung trả lời khách).
- Lập luận: sản phẩm tương tác trực tiếp người dùng, có thể gây nhầm lẫn nếu không dán nhãn.
- Nghĩa vụ tương ứng: dán nhãn "đây là AI", thông báo Bộ KH&CN qua cổng AI quốc gia, lưu log và human oversight.

## 4 deadlines đã note vào Notion
- [ ] 1/1/2026 — PDPL hiệu lực (đã qua)
- [ ] 1/3/2026 — Luật AI VN hiệu lực (đã qua)
- [ ] 2/8/2026 — EU AI Act high-risk (3 tháng nữa)
- [ ] 1/3/2027 — Hết ân hạn (10 tháng nữa)
