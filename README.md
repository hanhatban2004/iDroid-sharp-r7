# iDroid — bản tối ưu cho Sharp R7

Bản dựng lại từ **iDroid v0.11.0** ([tiann/iDroid](https://github.com/tiann/iDroid), giấy phép GPL-3.0-or-later) cho máy Sharp R7 (màn hình 240 Hz, Adreno 730).

- APK mới nhất: **iDroid-0.11.0-r7.5.apk** — tải ở mục [Releases](../../releases/latest).
- SHA-256: xem file `iDroid-0.11.0-r7.5.apk.sha256`.
- Chỉ còn bản r7.5; các bản r7, r7.2, r7.3, r7.4 đã bị xoá.

## Có gì trong bản r7.5

Toàn bộ thư viện native/asset lấy nguyên byte-for-byte từ APK chính thức v0.11.0; chỉ phần Java và tài nguyên chuỗi được sửa/thêm.

**Nguyên nhân nóng máy / quá tải CPU / rớt FPS:** mặc định cũ vẽ iOS ở 390 pt @ 3× (1170×2538 ≈ 3 triệu pixel) và cho chạy tới 120 Hz → ~356 triệu pixel/giây, cộng thêm CPU phải dịch lệnh Vulkan cho Adreno 730 qua Turnip mỗi khung hình. Chip chạm ngưỡng nhiệt rồi tự hạ xung nên FPS giật không đều.

Bản r7.5 hạ tải mặc định (vẫn đổi lại được trong **Cài đặt → Hiển thị và đồ hoạ**):

1. **Kích thước kết xuất iOS mặc định = 360 pt @ 2× → 720×1560** (≈1,1 triệu pixel, chỉ còn ~37% số pixel so với mặc định cũ). Nếu bạn đã tự chọn giá trị khác thì giá trị đã lưu vẫn được giữ.
2. **Tần số quét mặc định = 60 Hz** thay cho Auto (tối đa 120 Hz) → số khung hình mỗi giây giảm một nửa. Vẫn chọn được Auto / 120 Hz / 90 Hz / 60 Hz / 30 Hz. Bỏ xử lý khoá cũ `cap-60hz` (giờ 60 Hz đã là mặc định).
3. Tổng lượng pixel phải vẽ và truyền mỗi giây giảm khoảng **5 lần** so với r7.4, CPU cũng nhẹ đi theo.
4. **Giữ nguyên các tinh chỉnh của r7.4**: Turnip GPU Mode mặc định "Bật UBWC + Flag Hint" (nếu hình bị chấm đen/lỗi: chọn "An toàn (Tắt UBWC)" rồi khởi động lại), iOS "Giảm trong suốt" bật sẵn, Direct display link bật sẵn, Android frame hints (ADPF), nhịp khung hình, nhóm "Tinh chỉnh độ mượt", `classes.dex` biên dịch kèm `app/libs/runtime/*.jar` (1010 lớp), manifest + `resources.arsc` + `res/` link cùng một lần.

## Cài đặt

1. **Gỡ bản iDroid đang cài trước** (khoá ký của bản này là khoá tự tạo, tên `iDroid R7 community build`, khác khoá chính thức nên không cài đè được). Dữ liệu ứng dụng và bước chuẩn bị firmware vào màn sẽ chạy lại — nhờ đó mặc định mới của r7.5 cũng được áp dụng.
2. Cài `iDroid-0.11.0-r7.5.apk` (cho phép cài từ nguồn không xác định nếu được hỏi).
3. Mở app → **Cài đặt → Hiển thị và đồ hoạ** để đổi tần số quét / kích thước hiển thị / tinh chỉnh độ mượt.

> Nếu chỉ cài đè (không gỡ) thì các mục đã từng lưu từ r7.4 vẫn thắng mặc định mới: hãy vào Cài đặt chọn Tần số quét = 60 Hz và Chất lượng kết xuất = 2×.

## Ghi chú

- Chưa được kiểm thử trên thiết bị Sharp R7 thật (chỉ kiểm tra tĩnh: chữ ký APK v2/v3, zipalign, badging, đối chiếu thư viện/tài nguyên với bản chính thức, kiểm tra bytecode mặc định trong dex). Nếu còn lỗi, hãy gửi logcat hoặc "Báo cáo lỗi" trong app.
- Nếu vẫn nóng/rớt FPS: thử **Kích thước hiển thị 320 pt**, **Tần số quét 30 Hz**, tránh vừa sạc vừa dùng; bật tiết kiệm pin của Android cũng ép trần 60 Hz.
- Patch `sharp-r7-smooth-tune.patch` chứa toàn bộ thay đổi so với v0.11.0 (21 tệp, +219/−31 dòng).
- Nội dung repo và bản phát hành được tạo bởi AI agent Lemon Code thay mặt hanhatban2004.
