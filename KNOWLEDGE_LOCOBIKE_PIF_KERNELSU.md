# Knowledge Base — Chẩn đoán & Khắc phục Lỗi LocoBike / Play Integrity / KernelSU Next (Android 15)

> **Phạm vi**: Kiến thức thực chiến tổng hợp từ quá trình sửa lỗi hoàn chỉnh trên **POCO F5 Pro (`mondrian_global` / `23013PC75G`, Android 15 / SDK 35)** với ngăn xếp **KernelSU Next (`33239`) + SUSFS (`v2.2.0`) + Zygisk Next (`1.5.2`) + LSPosed (`v2.2.1`) + AlwaysStrong (`v1.0.6`) + HideDevMode + HMA-OSS**.

---

## 1. Kiến trúc xác thực của LocoBike (`com.loco.bike` v3.4.11)

Khi người dùng bấm gửi OTP (`Nhận mã qua SMS` / `Zalo` / `Cuộc gọi`) tại `PhoneVerifyActivity`:

1. **Ghép số điện thoại (`PhoneFragment` $\rightarrow$ `LoginRepository`)**:
   - `PhoneFragment.getSanitizedPhone()` chỉ lọc ký tự số (`[^0-9]`) và **không tự cắt số `0` ở đầu**.
   - `LoginViewModel` dùng Google `libphonenumber` (`PhoneNumberUtil.parse(phone, "VN")`) nên cả `09xxxxxxxx` (10 số) và `9xxxxxxxx` (9 số) đều được cho phép bấm nút.
   - `LoginRepository.sendVnOtp()` ghép trực tiếp `countryCode.removePrefix("+") + _phoneNumber`. Nếu giữ số `0` đầu sẽ gửi thành `8409xxxxxxxx` (12 số, sai chuẩn E.164). **Chuẩn đúng với `+84` là bỏ số `0` đầu (nhập 9 số, ví dụ `9xxxxxxxx` $\rightarrow$ `849xxxxxxxx`).**
2. **Xác thực Firebase App Check (`LoginRepository.fetchAppCheckToken`)**:
   - App gọi `FirebaseAppCheck.getInstance().getLimitedUseAppCheckToken()` sử dụng `PlayIntegrityAppCheckProviderFactory`.
   - Hàm bọc trong `withTimeoutOrNull(APP_CHECK_TIMEOUT_MS)` (**giới hạn đúng 6 giây**).
   - Nếu Play Integrity thất bại (`403 App attestation failed`) **HOẶC** bị quá 6 giây (`App Check token unavailable or timed out`), app không báo lỗi rõ ràng mà âm thầm gửi `@Header("AppCheckToken")` rỗng (`NULL`).
3. **Phản hồi từ máy chủ (`https://api.locoglobal.vn/share/api_and/sendsmshzqmtnfbxkrljpcy`)**:
   - Máy chủ kiểm tra chữ ký JWT của `AppCheckToken` bằng khóa công khai Google Firebase ở phía server.
   - Khi thiếu `AppCheckToken` hoặc token không hợp lệ, máy chủ **luôn trả thông báo đánh lừa**:
     `{"status":0,"msg":"phone number error!","method":"sendsms","data":null}`
   - Khi `AppCheckToken` hợp lệ (`len ~942`, định dạng JWT `eyJ...`), máy chủ trả:
     `{"status":1,"msg":"ok","method":"sendsms","data":{"sms":"ok","order_id":"..."}}` và chuyển sang màn hình nhập OTP.

---

## 2. Nguyên nhân gốc & Bài học về 3 xanh Play Integrity trên Android 15

1. **Phiên bản module & cấu trúc chứng thực (`AlwaysStrong v1.0.4` $\rightarrow$ `v1.0.6`)**:
   - Bản cũ `v1.0.4` dùng bộ `TEESimulator` / `classes.dex` và script cũ chỉ đạt `MEETS_BASIC_INTEGRITY` (`DEVICE = Fail`, `STRONG = Fail`) trên Android 15 (SDK 35), khiến Firebase App Check trả `HTTP 403: App attestation failed`.
   - Khi nâng cấp lên **`AlwaysStrong [Inject] v1.0.6`** (`ksud module install` $\rightarrow$ `reboot` $\rightarrow$ chạy `action.sh`), Play Integrity API Checker đạt đủ **3 xanh (`BASIC` + `DEVICE` + `STRONG`)**.
