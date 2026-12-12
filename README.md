# WaveCast — Wireless Hi-Fi Audio Studio (Windows 10 / 11)

**WaveCast** giúp PC/Laptop Windows 10 & Windows 11 phát âm thanh Bluetooth chuẩn **Hi-Res** trực tiếp tới tai nghe/loa không dây (**LDAC**, **LHDC V5**, **aptX Adaptive / HD / Low Latency**, **AAC**, **SBC XQ**, **Opus**, **LC3**) mà **không cần mua thêm USB Bluetooth Dongle**, kèm bộ **Equalizer 10-band** thời gian thực và khôi phục về driver Bluetooth Windows mặc định chỉ với 1 bấm.

**Tác giả:** Nam Tran ([@tdnamvn](https://github.com/tdnamvn))

---

## Tải về bản cài đặt mới nhất (v1.1.0)
- **Trang Releases:** https://github.com/tdnamvn/WaveCast-Dist/releases/latest
- **Tải trực tiếp (`WaveCast-v1.1.0-x64.zip`):** https://github.com/tdnamvn/WaveCast-Dist/releases/download/v1.1.0/WaveCast-v1.1.0-x64.zip

> Bản đóng gói **Self-Contained x64** — chạy thẳng không cần cài thêm `.NET Runtime` hay `Visual C++ Redistributable`.

---

## Changelog — v1.1.0
- **Mở khóa đầy đủ Hi-Res Bluetooth Codecs không cần dongle ngoài:** Hỗ trợ `LDAC` (tới `990 kbps @ 96 kHz / 24-32 bit` + ABR), `LHDC V5` (tới `1000 kbps @ 192 kHz`), `aptX Adaptive / HD / Low Latency / Classic`, `AAC (FDK-AAC)`, `SBC XQ` (`552 kbps`), `Opus`, `SSC`, và `LC3`.
- **Tab Equalizer riêng biệt:** Giao diện preset chỉnh tức thì không ngắt nhạc (`Off`, `Dynamic`, `Game`, `Movie`, `Music`, `Voice`, `Flat`, `Custom 1–3`) cùng Equalizer 10 dải tần (`31 Hz – 16 kHz`, `±12 dB`) và hiệu ứng `Crossfeed`.
- **Ổn định kết nối & Sửa lỗi UI:** Tự động đồng bộ trạng thái banner khi phát nhạc thành công, tối ưu bố cục 3 cột trang `Codecs`, bổ sung tab `About` kèm nút copy thông tin chẩn đoán nhanh.
- **Bảo mật & Tương thích đa máy:** Phân quyền pipe chuẩn `Admin/SYSTEM`, chống DLL hijacking (`System32`), kiểm tra pre-flight lúc khởi động (`bthserv`, `Audiosrv`, quyền Admin), hỗ trợ **1-click khôi phục driver Windows gốc (`BthA2dp.sys` / OEM)**.
- **Giao diện Dark Slate (`#0F131A`) & Icon mới:** Đồng bộ màu chữ/tương phản trên cả Windows dùng Light Mode hoặc Dark Mode.

---

## Yêu cầu hệ thống
- **Hệ điều hành:** Windows 10 (1903+) hoặc Windows 11 (21H2–24H2+), **64-bit (`x64`)**.
- **Quyền sử dụng:** Administrator (bấm **Yes** khi Windows hỏi hộp thoại UAC lúc mở app để chuyển đổi driver WinUSB).
- **Bluetooth Adapter:** Tương thích hầu hết card USB/onboard Intel, Realtek, Qualcomm, MediaTek, Broadcom.

---

## Hướng dẫn cài đặt & sử dụng

### Bước 1: Giải nén & Khởi chạy
1. Tải file [`WaveCast-v1.1.0-x64.zip`](https://github.com/tdnamvn/WaveCast-Dist/releases/download/v1.1.0/WaveCast-v1.1.0-x64.zip) về máy.
2. **Quan trọng:** Nhấn chuột phải vào file `.zip` → **Properties** → tích chọn **Unblock** (nếu có) → **Apply / OK**, sau đó giải nén ra một thư mục cố định (ví dụ: `C:\Apps\WaveCast`).
3. Chạy **`WaveCast.exe`** và chọn **Yes** ở cửa sổ xác nhận quyền Administrator (UAC).

### Bước 2: Chuyển Adapter Bluetooth sang chế độ Hi-Res (WinUSB)
1. Mở tab **Adapters** ở menu bên trái.
2. Chọn card Bluetooth của máy và bấm **Install Driver**.
3. Chờ vài giây để phần mềm gắn driver WinUSB (có thể quét lại thiết bị tự động).
   - **Lưu ý riêng cho chip MediaTek (ví dụ `MT7925`):** Không bật `LE Audio (Experimental)`. Nếu máy hiển thị cảnh báo *MediaTek LE Audio Conflict*, bấm **Disable LE Audio** ngay trong tab `Home`. Nếu chip Bluetooth bị treo sau khi đổi driver, nhấn giữ phím **`Shift` + bấm `Shut down`** trên Windows rồi chờ **15 giây** trước khi bật lại máy.

### Bước 3: Kết nối tai nghe / loa & chọn Codec
1. Mở tab **Home** → bấm **Import Pairings** (để lấy danh sách thiết bị đã pair sẵn trên Windows) hoặc bấm **Scan** khi tai nghe/loa đang bật chế độ Pairing.
2. Chọn thiết bị (ví dụ loa/tai nghe hỗ trợ LDAC) → qua tab **Codecs**:
   - Chọn codec mong muốn (**`LDAC`**, **`LHDC V5`**, **`aptX HD`**, **`SBC XQ`**...) → chọn `Bitrate` (`HQ`), `Sample Rate` (`Auto` hoặc `96 kHz`), bật `ABR` nếu muốn tự điều chỉnh bitrate chống giật → bấm **Apply**.
3. Quay lại **Home** và bấm **Connect** để bắt đầu phát âm thanh Hi-Res.

### Bước 4: Tinh chỉnh âm thanh ở tab Equalizer (EQ)
- Mở tab **Equalizer** → chọn nhanh preset **`Dynamic`**, **`Game`**, **`Movie`**, **`Music`**, **`Voice`**, **`Flat`** hoặc tự kéo 10 thanh EQ rồi lưu vào **`Custom 1–3`** (áp dụng trực tiếp theo thời gian thực, không ngắt nhạc).
- Có thể bật thêm **Crossfeed** để âm trường tai nghe tự nhiên như nghe loa ngoài.

---

## Cách khôi phục Driver Bluetooth Windows mặc định
Khi muốn quay lại driver Bluetooth chuẩn của Windows (để dùng micro gọi thoại HFP/Windows Settings gốc):
- **Cách 1 (Trong app):** Vào tab **Adapters** → bấm **Restore Default**.
- **Cách 2 (PowerShell Admin):** Chạy lệnh trong thư mục vừa giải nén:
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\scripts\driver-switch.ps1 -Action RestoreInbox
  ```

---

## Xử lý sự cố thường gặp
- **Không thấy thiết bị đã pair trước đó:** Bấm **Import Pairings** ở tab `Home` hoặc `Codecs`, hoặc đưa tai nghe/loa về chế độ Pairing rồi bấm **Scan**.
- **Bị cảnh báo Smart App Control / Windows SmartScreen:** Chuột phải vào file `.zip` chọn **Properties → Unblock** trước khi giải nén, hoặc mở `More info → Run anyway` ở SmartScreen. *(Trên các máy bật chế độ Strict của Smart App Control từ lúc cài Win, Windows chỉ cho phép chạy file có chữ ký số EV/Trusted Signing).*
- **Cần hỗ trợ / Báo lỗi:** Vào tab **About** → bấm **Copy Diagnostics** và gửi kèm thông số máy.
