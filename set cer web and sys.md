tóm tắt là cài android 15 , sau đó tiếp tục cài ứng dụng để ko lỗi ca ->  sau đó thiết lập ca user và sys . sau đó proxy burp và hoàn thành .



# MuMu Android 15 – Burp Suite CA & MobSF Setup

**Ngày thiết lập:** 21/12/2026

## 1. Thông tin môi trường

| Thành phần | Giá trị |
|---|---|
| Emulator | MuMu Player |
| Android | Android 15 |
| Instance | `Android Device-1` |
| VM Index | `1` |
| Device Model | `SM_A156E` |
| Product | `a15x` |
| ADB Endpoint | `127.0.0.1:16416` |
| Burp CA | `D:\delete\cacert.der` |
| KernelSU Module | `AlwaysTrustUserCerts_v1.3.zip` |
| KernelSU Module ID | `trustusercerts` |
| Burp Proxy IP | `192.168.105.120` |
| Burp Proxy Port | `8089` |
| MobSF Dynamic Proxy | `127.0.0.1:1337` (cần xác nhận kết nối) |

### Đường dẫn công cụ

```powershell
$CLI = "C:\Program Files\Netease\MuMuPlayer\nx_main\mumu-cli.exe"
$ADB = "C:\Program Files\Netease\MuMuPlayer\nx_main\adb.exe"
$DEVICE = "127.0.0.1:16416"
```

**Lưu ý:** Sử dụng instance index `1`. Instance index `0` trước đây gặp lỗi ADB offline.

---

## 2. Khởi động và kết nối ADB

Kết nối MuMu:

```powershell
& $CLI adb --vmindex 1 --cmd "connect"
```

Kiểm tra Android đã khởi động:

```powershell
& $CLI adb --vmindex 1 --cmd "shell getprop sys.boot_completed"
```

Kết quả mong đợi:

```text
1
```

Kiểm tra thiết bị:

```powershell
& $ADB devices -l
```

Kết quả:

```text
127.0.0.1:16416 device product:a15x model:SM_A156E device:a15x
```

### Bật ADB Root

```powershell
& $CLI adb --vmindex 1 --cmd "root"
```

Kiểm tra:

```powershell
& $ADB -s $DEVICE shell id
```

Kết quả mong đợi:

```text
uid=0(root)
context=u:r:su:s0
```

---

## 3. Chép Burp CA và KernelSU Module

File trên Windows:

```text
D:\delete\cacert.der
D:\delete\AlwaysTrustUserCerts_v1.3.zip
```

Chép vào MuMu:

```powershell
& $ADB -s $DEVICE push "D:\delete\cacert.der" "/sdcard/Download/cacert.der"

& $ADB -s $DEVICE push "D:\delete\AlwaysTrustUserCerts_v1.3.zip" "/sdcard/Download/AlwaysTrustUserCerts_v1.3.zip"
```

Nếu Android không nhận file `.der`, tạo bản `.cer`:

```powershell
& $ADB -s $DEVICE shell cp /sdcard/Download/cacert.der /sdcard/Download/cacert.cer
```

---

## 4. Cài Burp CA – User Certificate

Trên MuMu:

1. Mở Settings.
2. Chọn Security & privacy.
3. Chọn More security settings.
4. Chọn Encryption & credentials.
5. Chọn Install a certificate.
6. Chọn CA certificate.
7. Chọn `cacert.der` hoặc `cacert.cer`.
8. Xác nhận cài đặt.

### Kiểm tra User CA

```powershell
& $ADB -s $DEVICE shell ls -l /data/misc/user/0/cacerts-added/
```

Kết quả đã xác nhận:

```text
9a5ba575.0
```

Đây là Burp CA đã được cài vào User certificate store.

---

## 5. Cài Burp CA – System Certificate bằng KernelSU

### 5.1. Mở KernelSU Manager

Ứng dụng đã cài:

```text
package:me.weishu.kernelsu
```

Mở từ App Drawer trên MuMu, tìm ứng dụng KernelSU.

### 5.2. Cài module

1. Mở KernelSU Manager.
2. Chọn Modules.
3. Nhấn dấu `+`.
4. Chọn Install from storage.
5. Chọn `AlwaysTrustUserCerts_v1.3.zip`.
6. Chờ cài đặt hoàn tất.
7. Khởi động lại MuMu.

**Module ID:**

```text
trustusercerts
```

### 5.3. Kiểm tra module