2. **Lưu ý lỗi Timeout 6 giây ngay sau khi Reboot (Cold Start)**:
   - Ngay cả khi đã đạt **3 xanh**, lần bấm gửi OTP đầu tiên ngay sau khi khởi động lại máy vẫn có thể bị trả `"phone number error!"`.
   - **Lý do**: Lần gọi đầu tiên sau boot khiến `com.android.vending` (`IntegrityService`) + `TEESimulator` + Firebase App Check khởi tạo nguội mất > 6 giây, vượt quá `APP_CHECK_TIMEOUT_MS` của LocoBike.
   - **Cách xử lý**: Chỉ cần bấm gửi lại lần thứ 2 (hoặc mở Play Integrity Checker chạy trước 1 lần để làm ấm dịch vụ), token sẽ trả về trong ~1.2 giây và qua ngay lập tức.
3. **Không thể giả lập `AppCheckToken` bằng Hook phía client**:
   - Vì `api.locoglobal.vn` xác minh chữ ký JWT của Firebase ở phía máy chủ, Xposed/LSPosed hook **không thể** tạo token giả. Vai trò đúng của Hook là **chẩn đoán log/HTTP ẩn** và **chuẩn hóa số điện thoại**.

---

## 3. Checklist chuẩn hóa KernelSU Next & SUSFS4KSU

Các điểm cấu hình bắt buộc phải kiểm tra khi Play Integrity hoặc app báo lỗi môi trường:

| Thành phần | Kiểm tra / Tệp cấu hình | Giá trị chuẩn | Lệnh áp dụng & lưu bền vững |
| :--- | :--- | :--- | :--- |
| **KernelSU Next** | `ksud feature list` | `su_compat=1`, `kernel_umount=1`, `selinux_hide=1` | `/data/adb/ksu/bin/ksud feature set 1 1 && /data/adb/ksu/bin/ksud feature set 4 1 && /data/adb/ksu/bin/ksud feature save` |
| **SUSFS4KSU Config** | `/data/adb/susfs4ksu/config.sh` | `auto_try_umount=1`, `vbmeta_size` khớp phân vùng thật (`131072`) | Sửa `config.sh` và kiểm tra log `/data/adb/ksu/susfs4ksu/logs/susfs1.log` không còn lỗi `ret: -2` |
| **SUSFS Maps** | `/data/adb/susfs4ksu/sus_maps.txt` | Chỉ giữ đường dẫn `.so` thực tế tồn tại (ví dụ `libzygisk.so`) | Xóa các dòng không tồn tại (`zygisk-ptrace64/32`) |
| **AlwaysStrong Target** | `/data/adb/tricky_store/target.txt` | Có `com.android.vending!`, `com.google.android.gms!`, `com.google.android.gsf!`, `com.loco.bike!` | Chạy `sh /data/adb/modules/tricky_store/action.sh` sau khi nâng cấp / reboot |
| **HMA-OSS** | `com.tsng.hidemyapplist` | Thêm app mục tiêu (`com.loco.bike`) vào mẫu `hide root` | Đảm bảo không ẩn nhầm Play Store / GMS khỏi hệ thống |

---

## 4. Quy trình cài đặt & cập nhật AlwaysStrong qua ADB

