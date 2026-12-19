# Sora — Cài đặt nhanh 1-Click (v1.11.1)

Trình phát nhạc YouTube Music desktop siêu nhẹ, lời bài hát đồng bộ đa nguồn (LRCLib / Musixmatch / NetEase), Audio Pro DSP, phát nối tiếp không khựng và **Multi-Theme Studio (22 chủ đề + 805+ giao diện Anime/Japanese tự phối màu theo ảnh nền)**.

## Cách cài đặt
1. Tải về duy nhất tệp **[`Sora_Setup.exe`](./Sora_Setup.exe?raw=true)** (~25 MB).
2. Mở tệp vừa tải và bấm **Cài đặt Sora** (mặc định cài vào `%LocalAppData%\Sora`, **không cần quyền Administrator**).
3. Mở **Sora** từ màn hình Desktop hoặc Start Menu — có sẵn nút tự cập nhật trong app cho các phiên bản mới!

## Cập nhật mới nhất (`v1.11.1`)
- Đồng bộ Sora Jam Ready-Barrier hai pha (chờ sẵn sàng theo auto/strict/quorum/live, tránh chủ phòng phát trước còn thành viên bị tua đuổi, pre-warm Top-3 hàng đợi, ClockSync min-RTT 5 mẫu, chip trạng thái Sẵn sàng/Đang tải/Lỗi tải & nút Thử lại không làm treo phòng) và sửa triệt để lỗi bật cửa sổ Terminal đen khi fallback HLS/AAC (CREATE_NO_WINDOW + tải segment qua TLS chuẩn + -bsf:a aac_adtstoasc + fallback bản audio tương đương).