Sau khi khởi động lại, kết nối ADB và bật root:

```powershell
& $CLI adb --vmindex 1 --cmd "connect"
& $CLI adb --vmindex 1 --cmd "root"
```

Kiểm tra thư mục module:

```powershell
& $ADB -s $DEVICE shell ls -la /data/adb/modules/trustusercerts
```

Kiểm tra log:

```powershell
& $ADB -s $DEVICE shell cat /data/adb/modules/trustusercerts/log.txt
```

Log đã xác nhận module hoạt động:

```text
Grabbing user certs
Grabbing user cert: 9a5ba575.0
Grabbing /system certs
Grabbing apex certs
Finished injecting certs
Injecting into zygote
```

---

## 6. Cấu hình Proxy Burp Suite trên Windows

### Thông tin Proxy

```text
Host: 192.168.105.120
Port: 8089
```

Trong Burp Suite:

1. Mở Proxy → Proxy settings.
2. Kiểm tra Proxy Listener.
3. Đảm bảo listener đang hoạt động ở cổng `8089`.
4. Bind đến interface có thể truy cập từ MuMu, ví dụ All interfaces.
5. Cho phép kết nối qua Windows Firewall nếu cần.

### Bật Proxy trên MuMu

```powershell
& $ADB -s $DEVICE shell settings put global http_proxy 192.168.105.120:8089
```

Kiểm tra:

```powershell
& $ADB -s $DEVICE shell settings get global http_proxy
```

Kết quả:

```text
192.168.105.120:8089
```

---

## 7. Chuyển Proxy sang MobSF Dynamic Analyzer

Lệnh đã sử dụng:

```powershell
& $ADB -s $DEVICE shell settings put global http_proxy 127.0.0.1:1337
```

Kiểm tra:

```powershell
& $ADB -s $DEVICE shell settings get global http_proxy
```

**Lưu ý:** `127.0.0.1:1337` chỉ hoạt động khi MobSF Dynamic đã thiết lập đường kết nối proxy/reverse tương ứng trên emulator. Không mặc định địa chỉ localhost của Android là localhost của Docker.

---

## 8. Tắt Proxy

Khi không cần sử dụng proxy:

```powershell
& $ADB -s $DEVICE shell settings put global http_proxy :0
```

Kiểm tra:

```powershell
& $ADB -s $DEVICE shell settings get global http_proxy
```

---

## 9. Các lệnh kiểm tra nhanh

### Kiểm tra ADB

```powershell
& $ADB devices -l
```

### Kiểm tra Root

```powershell
& $ADB -s $DEVICE shell id
```

### Kiểm tra User CA

```powershell
& $ADB -s $DEVICE shell ls -l /data/misc/user/0/cacerts-added/
```

### Kiểm tra KernelSU Module

```powershell
& $ADB -s $DEVICE shell ls -la /data/adb/modules/trustusercerts
```

### Kiểm tra log System CA

```powershell
& $ADB -s $DEVICE shell cat /data/adb/modules/trustusercerts/log.txt
```

### Kiểm tra Proxy hiện tại

```powershell
& $ADB -s $DEVICE shell settings get global http_proxy
```

---

## 10. Bảng chuyển đổi Proxy

| Mục đích | Lệnh |
|---|---|
| Burp Windows | `settings put global http_proxy 192.168.105.120:8089` |
| MobSF Dynamic | `settings put global http_proxy 127.0.0.1:1337` (khi đã xác nhận đường kết nối) |
| Tắt Proxy | `settings put global http_proxy :0` |

## 11. Trạng thái đã xác nhận ngày 21/12/2026

- [x] MuMu Android 15 instance index 1 hoạt động.
- [x] ADB kết nối thành công qua `127.0.0.1:16416`.
- [x] ADB Root hoạt động.
- [x] Burp CA đã cài vào User certificate store.
- [x] KernelSU Manager đã được cài.
- [x] Module `trustusercerts` đã được cài.
- [x] Log xác nhận module lấy User CA và inject vào zygote.
- [ ] Kiểm tra System CA thực tế trong ứng dụng.
- [ ] Kiểm tra HTTPS interception qua Burp.
- [ ] Xác nhận đường proxy MobSF Dynamic `127.0.0.1:1337`.

**Lưu ý cuối:** System CA không tự động vượt qua Certificate Pinning. Nếu ứng dụng có pinning, cần kiểm tra riêng cơ chế này.
