<p align="center">
  <img src="icon.png" width="128" height="128" alt="QDown Logo" style="border-radius: 28px;">
</p>

<h1 align="center">QDown</h1>

<p align="center">
  Ứng dụng native tải video và âm thanh đa nền tảng (YouTube, TikTok, Facebook, Instagram…) hàng loạt cho macOS &amp; Windows.<br>
  Tự động vượt cơ chế chặn bot, giao diện đơn giản, tốc độ tối đa.
</p>

<p align="center">
  <a href="https://github.com/beolamtat/qtube/releases/download/v2.0.1/QDown-2.0.1-AppleSilicon.dmg">
    <img src="https://img.shields.io/badge/macOS-Apple%20Silicon%20(.dmg)-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Download macOS Apple Silicon">
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/beolamtat/qtube/releases/download/v2.0.1/QDown-2.0.1-Intel.dmg">
    <img src="https://img.shields.io/badge/macOS-Intel%20Chip%20(.dmg)-555555?style=for-the-badge&logo=apple&logoColor=white" alt="Download macOS Intel">
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/beolamtat/qtube/releases/download/v2.0.1/QDown-2.0.1-Windows-x64-Setup.exe">
    <img src="https://img.shields.io/badge/Windows-10%2F11%20x64%20(.exe)-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download Windows Setup">
  </a>
</p>

---

## 📥 Tải về

Chọn phiên bản phù hợp với thiết bị của bạn:

