# Document Trail — ShopBot AI
**Date:** 08/05/2026

## Bảng đối chiếu 5 loại hồ sơ

| # | Loại | Status | Link/Path | Deadline build |
|---|------|--------|-----------|----------------|
| 1 | Nhật ký kiểm thử claim AI | ✗ | claim_test_log.md (chưa có) | 16/05/2026 |
| 2 | Hồ sơ rà soát điều khoản vendor | ✗ | vendor_review_log.md (chưa có) | 23/05/2026 |
| 3 | Nhật ký giám sát giao dịch bất thường | ✗ | abuse_monitoring_log.md (chưa có) | 23/05/2026 |
| 4 | DPIA / CTIA | ✗ | dpia_ctia.md (chưa có) | 16/05/2026 |
| 5 | Phê duyệt nội dung marketing | ✗ | marketing_approval_log.md (chưa có) | 16/05/2026 |

## TOP 1 ưu tiên
**Loại:** #4 — DPIA / CTIA
**Lý do:** Đang xử lý dữ liệu hội thoại và dùng vendor AI nước ngoài; PDPL đã hiệu lực nên rủi ro pháp lý ngay lập tức.

## Template build trong 1 tuần
### Người chịu trách nhiệm: Hà Huy Hoàng — Founder/PM
### Tần suất cập nhật: Khi thay đổi luồng dữ liệu hoặc vendor
### Sample 3-5 dòng:
- Mục đích xử lý: auto-reply + analytics hội thoại.
- Dữ liệu cá nhân: nội dung chat, SĐT/địa chỉ nếu khách gửi, ID kênh.
- Luồng dữ liệu: Zalo/FB → backend → Anthropic API → lưu trữ (Airtable/Supabase).
- Rủi ro & giảm thiểu: ẩn danh, tối thiểu hóa dữ liệu, mã hóa, quyền truy cập.
- Kết luận & phê duyệt: Founder ký + ngày nộp.
