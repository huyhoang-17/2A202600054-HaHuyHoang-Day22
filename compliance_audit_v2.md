# Compliance Audit v2 — ShopBot AI
**Date:** 08/05/2026
**Scope:** Day16 verB, Day17 submission-verB (PRD), Day19 pitch memo + twitter pitch

VI PHẠM 1: Claim "không bao giờ bỏ lỡ đơn"
- Luật áp dụng: BLHS
- Điều: Điều 198 (Khoản 1/2)
- Bằng chứng trong sản phẩm: "...giúp chủ shop không bao giờ bỏ lỡ đơn vì chậm trả lời" (Strategy Statement Day16)
- Pattern khớp với: Kera
- Hành động sửa: Thay bằng claim định lượng (ví dụ "giảm tỷ lệ mất đơn trong giờ cao điểm") và gắn điều kiện đo lường.
- Deadline: Ngay, trước mọi nội dung marketing công khai

VI PHẠM 2: Claim "tự động hóa 70–80% hội thoại"
- Luật áp dụng: BLHS
- Điều: Điều 198 (Khoản 1/2)
- Bằng chứng trong sản phẩm: "...tự động hóa 70–80% hội thoại mua hàng..." (Strategy Statement Day16)
- Pattern khớp với: Kera
- Hành động sửa: Chuyển thành mục tiêu MVP (auto-resolution ≥60%) và ghi rõ chưa có cohort thực.
- Deadline: Ngay, trước mọi nội dung marketing công khai

VI PHẠM 3: Claim "setup 15 phút, không config, không code"
- Luật áp dụng: BLHS
- Điều: Điều 198 (Khoản 1/2)
- Bằng chứng trong sản phẩm: "...setup 15 phút, tự cập nhật khi catalog thay đổi, không config, không code..." (Pitch memo Day19)
- Pattern khớp với: Kera
- Hành động sửa: Thêm caveat "MVP goal" + đo onboarding time với ≥10 shop trước khi dùng làm claim.
- Deadline: Ngay, trước mọi nội dung marketing công khai

VI PHẠM 4: Sử dụng số liệu concierge MVP như hiệu năng AI production
- Luật áp dụng: BLHS
- Điều: Điều 198 (Khoản 1/2)
- Bằng chứng trong sản phẩm: "Concierge MVP 5 shop, 3 ngày: 1.463 tin nhắn xử lý, auto-resolution 64% (coverage 89%, precision 91%)... 0 shop tắt AI" (Pitch memo Day19)
- Pattern khớp với: Kera
- Hành động sửa: Ghi rõ "concierge MVP (human-in-the-loop), sample size 5, 3 ngày" khi public.
- Deadline: Ngay, trước mọi nội dung marketing công khai

VI PHẠM 5: Chuyển dữ liệu ra nước ngoài chưa có CTIA/DPIA đầy đủ
- Luật áp dụng: PDPL
- Điều: Điều 30 (AI/dữ liệu lớn), nghĩa vụ CTIA khi chuyển dữ liệu ra nước ngoài
- Bằng chứng trong sản phẩm: "Model: Claude Haiku 4.5" + "Conversation history: ẩn danh, opt-in consent..." (PRD Day17)
- Pattern khớp với: CIC
- Hành động sửa: Thực hiện CTIA + DPIA, cập nhật consent, ký DPA với vendor AI.
- Deadline: Ngay (PDPL đã hiệu lực 1/1/2026)

VI PHẠM 6: Security by design/auditability chưa thể hiện trong kiến trúc lưu trữ
- Luật áp dụng: PDPL
- Điều: Điều 30 (security by design, auditable)
- Bằng chứng trong sản phẩm: "Product catalog storage — Airtable free tier... nâng lên Supabase khi >50 shops" (PRD Day17)
- Pattern khớp với: CIC
- Hành động sửa: Thiết kế log truy cập, mã hóa dữ liệu, phân quyền chi tiết, retention policy.
- Deadline: 30 ngày

VI PHẠM 7: Chưa tự phân loại tầng rủi ro + chưa thông báo Bộ KH&CN
- Luật áp dụng: Luật AI VN 134/2025/QH15
- Điều: Điều 9 (phân loại rủi ro) + nghĩa vụ thông báo với tầng Trung bình
- Bằng chứng trong sản phẩm: "Auto-reply cho 3 loại câu hỏi lặp lại nhất... trên Zalo và Facebook" (PRD Day17)
- Pattern khớp với: CIC
- Hành động sửa: Tự phân loại "Trung bình", thông báo cổng AI quốc gia, chuẩn hóa nhãn "đây là AI" ở mọi auto-reply.
- Deadline: 30 ngày (muộn nhất 1/3/2027)

VI PHẠM 8: Thiếu quy trình giám sát lạm dụng khi cung cấp hạ tầng auto-reply
- Luật áp dụng: BLHS
- Điều: Điều 324 (rửa tiền) — nguy cơ khi tiếp tục phục vụ bên có dấu hiệu lừa đảo
- Bằng chứng trong sản phẩm: "Auto-reply cho 3 loại câu hỏi lặp lại nhất... trên Zalo và Facebook" (PRD Day17) + không có mục nào về abuse monitoring/KYC trong tài liệu
- Pattern khớp với: Pips
- Hành động sửa: Thiết lập abuse monitoring, quy trình cảnh báo/suspend, log dấu hiệu bất thường.
- Deadline: 30 ngày

## TOP 5 nghiêm trọng nhất + 3 hành động sửa

1) VI PHẠM 5 — CTIA/DPIA
- Hoàn thành CTIA + DPIA theo mẫu nội bộ trong 14 ngày.
- Ký DPA với Anthropic và cập nhật Privacy Policy/Consent.
- Rà soát luồng dữ liệu, tối thiểu hóa trường dữ liệu gửi ra ngoài.

2) VI PHẠM 1 — Claim "không bao giờ bỏ lỡ đơn"
- Thay bằng claim có điều kiện + số liệu baseline.
- Thêm disclaimer "kết quả phụ thuộc ngành/giờ cao điểm".
- Review tất cả nội dung public trước khi xuất bản.

3) VI PHẠM 2 — Claim "tự động hóa 70–80% hội thoại"
- Chuyển thành target KPI nội bộ, không dùng làm marketing.
- Chạy cohort 30 shop để đo auto-resolution thật.
- Cập nhật claim theo kết quả đo lường thực tế.

4) VI PHẠM 7 — Phân loại rủi ro/Thông báo Bộ KH&CN
- Lập hồ sơ tự phân loại "Trung bình".
- Gửi thông báo qua cổng AI quốc gia khi cổng mở.
- Chuẩn hóa nhãn AI trong mọi kênh (Zalo/FB).

5) VI PHẠM 8 — Abuse monitoring
- Thiết kế rule phát hiện spam/lừa đảo (tần suất bất thường, report rate).
- Quy trình escalate: cảnh báo → tạm khóa → báo cơ quan nếu nghiêm trọng.
- Lưu log điều tra để chứng minh "đã biết dấu hiệu và xử lý".
