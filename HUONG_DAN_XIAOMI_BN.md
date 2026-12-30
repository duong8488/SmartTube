# Xiaomi Bắc Ninh TV - Hướng dẫn vận hành

Ứng dụng dựa trên SmartTube (GPL-3.0). Giữ nguyên giấy phép và ghi nguồn trong màn hình "Giới thiệu".

## 1. Bản đã chỉnh sửa
- Tên: Xiaomi Bắc Ninh TV; logo và banner của cửa hàng.
- Mục "Hỗ trợ khách hàng" (hotline/Zalo 0328.035.668 và 3 cơ sở) ở đầu màn hình Giới thiệu.
- Mặc định ẩn YouTube Shorts ở lần chạy đầu tiên (khách vẫn bật lại được trong Cài đặt).
- Tự kiểm tra cập nhật từ chính kho này.
- Quảng cáo: SmartTube không hiện quảng cáo theo cơ chế sẵn có; nếu YouTube đổi cách phát, cần chờ tác giả gốc sửa.

## 2. Đóng gói APK (làm 1 lần, về sau tự động)
1. Vào kho `duong8488/smarttube` > **Settings > Secrets and variables > Actions** và tạo 4 secret theo file `KHOA_KY_APP_BI_MAT.txt` (ALIAS, KEY_STORE_PASSWORD, KEY_PASSWORD, SIGNING_KEY).
2. Vào tab **Actions > Xiaomi Bac Ninh TV - Build & Release > Run workflow**.
3. Sau khoảng 15-25 phút, vào mục **Releases** sẽ có bản `latest` gồm file `XiaomiBacNinhTV.apk`.

Link tải cố định (không đổi qua các bản):
`https://github.com/duong8488/smarttube/releases/download/latest/XiaomiBacNinhTV.apk`

## 3. Mã Downloader
1. Vào https://aftv.news , dán link tải cố định ở trên, bấm tạo.
2. Ghi lại mã số 5-7 chữ số. Khách mở Downloader trên tivi, nhập mã, bấm cài đặt.

## 4. Cập nhật khi SmartTube gốc có bản mới
- Workflow **Đồng bộ SmartTube gốc** chạy mỗi ngày lúc 03:17, tự gộp và tự build. Bạn không phải làm gì.
- Nếu bị xung đột mã, GitHub gửi email báo lỗi: nhờ Claude xử lý.
- Khách mở app là thấy thông báo cập nhật (Giới thiệu > Kiểm tra cập nhật).

## 5. Lưu ý quan trọng
- Chìa khóa ký app phải giữ cố định. Mất chìa khóa thì khách phải gỡ app cũ để cài bản mới.
- Khách đang cài SmartTube gốc (cùng mã gói `org.smarttube.beta`) cần gỡ bản đó trước khi cài bản này.
