# Quy trình kiểm tra & bypass SSL Pinning cho app Flutter (Android)

> Chỉ áp dụng cho app bạn được phép kiểm thử (của bạn hoặc có ủy quyền pentest).
> Áp dụng cho app **Flutter** (có `libflutter.so`). App Java/Kotlin thuần cần script Frida khác.

## Yêu cầu chuẩn bị

- Thiết bị/emulator Android đã **root**
- `adb` đã cài và nhận thiết bị (`adb devices`)
- `frida-server` đã có sẵn trên thiết bị (ví dụ `/data/local/tmp/frida-server`), version khớp với `frida` client trên máy tính (`pip show frida`)
- `frida-tools` đã cài trên máy tính: `pip install frida-tools`
- Burp Suite (hoặc proxy tương tự) đã cài trên máy tính
- Script `disable-flutter-tls.js` (NVISOsecurity) đã lưu sẵn, ví dụ tại `D:\delete\disable-flutter-tls.js`
- `openssl` (dùng Git Bash hoặc WSL để chạy lệnh `openssl`)

**Dùng PowerShell cho toàn bộ các lệnh `adb`/`frida`** để tránh lỗi path-conversion của Git Bash (MINGW64 tự dịch `/data/...` thành đường dẫn Windows gây lỗi). Chỉ dùng Git Bash/WSL riêng cho bước cần `openssl`.

---

## Bước 1 — Khởi động thiết bị và cấp quyền root cho adb

```powershell
adb devices
adb root
```

Thiết bị phải ở trạng thái `device`. `adb root` cần chạy thành công (hoặc báo "already running as root").

---

## Bước 2 — Cài app lên thiết bị

```powershell
adb install app-moi.apk
```

Nếu là split APK (nhiều file `base.apk` + `split_config...apk`):

```powershell
adb install-multiple base.apk split_config.arm64_v8a.apk split_config.xxhdpi.apk
```

---

## Bước 3 — Xuất và cài chứng chỉ Burp CA vào thiết bị

### 3a. Xuất chứng chỉ từ Burp Suite
Proxy → Proxy Settings → Import/export CA certificate → Export → **Certificate in DER format** → lưu thành `burp-cert.der`.

### 3b. Đẩy file lên thiết bị
```powershell
adb push burp-cert.der /data/local/tmp/cert-der.crt
```

### 3c. Tính hash tên file theo chuẩn Android (dùng Git Bash/WSL vì cần openssl)
```bash
openssl x509 -inform DER -subject_hash_old -in cert-der.crt -noout
```
Kết quả là 8 ký tự hex, ví dụ `9a5ba575`.

### 3d. Cài vào system trust store
(bắt buộc vì Android 7+ không tin user-installed cert cho traffic của app)

```powershell
adb shell "mount -o rw,remount /system"
adb push burp-cert.der /sdcard/9a5ba575.0
adb shell "cp /sdcard/9a5ba575.0 /system/etc/security/cacerts/"
adb shell "chmod 644 /system/etc/security/cacerts/9a5ba575.0"
```
(thay `9a5ba575` bằng hash thật ở bước 3c)

### 3e. Kiểm tra đã cài đúng chưa
```powershell
adb shell "ls /system/etc/security/cacerts/" | findstr 9a5ba575
```
Ra dòng `9a5ba575.0` là thành công.

---

## Bước 4 — Cấu hình proxy trên emulator

Settings → Wi-Fi → sửa mạng đang kết nối → Advanced → Proxy → Manual → nhập **IP máy host chạy Burp** (không phải `127.0.0.1`) và port (mặc định `8080`).

---

## Bước 5 — Khởi động frida-server trên thiết bị

Mở **một cửa sổ PowerShell riêng**, để nguyên chạy foreground (không thêm `&`):

```powershell
adb shell "/data/local/tmp/frida-server"
```

Nếu báo lỗi do tiến trình cũ còn chiếm socket, kill trước rồi chạy lại:

```powershell
adb shell "pkill -f frida-server"
adb shell "/data/local/tmp/frida-server"
```

---

## Bước 6 — Mở app và lấy PID

Mở app bằng tay trên thiết bị/emulator (chạm icon). Sau đó ở **cửa sổ PowerShell khác**:

```powershell
adb shell pm list packages | findstr <tên_gần_đúng_app>
frida-ps -U | findstr <tên_hiển_thị_app>
```

---

## Bước 7 — Attach Frida, nạp script bypass

```powershell
frida -U -p <PID> -l D:\delete\disable-flutter-tls.js
```

> **Ghi chú:** dùng `-p <PID>` để **attach** vào app đã mở sẵn, ổn định hơn `-f <package>` (spawn), vì spawn dễ bị treo ở `Spawning...` trên một số emulator.

Patch thành công khi console hiện:
```
[+] Flutter library located
[+] ssl_verify_peer_cert found at location: ...
[+] ssl_verify_peer_cert has been patched
```

---

## Bước 8 — Quan sát traffic trong Burp

Thao tác các màn hình gọi API trong app, xem traffic HTTPS có hiện đầy đủ trong Burp không. Nếu có và app không bị lỗi/crash → xác nhận app **có SSL pinning** (đã bị bypass thành công).

---

## Ghi chú xử lý lỗi thường gặp

| Lỗi | Nguyên nhân / cách xử lý |
|---|---|
| `frida: inaccessible or not found` | Thiếu quyền thực thi hoặc gọi thiếu `./`: `chmod 755 frida-server && ./frida-server --version` |
| `unable to connect to remote frida-server: closed` | frida-server đã chết, khởi động lại (Bước 5) |
| `Spawning ...` treo mãi khi dùng `-f` | Dùng attach bằng PID (`-p`) thay vì spawn |
| `su: inaccessible or not found` dù đã `adb root` | adbd đã chạy quyền root sẵn, bỏ hẳn `su -c '...'`, chạy lệnh trực tiếp |
| Lỗi path kiểu `C:/Program Files/Git/data/...` khi dùng `adb` trong Git Bash | Git Bash tự dịch path Unix; thêm `//` trước path hoặc đặt `MSYS_NO_PATHCONV=1` trước lệnh (chỉ áp dụng trong Git Bash, không dùng trong PowerShell) |
