# Phân Tích Kỹ Thuật WinRAT (WinRAT Technical Analysis)

> **⚠️ TUYÊN BỐ MIỄN TRỪ TRÁCH NHIỆM (DISCLAIMER)**
>
> Kho lưu trữ này chứa các đoạn mã và logic được bóc tách từ một mẫu Remote Access Trojan (RAT) nhằm mục đích **nghiên cứu và giáo dục**.
> Mục tiêu của dự án là phân tích cách thức mã độc tương tác với Windows API, cơ chế duy trì hoạt động (persistence) và giao thức mạng.
>
> **Tác giả KHÔNG chịu trách nhiệm cho bất kỳ hành vi sử dụng sai trái nào.** Tuyệt đối không sử dụng mã nguồn này trên các hệ thống mà bạn không sở hữu hoặc không có quyền thử nghiệm.

## 🔍 Tổng Quan (Overview)

Dự án này thực hiện kỹ thuật đảo ngược (reverse engineering) và chia nhỏ một con RAT thành các mô-đun độc lập. Bằng cách cô lập các chức năng này, các nhà nghiên cứu bảo mật có thể hiểu rõ hơn về các vector tấn công và cách phòng chống.

Bộ mã nguồn tập trung vào việc minh họa cách lạm dụng **WinAPI** trong môi trường kiểm thử.

## 📂 Các Mô-đun & Chức Năng (Modules)

Dựa trên quá trình phân tích, mã độc đã được chia tách thành các thư viện cốt lõi sau:

### 1. Cơ Chế Duy Trì (Persistence)
* [cite_start]**Thao tác Registry:** Kỹ thuật tự khởi động cùng Windows bằng cách ghi vào khóa `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`[cite: 1].
* [cite_start]**API sử dụng:** `RegOpenKey`, `RegSetValueEx`[cite: 1, 2].

### 2. Giao Tiếp Mạng (C2 Communication)
* [cite_start]**Quản lý Socket:** Triển khai kết nối TCP thô (Raw TCP) để nhận lệnh điều khiển từ xa[cite: 3].
* [cite_start]**Kỹ thuật:** Sử dụng thư viện `Winsock2` (`ws2_32.lib`) với các hàm `bind`, `listen`, `accept` để thiết lập kênh truyền tin[cite: 4, 7, 8, 10].

### 3. Giám Sát & Theo Dõi (Surveillance)
* [cite_start]**Keylogger:** Ghi lại thao tác bàn phím sử dụng `SetWindowsHookEx` (Low-level Keyboard Hook)[cite: 26].
* [cite_start]**Chụp màn hình (Screen Capture):** Sử dụng GDI+ (`CreateCompatibleBitmap`, `Blt`) để chụp ảnh màn hình và xử lý bộ nhớ[cite: 21, 22, 23].
* [cite_start]**Thu thập Media:** Giao tiếp với Webcam thông qua **DirectShow** (`dshow.h`) và Filter Graph[cite: 28, 29, 30].

### 4. Điều Khiển & Tự Động Hóa (System Control)
* [cite_start]**Mô phỏng thao tác:** Tự động hóa việc di chuyển chuột và gõ phím thông qua `SendInput` và `mouse_event`[cite: 18, 19, 20].
* [cite_start]**Quản lý nguồn:** Các hàm thực thi lệnh tắt máy (Shutdown) hoặc khởi động lại (Reboot) nạn nhân bằng `ExitWindowsEx`[cite: 27].
* [cite_start]**Thực thi ẩn:** Chạy các lệnh hoặc tiến trình ẩn danh bằng `CreateProcess`[cite: 16].

### 5. Khai Thác Thông Tin (Credential Access)
* [cite_start]**Trích xuất mật khẩu:** Kỹ thuật dump thông tin xác thực Windows đã lưu bằng API `wincred.h` (`CredReadW`).

## 🛠️ Công Nghệ Sử Dụng (Tech Stack)

* **Ngôn ngữ:** C++
* **Hệ điều hành mục tiêu:** Windows
* **Thư viện chính:**
    * `Windows API` (User32, Kernel32, Advapi32)
    * `Winsock2` (Networking)
    * `GDI+` (Graphics)
    * `DirectShow` (Multimedia)

## 🛡️ Dấu Hiệu Nhận Biết & Phòng Chống

Dựa trên mã nguồn phân tích, có thể phát hiện mã độc này thông qua:
* **Registry:** Giám sát các thay đổi tại `CurrentVersion\Run`.
* **Hooks:** Phát hiện các global hook đáng ngờ từ các tiến trình không có chữ ký số.
* **Network:** Theo dõi lưu lượng mạng TCP bất thường trên các cổng lạ.

---

## 📝 Giấy Phép (License)

Dự án mã nguồn mở dành cho mục đích phân tích kỹ thuật và giáo dục.