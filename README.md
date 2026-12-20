# Sora — Cài đặt nhanh 1-Click (v1.11.3)

Trình phát nhạc YouTube Music desktop siêu nhẹ, lời bài hát đồng bộ đa nguồn (LRCLib / Musixmatch / NetEase), Audio Pro DSP, phát nối tiếp không khựng và **Multi-Theme Studio (22 chủ đề + 805+ giao diện Anime/Japanese tự phối màu theo ảnh nền)**.

## Cách cài đặt
1. Tải về duy nhất tệp **[`Sora_Setup.exe`](./Sora_Setup.exe?raw=true)** (~25 MB).
2. Mở tệp vừa tải và bấm **Cài đặt Sora** (mặc định cài vào `%LocalAppData%\Sora`, **không cần quyền Administrator**).
3. Mở **Sora** từ màn hình Desktop hoặc Start Menu — có sẵn nút tự cập nhật trong app cho các phiên bản mới!

## Cập nhật mới nhất (`v1.11.3`)
- Sửa triệt để lỗi PC không phát được bài rồi tự skip: tự mở kết nối TCP mới (Connection: close) khi dính 403/10054 từ googlevideo.com (10/10 bài phát/tải mượt thay vì 5/10 got=0), chặn ghép lệch format/độ dài khi resume giữa chừng, cô lập HTTP session đa thread, thăm dò song song format nhanh hơn, nới timeout nạp lạnh ban đầu lên 25s (stall giữa bài 10s), và bổ sung toàn bộ bản vá audit P0/P1/P2 (Voice Auto-Duck, WebRTC race, XSS, CORS/SSRF, Sora Jam & Cloud).
