<div align="center">

# Rust 10 (Build 27H26)

**Rewriting Windows completely from scratch in `no\_std` Rust — built for `x86\_64` with UEFI/BIOS boot, Fluent Design UI, and native Win32 compatibility.**

[!\[Language](https://img.shields.io/badge/Language-Rust%20(no\_\_std)-orange.svg?style=flat-square\&logo=rust)](https://www.rust-lang.org/)
[!\[Arch](https://img.shields.io/badge/Arch-x86\_\_64-blue.svg?style=flat-square)](https://en.wikipedia.org/wiki/X86-64)
[!\[Boot](https://img.shields.io/badge/Boot-UEFI%20%7C%20Legacy%20BIOS-green.svg?style=flat-square)](#)
[!\[Build](https://img.shields.io/badge/Build-27H26%20(OS%2027260)-purple.svg?style=flat-square)](#)
[!\[QA Status](https://img.shields.io/badge/Stress%20Test-PASS%20100%25-brightgreen.svg?style=flat-square)](#benchmark--kiểm-tải-hệ-thống)

<br/>

!\[Rust 10 Clean Desktop](img/qa\_clean\_desktop\_alpha.png)

</div>

\---

## Tổng quan (Overview)

**Rust 10 (Build 27H26)** là dự án viết lại hệ điều hành Windows hoàn toàn từ đầu bằng ngôn ngữ **Rust (`no\_std`)**, tập trung vào **hiệu năng thực tế**, **độ ổn định bộ nhớ** và **trải nghiệm người dùng liền mạch** tương đồng với Windows 11.

Toàn bộ luồng sử dụng được xây dựng tự nhiên như một hệ điều hành thương mại:
`Boot Splash sạch` → `ISO Setup (Phân vùng / Dual-Boot)` → `Getting ready` → `OOBE` → `Lock Screen` → `Clean Desktop`.

\---

## Tính năng nổi bật (Key Features)

* **Giao diện Fluent Design \& Compositor 60 FPS:**

  * Hiệu ứng Mica/Acrylic, hỗ trợ đầy đủ **Light Mode / Dark Mode**, Accent Color, và hình nền mặc định độ phân giải cao.
  * Icon chuẩn Windows 11 hỗ trợ **Alpha Blending 32-bit** sắc nét (không nền đen) cùng bộ icon System Tray chuẩn Fluent Outline.
  * Hỗ trợ **System-wide Drag \& Drop** (kéo thả icon trên Desktop có Snap-to-Grid, vẽ khung chọn Marquee, kéo thả file giữa Desktop ↔ File Explorer ↔ Ứng dụng).
* **Tầng tương thích ứng dụng Win32 (`rust10-win32-compat`):**

  * Trình nạp **PE32 / PE32+** hỗ trợ chạy các tệp `.exe` gốc từ Windows thông qua cầu nối `user32` / `gdi32` / `kernel32` nối trực tiếp vào Compositor của Rust 10.
  * Cơ chế Fallback mượt mà và ghi log API thiếu vào `Event Viewer`, đảm bảo không gây crash hệ thống.
* **Hệ sinh thái ứng dụng \& Quản trị đầy đủ:**

  * **11 phân mục Windows Settings (`ms-settings:`):** Lưu cấu hình bền vững xuống Registry (`HKCU` / `HKLM`).
  * **Ứng dụng hằng ngày:** File Explorer (đa tab, Drag \& Drop), Notepad (Word Wrap, UTF-8), Calculator, Paint, Snipping Tool, Photos, Media Player, Clock, Sticky Notes, và **Rust 10 Browser** (đa tab, tải file vào `Downloads`).
  * **14 Công cụ quản trị gắn dữ liệu thật:** Task Manager (đo CPU Delta Tick \& RAM thật từ Kernel/VMM), Resource Monitor, Terminal/CMD, Run (`Win + R`), Control Panel, Registry Editor, Device Manager (PCI/ACPI thật), Disk Management, Services, Event Viewer, System Information, Disk Cleanup, Winver, On-Screen Keyboard \& Magnifier.
* **Hỗ trợ phần cứng \& Driver Out-of-the-Box:**

  * Boot kép **UEFI x64** và **Legacy BIOS**, SMP Multi-Core, NVMe / AHCI / IDE, xHCI USB HID, Intel e1000 / Realtek LAN \& Wi-Fi, Intel HDA / AC97 Audio, UEFI GOP / VESA Framebuffer.

\---

## Hình ảnh thực tế (Screenshots)

|Clean Desktop (Alpha Icons)|Start Menu \& Search|
|:-:|:-:|
|!\[Clean Desktop](img/qa\_clean\_desktop\_alpha.png)|!\[Start Menu](img/ui\_start\_pinned.png)|

|Task Manager (CPU/RAM thật)|File Explorer \& Rust 10 Browser|
|:-:|:-:|
|!\[Task Manager](img/qa\_taskmgr\_real.png)|!\[File Explorer](img/qa\_explorer\_fixed.png)|

|Settings (Dark Mode)|Light Mode \& System Tray|
|:-:|:-:|
|!\[Settings Dark](img/ui\_settings\_dark.png)|!\[Light Mode](img/qa\_light\_tray\_icons.png)|

|Lock Screen|OOBE (Out-of-Box Experience)|
|:-:|:-:|
|!\[Lock Screen](img/ui\_lock\_screen.png)|!\[OOBE](img/dot2\_oobe\_natural\_no\_skip.png)|

|System Admin Tools (`regedit`, `control`, `devmgmt`)|Disk, Services, Event Viewer \& System Info|
|:-:|:-:|
|!\[Admin Tools 1](img/dot4\_regedit\_control\_devmgmt.png)|!\[Admin Tools 2](img/dot4\_disk\_services\_event\_msinfo.png)|

\---

## Benchmark \& Kiểm tải hệ thống

> \*\*Lưu ý (Disclaimer):\*\* Các số liệu dưới đây được đo đạc trong \*\*môi trường thí nghiệm riêng\*\* trên máy ảo \*\*QEMU UEFI (`1920x1080`, `743 MiB` RAM khả dụng, `2` nhân SMP)\*\*. Kết quả tiêu thụ RAM, CPU và hiệu năng thực tế có thể khác nhau tùy thuộc vào cấu hình phần cứng, trình ảo hóa hoặc độ phân giải màn hình của từng máy.

### Bảng kết quả kiểm tải ứng dụng văn phòng \& kiểm tra rò rỉ bộ nhớ

|Giai đoạn / Ứng dụng|RAM ăn thêm (`heap\_net` delta)|Bộ nhớ riêng App (`APP`)|CPU Hệ thống (`sys\_cpu`) / `System/Shell` (`p4`)|Ghi chú xác thực|
|-|:-:|:-:|:-:|-|
|**Baseline Idle** (sau OOBE, 0 app)|`20,967.1 KiB` *(nền)*|`—`|`12% → 5% → 5%` *(ổn định xuống `1%`)*|Physical RAM dùng: `48.4 MiB / 743 MiB`; `Idle (PID 0)`: `97%–99%`|
|**+ File Explorer**|`+10.0 KiB`|`0.6 KiB`|`1%` / `1%`|Liệt kê `C:\\Users\\User`|
|**+ Notepad (file `100 KB`)**|`+354.3 KiB`|`134.6 KiB`|`1%` / `1%`|Ghi \& đọc kiểm chứng `102,398 B` (`QA\_Stress\_100KB.txt`) + Page Cache `+100 KiB`|
|**+ Calculator**|`+1.9 KiB`|`0.1 KiB`|`1%` / `1%`|Chuỗi `12345\*67+890=` → `display=828005`|
|**+ Browser (4 tabs)**|`+9.9 KiB`|`5.1 KiB`|`1%` / `1%`|4 tab `start/drivers/webview/downloads`|
|**+ Settings (Light ↔ Dark)**|`+8.0 KiB`|`0.2 KiB`|`1%` / `1%`|Đổi Light/Dark giữ nguyên hình nền|
|**+ Paint (`420x250` canvas)**|`+410.2 KiB`|`410.2 KiB`|`1%` / `1%`|Buffer ARGB `420,000 B`|
|**+ Task Manager (đủ 7 app mở)**|`+1.9 KiB`|`0.3 KiB`|`1%` / `1%`|**Peak RAM:** `21,763.4 KiB` (`+796.2 KiB` so với Baseline), `PID 4 = 1%`, `PID 0 = 99%`|
|**Drag \& Focus Stress (`20 frames`)**|`+0.1 KiB`|`—`|`4%` / `4%`|`0` lỗi, `pf\_viol=0`|
|**Đóng toàn bộ — Vòng 1**|`21,009.4 KiB` (`+42.2 KiB` vs Base)|`0 B`|`6%`|Giải phóng Paint `410 KiB`, Notepad `134 KiB`, Cache `1420 → 1320 KiB`|
|**Đóng toàn bộ — Vòng 2**|`21,010.3 KiB` (**`+1.0 KiB` vs Vòng 1**)|`0 B`|`18%` *(vừa đóng)*|Mở lại 7 app + drag 10 frame + đóng sạch|
|**Đóng toàn bộ — Vòng 3**|`21,010.6 KiB` (**`+1.2 KiB` vs Vòng 1**)|`0 B`|`15%` *(vừa đóng)*|**Không rò rỉ bộ nhớ**; `pf\_viol=0`, `0` Panic/Page Fault|

**Kết luận QA (trong thí nghiệm trên):** **ĐẠT (PASS 100%)** — Độ trôi bộ nhớ giữa Vòng 1 và Vòng 3 chỉ `+1.2 KiB` (\~`0 B` leak), `0` lỗi trang / `0` ngoại lệ, CPU khi Idle thực tế ổn định ở `1%–5%` (`PID 0 = 97%–99%`).

\---

## Hướng dẫn Build \& Chạy thử (Getting Started)

### Yêu cầu môi trường

* **Rust Nightly Toolchain** (`rustup toolchain install nightly`)
* Target: `x86\_64-unknown-none` và `x86\_64-unknown-uefi`
* **QEMU** (`qemu-system-x86\_64`) + firmware **OVMF** (cho chế độ UEFI)

### Biên dịch \& Chạy trên QEMU

```powershell
# 1. Biên dịch toàn bộ hệ điều hành ở chế độ Release
cargo build --release

# 2. Chạy thử trên QEMU (UEFI)
.\\scripts\\run-qemu.ps1

# 3. Đóng gói file ISO Bootable (UEFI + Legacy BIOS)
.\\scripts\\build-iso.ps1
```

File ISO đầu ra sẽ được lưu tại `dist/Rust10\_Build\_27H26.iso` kèm mã kiểm tra `dist/Rust10\_Build\_27H26.iso.sha256`.

\---

## Đóng góp \& Giấy phép (License)

Mọi đóng góp, báo lỗi (Issues) hoặc đề xuất tính năng (Pull Requests) đều được hoan nghênh!
Dự án được phát triển với mục đích nghiên cứu, học tập và xây dựng hệ điều hành thế hệ mới bằng Rust.

