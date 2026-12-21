# iDroid — bản tối ưu cho Sharp R7

Bản dựng lại từ **iDroid v0.11.0** ([tiann/iDroid](https://github.com/tiann/iDroid), giấy phép GPL-3.0-or-later) cho máy Sharp R7 (màn hình 240 Hz, Adreno 730).

- APK mới nhất: **iDroid-0.11.0-r7.4.apk** — tải ở mục [Releases](../../releases/latest).
- SHA-256: xem file `iDroid-0.11.0-r7.4.apk.sha256`.
- Chỉ còn bản r7.4; các bản r7, r7.2, r7.3 đã bị xoá.

## Có gì trong bản r7.4

Toàn bộ thư viện native/asset lấy nguyên byte-for-byte từ APK chính thức v0.11.0; chỉ phần Java và tài nguyên chuỗi được sửa/thêm.

Bản r7.4 giảm tải GPU và độ trễ từng khung hình để đỡ rớt FPS trên Sharp R7:

1. **Turnip GPU Mode mặc định = "Bật UBWC + Flag Hint"** (`TU_DEBUG=`, `FD_DEV_FEATURES=enable_tp_ubwc_flag_hint=1`): bật lại nén bộ nhớ khung hình UBWC thay vì "An toàn (Tắt UBWC)" (`TU_DEBUG=noubwc`) vốn tốn băng thông mỗi lần blit. Nếu thấy chấm đen hoặc hình bị lỗi, chọn **An toàn (Tắt UBWC)** rồi khởi động lại.
2. **Giảm trong suốt (iOS Reduce Transparency) bật sẵn**: tắt blur sau Dock, thư mục, Trung tâm điều khiển, thông báo và bàn phím — các pass đắt nhất trên Turnip ở 120 Hz. Có công tắc trong nhóm "Tinh chỉnh độ mượt" để bật lại hiệu ứng mờ.
3. **Direct display link bật sẵn**: khung hình đi thẳng từ gpu-host tới app, bớt một chặng relay mỗi khung hình. (Crash của r7.2 là do thiếu lớp trong `classes.dex`, không phải do tuỳ chọn này.) Có thể tắt trong Cài đặt.
4. **Giữ các tinh chỉnh của r7.3**: kẹp nhịp màn hình tối đa 120 Hz (mặc định Auto; chọn thêm 120 Hz / 90 Hz), nhịp khung hình (Mặc định / Thích ứng phase / Không giới nhịp), Android frame hints (ADPF), `classes.dex` biên dịch kèm `app/libs/runtime/*.jar` (1010 lớp), manifest + `resources.arsc` + `res/` link cùng một lần.

## Cài đặt

1. **Gỡ bản iDroid đang cài trước** (khoá ký của bản này là khoá tự tạo, tên `iDroid R7 community build`, khác khoá chính thức nên không cài đè được). Dữ liệu ứng dụng và bước chuẩn bị firmware vào màn sẽ chạy lại.
2. Cài `iDroid-0.11.0-r7.4.apk` (cho phép cài từ nguồn không xác định nếu được hỏi).
3. Mở app → **Cài đặt → Hiển thị và đồ hoạ** để đổi tần số quét / tinh chỉnh độ mượt.

## Ghi chú

- Chưa được kiểm thử trên thiết bị Sharp R7 thật (chỉ kiểm tra tĩnh: chữ ký APK v2/v3, zipalign, badging, danh sách lớp trong dex, đối chiếu tài nguyên và thư viện native với bản chính thức). Nếu còn lỗi, hãy gửi logcat hoặc "Báo cáo lỗi" trong app (ứng dụng có màn hình xuất log).
- Nếu vẫn rớt FPS: trong **Hiển thị và đồ hoạ** thử **Chất lượng kết xuất → 2×** (giảm số pixel còn khoảng 4/9), hoặc hạ **Tần số quét** xuống 90 Hz / 60 Hz.
- Patch `sharp-r7-smooth-tune.patch` chứa toàn bộ thay đổi so với v0.11.0 (9 tệp, +195/−12 dòng).
- Nội dung repo và bản phát hành được tạo bởi AI agent Lemon Code thay mặt hanhatban2004.
