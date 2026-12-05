# Báo cáo Chẩn đoán & Cấu hình Môi trường LocoBike (`com.loco.bike`)

- **Thiết bị**: POCO F5 Pro (`mondrian_global` / `23013PC75G`, Android 15 / SDK 35, Serial `<device_serial>`)
- **Môi trường hệ thống**: KernelSU Next (`33239`), SUSFS (`v2.2.0`), Zygisk Next (`1.5.2`), LSPosed (`v2.2.1`), AlwaysStrong (`v1.0.4`), HideDevMode (`v1.1.0`), HMA-OSS (`com.tsng.hidemyapplist`)
- **Ứng dụng mục tiêu**: `com.loco.bike` (`v3.4.11`, `versionCode 2026112705`, vùng cấu hình `VN`)

---

## 1. Kết luận xác minh trực tiếp từ log `LocoBikeHook` (`16:46:58`, `+84` + `9xxxxxxxx`)

Dữ liệu bắt trực tiếp từ `LocoBikeHook` bên trong tiến trình `com.loco.bike` xác nhận toàn bộ chuỗi lỗi như sau:

1. **Số điện thoại gửi đi hoàn toàn đúng định dạng**:
   - `LoginRepository: Sending VN OTP via SMS to 849xxxxxxxx`
   - `HTTP REQ POST https://api.locoglobal.vn/share/api_and/sendsmshzqmtnfbxkrljpcy | AppCheckToken=NULL | AppVersion=3.4.11 | Accept-Language=vi-VN | BODY=phone=849xxxxxxxx&call=0`
2. **Điểm chặn duy nhất nằm ở bước chứng thực máy chủ Firebase App Check (`HTTP 403`)**:
   - `Timber.w: LoginRepository: App Check token unavailable | EX=FirebaseException: Error returned from API. code: 403 body: App attestation failed.`
   - Do thiết bị hiện chỉ đạt `MEETS_BASIC_INTEGRITY` (thiếu `MEETS_DEVICE_INTEGRITY`), máy chủ **Firebase App Check** từ chối cấp JWT token (`403 App attestation failed`), nên app buộc phải gửi `AppCheckToken=NULL`.
   - Máy chủ `api.locoglobal.vn` kiểm tra chữ ký JWT của header `AppCheckToken` ở phía server — khi thiếu hoặc sai chữ ký, server trả về thông báo đánh lừa:
     `{"status":0,"msg":"phone number error!","curtime":1796464019,"method":"sendsms","data":null}`
3. **Kết luận kỹ thuật về Hook phía client**:
   - Không thể dùng Xposed/LSPosed hook phía client để tạo giả `AppCheckToken`, vì `api.locoglobal.vn` xác minh chữ ký JWT bằng khóa công khai của Google Firebase ở phía server.
   - Cách duy nhất để nhận được `AppCheckToken` hợp lệ là thiết bị phải đạt tối thiểu **`MEETS_DEVICE_INTEGRITY`** (cần một tệp `keybox.xml` phần cứng chưa bị Google hạ cấp).

---

## 2. Các hạng mục hệ thống đã chuẩn hóa trên thiết bị (`<device_serial>`)

1. **KernelSU Next (`/data/adb/ksu/.feature_config`)**:
   - Đã bật và lưu bền vững `kernel_umount (ID=1) = 1` và `selinux_hide (ID=4) = 1` (đã kiểm chứng giữ nguyên qua khởi động lại).
2. **SUSFS4KSU (`/data/adb/susfs4ksu/`)**:
   - Đặt `auto_try_umount=1`, chuẩn hóa `vbmeta_size=131072` trong `config.sh`, làm sạch `sus_maps.txt`.
3. **Đồng bộ cấu hình PIF & Danh sách mục tiêu (`/data/adb/tricky_store/`)**:
   - Cập nhật `pif_native_fetch.sh` tự động loại trừ `tokay`, đặt `verboseLogs=0`, đồng bộ 100% cả 5 tệp PIF (`Pixel 11 Pro / grizzly_beta`, `ZP11.261016.008`, `SECURITY_PATCH=2026-11-05`, SHA-256 `0db7de2f64305e3c438c70921ec5b923f9bcd48c8e9f85672631660d7d3267c8`).
   - Đã thêm `com.loco.bike` vào `app_keybox.map` và `target.txt`, khởi động lại sạch `TEESimulator`.

---

## 3. Module LSPosed `LocoBike Hook` (`LocoBikeHook.apk`) đã biên dịch & cài lên thiết bị

- **Mã nguồn**: `LocoBikeHookAndroid/app/src/main/java/com/heavietnam/locobikehook/LocoBikeHook.java`
- **APK đã ký & cài lên máy (`<device_serial>`)**: `LocoBikeHook.apk` (`com.heavietnam.locobikehook` v1.0.0, phạm vi mặc định `com.loco.bike`)
- **Chức năng Hook**:
  1. Bắt toàn bộ log nội bộ `timber.log.Timber$Forest` (`d/i/w/e`) trong `com.loco.bike` chuyển ra `logcat -s LocoBikeHook` và log LSPosed.
  2. Chuẩn hóa tự động số điện thoại tại `LoginRepository.setPhoneNumber` và `VnLoginOtpRemoteDataSource.sendOtp` (loại bỏ số `0` đầu / tránh ghép thành `840...`).
  3. Gắn `OkHttp3` interceptor ghi rõ URL, độ dài header `AppCheckToken`, `AppVersion`, nội dung form body (`phone=...`) và nguyên văn JSON phản hồi từ `api.locoglobal.vn` / `api.locolla.com`.
- **Thao tác kích hoạt trên máy**:
  1. Mở khóa màn hình $\rightarrow$ mở **LSPosed Manager** $\rightarrow$ mục **Modules** $\rightarrow$ bật **LocoBike Hook** (phạm vi `com.loco.bike` đã khai báo sẵn trong `xposed_scope`).
  2. Buộc dừng (`Force Stop`) và mở lại **LocoBike**, nhập số điện thoại bấm gửi OTP để xem chính xác toàn bộ gói gửi & phản hồi trên `adb logcat -s LocoBikeHook`.

---

## 4. Kết quả cuối cùng — Đã vượt qua hoàn toàn (`status: 1, msg: "ok"`)

1. **Nâng cấp `AlwaysStrong [Inject] v1.0.6` (`ksud module install` + reboot + `action.sh`)**:
   - Play Integrity API Checker đạt đủ **3 xanh** (`BASIC` + `DEVICE` + `STRONG`).
   - Lần bấm đầu tiên lúc `16:53:47` ngay sau khi khởi động lại chỉ bị quá thời gian chờ 6 giây (`App Check token unavailable or timed out`) do dịch vụ Play Integrity đang khởi tạo nguội (cold start).
2. **Xác minh gửi OTP thành công từ log `LocoBikeHook` (`16:55:22` – `16:55:26`)**:
   - `LoginRepository.fetchAppCheckToken returned len=942 prefix=eyJraWQiOiJBNzFL...`
   - `HTTP REQ POST https://api.locoglobal.vn/share/api_and/sendsmshzqmtnfbxkrljpcy | AppCheckToken=len=942 | AppVersion=3.4.11 | BODY=phone=849xxxxxxxx&call=1`
   - `HTTP RESP 200 | BODY={"status":1,"msg":"ok","method":"sendsms","data":{"sms":"ok","order_id":"1046348"}}`
   - `PhoneFragment: Navigating to OTP` — ứng dụng đã chuyển sang màn hình nhập mã OTP thành công.
