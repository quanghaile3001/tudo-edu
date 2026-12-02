# Ghi chú làm việc – Tudo edu

> File này tóm tắt các cuộc trò chuyện với Claude để máy khác (hoặc chat mới) nắm lại bối cảnh.
> **Không ghi mật khẩu, token hay API key vào đây.** Giờ ghi theo giờ Việt Nam.

## 02/12/2026 (làm trên MacBook)

### Quảng cáo Facebook (chat "Ads setup")
- Kết nối Meta qua token trong file `.env` (không cần dán token vào chat nữa). Tài khoản quảng cáo "Huyen Dang" (VND), Page **Ngoại ngữ TUDO EDU**.
- **Chiến dịch đang chạy:**
  - `TUDO | MSG | NewHSK 3.0 | HCM | 2026-11` (chiến dịch chính, chạy đến 31/12): nhóm "Bai-Ads 30D" / quảng cáo **"Tuong tac"** 250.000đ/ngày.
  - `… | 2911 18h-23h59` (đợt 2911, chỉ chạy 18h–23h59, **kết thúc 23:59 ngày 02/12**).
- **Thay đổi hôm nay:**
  - ~09:49: **tắt quảng cáo "Khach moi"** trong chiến dịch chính (CPM quá cao ~133–207k, 202k chỉ ra 1 hội thoại). Quảng cáo "Khach moi" trong đợt 2911 **giữ nguyên** cho chạy hết đợt.
  - ~10:24: **tăng ngân sách trọn đời đợt 2911** từ 569.230đ lên **619.230đ** (+50k).
- **Số liệu tham khảo:**
  - 01/12: chi 466.802đ, 10 mess, ~46,7k/mess (đợt 2911 rẻ nhất ~40k/mess).
  - 7 ngày 25/11–01/12: chi 3.484.332đ, 49 mess, ~71,1k/mess (chiến dịch chính 76,6k; đợt 2911 46,6k).
  - 02/12 tới 16:09: chi 255.870đ, 4 mess, ~64k/mess (chưa tính đợt 2911 tối).
- **Nhận xét:** khung tối (đợt 2911) ra mess rẻ hơn chạy cả ngày. Có thể cân nhắc chuyển ngân sách ban ngày sang khung tối, hoặc nhân bản đợt 2911 cho đợt mới (quảng cáo mới nên tạo ở trạng thái PAUSED để duyệt trước).

### ⚠️ Việc bảo mật nên làm
Token Meta đã từng được dán vào chat. Nếu muốn an toàn hơn, tạo token mới trong Meta Business rồi cập nhật vào `.env`.