```bash
# 1. Đẩy file module lên máy và cài bằng KernelSU CLI
adb push AlwaysStrong-v1.0.6-inject.zip /data/local/tmp/
adb shell "su -c '/data/adb/ksu/bin/ksud module install /data/local/tmp/AlwaysStrong-v1.0.6-inject.zip && rm -f /data/local/tmp/AlwaysStrong-v1.0.6-inject.zip'"

# 2. Khởi động lại máy để nạp libTEESimulator.so và classes.dex mới
adb reboot

# 3. Sau khi máy lên hoàn chỉnh, chạy Action để cập nhật target + fingerprint + keybox
adb shell "su -c 'sh /data/adb/modules/tricky_store/action.sh'"

# 4. Kiểm tra trạng thái hoạt động
adb shell "su -c 'pidof TEESimulator && grep -E \"loco|vending|gms\" /data/adb/tricky_store/target.txt'"
```

---

## 5. Kỹ thuật chẩn đoán ứng dụng Release bằng LSPosed (`LocoBikeHook`)

Các bản phát hành (release) thường xóa `Timber.DebugTree` và tắt log OkHttp, khiến `logcat` hoàn toàn im lặng khi có lỗi. Giải pháp đã xây dựng trong `LocoBikeHookAndroid/`:

1. **Hook `timber.log.Timber$Forest` (`d`, `i`, `w`, `e`)**: Chuyển toàn bộ log nội bộ của app sang `XposedBridge.log` và `Log.i("LocoBikeHook", ...)`.
2. **Hook `okhttp3.OkHttpClient$Builder.build()`**: Chèn `Proxy.newProxyInstance` cài đặt `okhttp3.Interceptor` dùng Java Reflection (không phụ thuộc `XposedHelpers.callMethod`) để ghi nguyên văn:
   - `HTTP REQ`: URL, độ dài header `AppCheckToken`, `AppVersion`, và form body (`phone=...&call=...`).
   - `HTTP RESP`: HTTP code và nội dung JSON trả về qua `response.peekBody(4096L)`.
3. **Hook `LoginRepository.setPhoneNumber` & `VnLoginOtpRemoteDataSource.sendOtp`**: Tự động cắt số `0` đầu cho số Việt Nam (`0xxxxxxxxx` $\rightarrow$ `xxxxxxxxx`, `840xxxxxxxxx` $\rightarrow$ `84xxxxxxxxx`).
4. **Lệnh đọc log thực tế trên máy dùng LSPosed**:
   ```bash
   adb shell "su -c 'tail -n 60 \$(ls -t /data/adb/lspd/log/modules_*.log | head -n 1)'"
   ```

---

## 6. Bảng tra cứu nhanh lỗi thường gặp (Troubleshooting)

| Hiện tượng gặp phải | Dấu hiệu trong log `LocoBikeHook` | Nguyên nhân gốc | Cách khắc phục ngay |
| :--- | :--- | :--- | :--- |
| Báo `"phone number error!"` sau ~1 giây | `EX=FirebaseException: code: 403 body: App attestation failed` + `AppCheckToken=NULL` | Play Integrity chưa đạt `DEVICE` (chỉ có `BASIC`) | Cập nhật `AlwaysStrong` bản mới (`v1.0.6`), reboot, chạy `action.sh`, kiểm tra đạt 3 xanh |
| Báo `"phone number error!"` sau đúng ~6 giây dù đã 3 xanh | `App Check token unavailable or timed out` + `AppCheckToken=NULL` | Lần đầu sau reboot dịch vụ Play Integrity phản hồi chậm quá 6s | Bấm gửi OTP lại lần thứ 2 (lần 2 chỉ mất ~1.2s, trả `AppCheckToken len=942`) |
| Báo `"phone number error!"` dù có `AppCheckToken=len=942` | `BODY=phone=840xxxxxxxxx` | Nhập dư số `0` đầu sau mã vùng `+84` | Nhập 9 chữ số bỏ số `0` đầu (hoặc bật `LocoBikeHook` để tự chuẩn hóa) |
| Play Integrity đột ngột tụt `STRONG` | `pif.prop` chọn trúng `Pixel 9 (tokay)` hoặc lệch giữa các file PIF | Thiết bị `tokay` bị Google hạn chế `STRONG` | Chạy lại `action.sh` để xoay sang fingerprint khác (ví dụ `Pixel 6a / bluejay_beta`) |
