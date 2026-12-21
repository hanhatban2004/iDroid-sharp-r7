# iDroid — bản tối ưu cho Sharp R7

Bản dựng lại từ **iDroid v0.11.0** ([tiann/iDroid](https://github.com/tiann/iDroid), giấy phép GPL-3.0-or-later) cho máy Sharp R7 (màn hình 240 Hz, Adreno 730).

- APK mới nhất: **iDroid-0.11.0-r7.3.apk** — tải ở mục [Releases](../../releases/latest).
- SHA-256: xem file `iDroid-0.11.0-r7.3.apk.sha256`.
- Bản r7.2 bị crash và bản r7 cũ đã bị xoá; chỉ còn bản r7.3.

## Có gì trong bản r7.3

Toàn bộ thư viện native/asset lấy nguyên byte-for-byte từ APK chính thức v0.11.0; chỉ phần Java và tài nguyên chuỗi được sửa/thêm.

1. **Giới hạn 120 Hz cho màn hình chính** (mặc định vẫn "Tự động"): màn hình 240 Hz bị SurfaceFlinger lặp/rớt khung hình khi vẽ theo tần số cao, nên trần được kẹp ở 120 Hz. Có thêm lựa chọn 120 Hz và 90 Hz.
2. **Nhóm "Tinh chỉnh độ mượt"** trong **Cài đặt → Hiển thị và đồ hoạ** (chỉ hiện với iOS):
   - **Nhịp khung hình (frame pacing)**: Mặc định / Thích ứng theo phase (`--adaptive-phase`) / Không giới nhịp (`--no-frame-pace`). Mặc định không thêm cờ gì.
   - **Android frame hints** (ADPF): bật sẵn như bản gốc (không thêm cờ); tắt thì thêm `--no-frame-hint`.
   - **Direct display link**: gửi khung hình thẳng từ gpu-host tới app, bỏ chặng relay (`--env IDROID_DISPLAY_DIRECT=1`). **Mặc định TẮT** (bật thử nếu muốn; chưa kiểm chứng trên máy thật nên để tắt cho an toàn).
3. **Sửa crash của r7.2**: file `classes.dex` của r7.2 thiếu toàn bộ lớp của các thư viện đi kèm (HiddenApiBypass, Shizuku API/AIDL/Provider/Shared, AndroidX annotation) do bước biên dịch bỏ sót `app/libs/runtime/*.jar`. Bản r7.3 biên dịch kèm các jar đó: `classes.dex` có 1009 lớp, đúng bằng 1002 lớp của bản chính thức cộng 7 lớp mới (`Tuning`, `Tuning$Pacing`, `Tuning$1` và 4 lớp lambda trong `SettingsActivity`).
4. **Bảng tài nguyên nhất quán**: `AndroidManifest.xml`, `resources.arsc` và toàn bộ `res/` được link trong cùng một lần `aapt2 link` (trước đây phần `res/` lấy từ APK chính thức còn bảng ID từ bản link mới, làm lệch ID tài nguyên, ví dụ nhãn shortcut bị sai).

## Cài đặt

1. **Gỡ bản iDroid đang cài trước** (khoá ký của bản này là khoá tự tạo, tên `iDroid R7 community build`, khác khoá chính thức nên không cài đè được). Dữ liệu ứng dụng và bước chuẩn bị firmware vào màn sẽ chạy lại.
2. Cài `iDroid-0.11.0-r7.3.apk` (cho phép cài từ nguồn không xác định nếu được hỏi).
3. Mở app → **Cài đặt → Hiển thị và đồ hoạ** để đổi tần số quét / tinh chỉnh độ mượt.

## Ghi chú

- Chưa được kiểm thử trên thiết bị Sharp R7 thật (chỉ kiểm tra tĩnh: chữ ký APK v2/v3, zipalign, badging, danh sách lớp trong dex, đối chiếu tài nguyên và thư viện native với bản chính thức). Nếu còn lỗi, hãy gửi logcat hoặc "Báo cáo lỗi" trong app (ứng dụng có màn hình xuất log).
- Patch `sharp-r7-smooth-tune.patch` chứa toàn bộ thay đổi so với v0.11.0 (7 tệp, +159/−6 dòng).
- Nội dung repo và bản phát hành được tạo bởi AI agent Lemon Code thay mặt hanhatban2004.