| Hệ điều hành | Dòng máy / Cấu hình | Định dạng | Link tải trực tiếp |
| :--- | :--- | :---: | :--- |
|  **macOS** | **Mac Apple Silicon** | `.dmg` | [Tải về QDown-2.0.1-AppleSilicon.dmg](https://github.com/beolamtat/qtube/releases/download/v2.0.1/QDown-2.0.1-AppleSilicon.dmg) |
|  **macOS** | **Mac chip Intel** | `.dmg` | [Tải về QDown-2.0.1-Intel.dmg](https://github.com/beolamtat/qtube/releases/download/v2.0.1/QDown-2.0.1-Intel.dmg) |
| 🪟 **Windows** | **Windows 10 / 11 (64-bit)** | `.exe` | [Tải về QDown-2.0.1-Windows-x64-Setup.exe](https://github.com/beolamtat/qtube/releases/download/v2.0.1/QDown-2.0.1-Windows-x64-Setup.exe) |

**Mới ở v2.0.1:**
- **Mở link từ trang web thẳng vào QDown:** trên [qdown.vercel.app](https://qdown.vercel.app), dán link video rồi bấm **Mở trong QDown**, app tự hiện lên với link có sẵn để tải.

**Mới ở v2.0.0 — viết lại hoàn toàn, Mac và Windows cùng tính năng:**
- **Chọn chất lượng riêng cho từng link**, kèm dung lượng ước tính (4K / 2K / 1080p / 720p / 480p / MP3 / M4A). Không cần chờ đọc xong: bấm Tải là app lấy bản tốt nhất.
- **File mở được ngay**: ưu tiên H.264 + AAC; trên Windows chưa có bộ giải mã HEVC, app tự chọn H.264. Video dọc (Shorts/TikTok/Reels) báo đúng độ phân giải.
- **Tạm dừng / Tiếp tục** từng video, **hẹn giờ tải** (ví dụ 23:00–06:00), **kéo-thả sắp xếp hàng đợi**, **mẫu tên file**, giới hạn tốc độ, proxy, **lịch sử tải**.
- **Sửa gốc lỗi tải YouTube**: yt-dlp 2026.12.06, kèm sẵn ffprobe để SponsorBlock cắt được đoạn tài trợ.
- Đã thử tải thật: YouTube (video, Shorts, Music, playlist, Mix), TikTok, Facebook, Instagram, X, SoundCloud, Dailymotion, Twitch. Lỗi được báo bằng tiếng Việt, kèm cách khắc phục.
- **Đang dùng 1.0.8 hoặc 2.0.0?** App sẽ tự mời cập nhật; hàng đợi và cài đặt cũ được giữ nguyên.

Xem đầy đủ tại [ghi chú phát hành v2.0.0](https://github.com/beolamtat/qtube/releases/tag/v2.0.0).

---

## ✨ Tính năng nổi bật

- **Tự động 100%**: Chỉ cần dán link là tải, tự động vượt cơ chế chặn bot mà không cần thao tác thủ công.
- **Đóng gói trọn gói (All-in-One Standalone)**:
  -  **macOS (Apple Silicon)**: ~66 MB (`.dmg`).
  -  **macOS (Intel Chip)**: ~68 MB (`.dmg`).
  - 🪟 **Windows 10 / 11 (64-bit)**: ~86 MB (`Setup.exe` đã gồm bộ tải và bộ giải mã, không cần .NET).
  - Đóng gói độc lập trọn gói, mở app là dùng ngay mà không cần cài thêm bất kỳ runtime hay phần mềm phụ trợ nào.
- **Giao diện Native hiện đại**:
  - Một giao diện chung cho macOS và Windows, sáng/tối theo hệ thống, nhẹ và khởi động nhanh.
  - Chạy nền trên Menu Bar (Mac) / khay hệ thống (Windows), thông báo khi tải xong.
- **Chống ngủ máy (Sleep Prevention)**: Tự động giữ máy luôn thức trong quá trình tải để không bị đứt kết nối mạng giữa chừng.
- **Tự động bắt link Clipboard**: Copy link video/âm thanh từ bất kỳ trình duyệt nào là app tự động nhận diện và đưa vào danh sách tải ngay.
- **Hỗ trợ Playlist & Danh sách phát**: Quét và xem trước danh sách phát, hỗ trợ tải trọn bộ và nhận diện thông minh đài phát Mix.
- **Tính năng cốt lõi**:
  - Hỗ trợ tải Video chất lượng cao (lên đến 4K) hoặc trích xuất Audio (MP3/M4A chất lượng cao có bìa bài hát).
  - Khi chọn 480p/720p/1080p/1440p/2160p, ứng dụng chỉ tải đúng độ phân giải đó và báo rõ nếu nguồn không có luồng phù hợp.
  - Tích hợp sẵn bộ giải mã truyền thông độc lập, tự động tối ưu hóa luồng tải và thử lại thông minh khi gặp lỗi.

---

## 🚀 Hướng dẫn cài đặt

### Dành cho macOS:
1. Tải file `.dmg` tương ứng với dòng máy của bạn:
   - [Tải QDown cho Mac Apple Silicon (.dmg)](https://github.com/beolamtat/qtube/releases/download/v2.0.1/QDown-2.0.1-AppleSilicon.dmg)
   - [Tải QDown cho Mac chip Intel (.dmg)](https://github.com/beolamtat/qtube/releases/download/v2.0.1/QDown-2.0.1-Intel.dmg)
2. Mở file `.dmg` vừa tải về, kéo biểu tượng **QDown** vào thư mục **Applications**.
3. Mở **QDown** từ Launchpad hoặc thư mục Applications để sử dụng.

> [!NOTE]
> **Lưu ý khi mở lần đầu trên macOS (Nếu hiển thị cảnh báo chưa xác minh):**
> 1. Đóng thông báo cảnh báo của macOS.
> 2. Vào **System Settings** > **Privacy & Security**.
> 3. Cuộn xuống mục **Security**, bấm **Open Anyway** và chọn **Open** để xác nhận.
> *(Bạn chỉ cần thực hiện bước này một lần duy nhất).*

### Dành cho Windows:
1. Tải file cài đặt trọn gói: [**Tải về QDown-2.0.1-Windows-x64-Setup.exe**](https://github.com/beolamtat/qtube/releases/download/v2.0.1/QDown-2.0.1-Windows-x64-Setup.exe) (~86 MB)
2. Mở file setup vừa tải và nhấn **Next** để hoàn tất cài đặt (đã gồm sẵn toàn bộ công cụ cần thiết, không cần cài thêm gì).
3. Mở **QDown** từ Desktop hoặc Start Menu để bắt đầu sử dụng.

> [!NOTE]
> **Lưu ý khi mở lần đầu trên Windows (Nếu Windows Defender SmartScreen hiển thị cảnh báo):**
> Do phần mềm mới được phát hành, Windows có thể hiển thị bảng thông báo màu xanh *"Windows protected your PC / Windows đã bảo vệ PC của bạn"*:
> 1. Bấm vào dòng chữ **"More info" (Xem thêm thông tin)**.
> 2. Bấm nút **"Run anyway" (Vẫn chạy)** để tiến hành cài đặt bình thường.
>
> Nếu cảnh báo ghi **Smart App Control blocked an app** (mã 4551), đây là chính sách khác với SmartScreen và không có nút **Run anyway** cho từng ứng dụng. Mở **Windows Security > App & browser control > Smart App Control settings** để kiểm tra trạng thái. Chỉ khi bạn tin cậy nguồn tải và chấp nhận thay đổi bảo vệ cho toàn bộ máy, bạn mới nên cân nhắc tắt Smart App Control; có thể không bật lại được nếu không cài đặt lại Windows.

---

## 💻 Yêu cầu hệ thống

- **macOS**: macOS 13.0 (Ventura) trở lên (hỗ trợ cả Apple Silicon M1/M2/M3/M4 và chip Intel).
- **Windows**: Windows 10 (bản 64-bit build 1809 trở lên) hoặc Windows 11.
