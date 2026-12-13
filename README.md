# WaveCast — Wireless Hi-Fi Audio Studio (Windows 10 / 11)

**WaveCast** giúp PC/Laptop Windows 10 & Windows 11 phát âm thanh Bluetooth chuẩn **Hi-Res** trực tiếp tới tai nghe/loa không dây (**LDAC**, **LHDC V5**, **aptX Adaptive / HD / Low Latency**, **AAC**, **SBC XQ**, **Opus**, **LC3**) mà **không cần mua thêm USB Bluetooth Dongle**, kèm bộ **Equalizer 10-band** thời gian thực và khôi phục về driver Bluetooth Windows mặc định chỉ với 1 bấm.

**Tác giả:** Nam Tran ([@tdnamvn](https://github.com/tdnamvn))

---

## Tải về bản mới nhất (v1.1.1)
- **Trang Releases:** https://github.com/tdnamvn/WaveCast-Dist/releases/latest
- **Tải trực tiếp (`WaveCast-v1.1.1-x64.zip`):** https://github.com/tdnamvn/WaveCast-Dist/releases/download/v1.1.1/WaveCast-v1.1.1-x64.zip

> Bản đóng gói **Self-Contained x64** — chạy thẳng không cần cài thêm `.NET Runtime` hay `Visual C++ Redistributable`.

---

## Changelog

### v1.1.1 (2026-12-13)
- **Bluetooth Connection Stability:** Improved adapter initialization, link handshake resilience, and automatic recovery across Windows 10/11 hosts.
- **Audio Buffer & Single-Output Optimization:** Tuned audio capture latency and host output routing consistency.
- **Startup & Device Compatibility:** Enhanced Windows logon auto-start (`Start with Windows` / `Start Minimized`), automatic update checks, and Home `Quick Codec` filtering by supported device capabilities.
- **UI Responsiveness:** Refined layout alignment, dark studio theme contrast, and `About` system info.

### v1.1.0
- Hỗ trợ `LDAC`, `LHDC V5`, `aptX Adaptive / HD / Low Latency`, `AAC`, `SBC XQ`, `Opus`, `SSC`, `LC3` không cần dongle ngoài.
- Thêm tab `Equalizer` 10-band riêng biệt với preset áp dụng tức thì và `Crossfeed`.
- Bổ sung cơ chế giữ phát âm thanh 1 thiết bị duy nhất (`Mute Host Speakers`) và nút khôi phục driver Windows gốc (`Restore Default`).

---

## Hướng dẫn cài đặt & sử dụng

### Bước 1: Giải nén & Khởi chạy
1. Tải file [`WaveCast-v1.1.1-x64.zip`](https://github.com/tdnamvn/WaveCast-Dist/releases/download/v1.1.1/WaveCast-v1.1.1-x64.zip) về máy.
2. **Quan trọng:** Nhấn chuột phải vào file `.zip` → **Properties** → tích chọn **Unblock** (nếu có) → **Apply / OK**, sau đó giải nén ra một thư mục cố định (ví dụ: `C:\Apps\WaveCast`).
3. Chạy **`WaveCast.exe`** và chọn **Yes** ở cửa sổ xác nhận quyền Administrator (UAC).

### Bước 2: Chuyển Adapter Bluetooth sang chế độ Hi-Res (WinUSB)
1. Mở tab **Adapters** ở menu bên trái → chọn card Bluetooth → bấm **Install Driver**.
2. *(Riêng chip MediaTek như `MT7925`)* Giữ tắt `LE Audio (Experimental)`. Nếu chip Bluetooth bị treo sau khi đổi driver, nhấn giữ **`Shift` + bấm `Shut down`** trên Windows rồi chờ **15 giây** trước khi bật lại máy.

### Bước 3: Kết nối thiết bị, chọn Codec & Equalizer
1. Mở tab **Home** → bấm **Import Pairings** (hoặc bật Pairing trên tai nghe/loa rồi bấm **Scan**).
2. Chọn codec ở **Quick Codec** (tự động lọc đúng các codec tai nghe hỗ trợ) hoặc tinh chỉnh sâu ở tab **Codecs** và **Equalizer** → bấm **Connect**.
3. Để bật **Khởi động cùng Windows** hoặc **Tự kiểm tra cập nhật**, vào tab **Settings**.

---

## Khôi phục Driver Bluetooth Windows mặc định
- Vào tab **Adapters** → bấm **Restore Default**, hoặc chạy bằng PowerShell Admin:
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\scripts\driver-switch.ps1 -Action RestoreInbox
  ```

---

## Disclaimer
WaveCast is provided "AS IS" without warranty of any kind for personal, non-commercial use. WaveCast is an independent application and is not affiliated with Sony, Qualcomm, Savitech, Samsung, Bluetooth SIG, or Microsoft. All trademarks remain the property of their respective owners.