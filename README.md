# iDroid — bản tối ưu cho Sharp R7

Bản dựng lại từ **iDroid v0.11.0** ([tiann/iDroid](https://github.com/tiann/iDroid), giấy phép GPL-3.0-or-later) cho máy Sharp R7 (màn hình 240 Hz, Adreno 730).

- APK mới nhất: **iDroid-0.11.0-r7.6.apk** — tải ở mục [Releases](../../releases/latest).
- SHA-256: xem file `iDroid-0.11.0-r7.6.apk.sha256`.
- Chỉ còn bản r7.6; các bản r7, r7.2, r7.3, r7.4, r7.5 đã bị xoá.

## Có gì mới trong bản r7.6

Đây là bản **đo trước, chỉnh sau** — thêm công cụ để trên máy Sharp R7 biết chính xác khung hình bị lệch ở đâu, và sửa một lỗi chọn tần số quét.

1. **Chẩn đoán khung hình** (*Cài đặt → Hiển thị và đồ hoạ → Tinh chỉnh độ mượt*): bật **Ghi dấu thời gian khung hình** rồi khởi động lại iOS để bật `--trace-frames` có sẵn của gpu-host (mặc định tắt, không tốn gì khi tắt). Sau khi dùng khoảng 30 giây, mở phần **Chẩn đoán khung hình** để xem:
   - iOS đưa khung ra cách nhau bao lâu (p50 / p90 / cao nhất) và bao nhiêu phần trăm khung đến muộn — phần này do iOS / CPU quyết định;
   - gpu-host xử lý một khung mất bao lâu và bao nhiêu phần trăm vượt ngân sách 12,5 ms;
   - ba chặng thời gian: trước khi trình bày · chờ khung vẽ xong · trả lời iOS;
   - danh sách tần số quét màn hình Android đang có.
   Dùng xong nhớ tắt ghi vì `gpu-host.log` sẽ to nhanh. Tóm tắt này cũng nằm trong **Chia sẻ nhật ký**.
2. **Chọn đúng mode 60 Hz**: trước đây PanelView chọn mode "chậm nhất còn đủ nhanh", nên khi màn chỉ có 60/120/240 Hz và cần 60 Hz vẫn có thể rơi vào mode khác; giờ chọn mode có tần số **gần nhất** với tần số muốn (bằng nhau thì lấy cao hơn — ví dụ muốn 90 Hz sẽ lấy 120 Hz thay vì 60 Hz).
3. **Toàn bộ nội dung r7.5 được giữ nguyên**: kích thước iOS mặc định 360 pt @ 2× (720×1560), tần số quét mặc định 60 Hz, Turnip GPU Mode "Bật UBWC + Flag Hint", "Giảm trong suốt", Direct display link, Android frame hints (ADPF), nhịp khung hình.

### Đang có trong r7.5 (mô tả gốc)

Toàn bộ thư viện native/asset lấy nguyên byte-for-byte từ APK chính thức v0.11.0; chỉ phần Java và tài nguyên chuỗi được sửa/thêm.

**Nguyên nhân nóng máy / quá tải CPU / rớt FPS:** mặc định cũ vẽ iOS ở 390 pt @ 3× (1170×2538 ≈ 3 triệu pixel) và cho chạy tới 120 Hz → ~356 triệu pixel/giây, cộng thêm CPU phải dịch lệnh Vulkan cho Adreno 730 qua Turnip mỗi khung hình. Chip chạm ngưỡng nhiệt rồi tự hạ xung nên FPS giật không đều.

Bản r7.5 hạ tải mặc định (vẫn đổi lại được trong **Cài đặt → Hiển thị và đồ hoạ**):

1. **Kích thước kết xuất iOS mặc định = 360 pt @ 2× → 720×1560** (≈1,1 triệu pixel, chỉ còn ~37% số pixel so với mặc định cũ). Nếu bạn đã tự chọn giá trị khác thì giá trị đã lưu vẫn được giữ.
2. **Tần số quét mặc định = 60 Hz** thay cho Auto (tối đa 120 Hz) → số khung hình mỗi giây giảm một nửa. Vẫn chọn được Auto / 120 Hz / 90 Hz / 60 Hz / 30 Hz. Bỏ xử lý khoá cũ `cap-60hz` (giờ 60 Hz đã là mặc định).
3. Tổng lượng pixel phải vẽ và truyền mỗi giây giảm khoảng **5 lần** so với r7.4, CPU cũng nhẹ đi theo.
4. **Giữ nguyên các tinh chỉnh của r7.4**: Turnip GPU Mode mặc định "Bật UBWC + Flag Hint" (nếu hình bị chấm đen/lỗi: chọn "An toàn (Tắt UBWC)" rồi khởi động lại), iOS "Giảm trong suốt" bật sẵn, Direct display link bật sẵn, Android frame hints (ADPF), nhịp khung hình, nhóm "Tinh chỉnh độ mượt".

## Cài đặt

1. **Gỡ bản iDroid đang cài trước** (khoá ký của bản này là khoá tự tạo, tên `iDroid R7 community build`, khác khoá chính thức nên không cài đè được). Dữ liệu ứng dụng và bước chuẩn bị firmware vào màn sẽ chạy lại.
2. Cài `iDroid-0.11.0-r7.6.apk` (cho phép cài từ nguồn không xác định nếu được hỏi).
3. Mở app → **Cài đặt → Hiển thị và đồ hoạ** để đổi tần số quét / kích thước hiển thị / tinh chỉnh độ mượt.

> Nếu chỉ cài đè (không gỡ) thì các mục đã từng lưu từ r7.4/r7.5 vẫn thắng mặc định: hãy vào Cài đặt chọn Tần số quét = 60 Hz và Chất lượng kết xuất = 2×.

## Đo để biết vì sao FPS giật

1. Khởi động iDroid một lần cho iOS lên hình.
2. **Cài đặt → Hiển thị và đồ hoạ → Tinh chỉnh độ mượt** → bật **Ghi dấu thời gian khung hình** → khởi động lại iOS.
3. Vuốt qua lại, mở app vài phút cho đến lúc thấy giật.
4. Mở **Chẩn đoán khung hình** → chụp lại màn hình hoặc gửi qua **Chia sẻ nhật ký**.

Cách đọc nhanh:

- **Cách nhau giữa 2 khung** lệch nhiều và nhiều khung "Đến muộn" → iOS hoặc CPU đang không kịp sinh khung (giảm tải: 320 pt, 30 Hz, bật Giảm trong suốt, tránh vừa sạc vừa dùng).
- **gpu-host xử lý 1 khung** vượt 12,5 ms nhiều → ách ở đường trình bày (thử đổi "Nhịp khung hình" sang Pha thích ứng / Không giới nhịp, thử tắt Gợi ý khung hình Android).
- Xem **Màn hình Android** có đúng đang ở mode 60 Hz không; nếu máy đang là 120/240 Hz thì bật tần số quét 60 Hz trong Cài đặt để ép màn về mode 60 Hz.

## Ghi chú

- **Chưa được kiểm thử trên thiết bị Sharp R7 thật** (chỉ kiểm tra tĩnh: chữ ký APK v2/v3, zipalign, badging, đối chiếu thư viện/tài nguyên với bản chính thức, kiểm tra bytecode trong dex; phần phân tích khung hình FrameLog đã chạy thử với dữ liệu mẫu ngoài máy). Nếu còn lỗi, hãy gửi logcat hoặc "Báo cáo lỗi" trong app.
- Nếu vẫn nóng/rớt FPS: thử **Kích thước hiển thị 320 pt**, **Tần số quét 30 Hz**, tránh vừa sạc vừa dùng; bật tiết kiệm pin của Android cũng ép trần 60 Hz.
- Patch `sharp-r7-smooth-tune.patch` chứa toàn bộ thay đổi so với v0.11.0 (23 tệp, +478/−38 dòng).
- Nội dung repo và bản phát hành được tạo bởi AI agent Lemon Code thay mặt hanhatban2004.
