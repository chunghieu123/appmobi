# Hướng dẫn trích xuất APK từ điện thoại thật và cài đặt vào LDPlayer 9 bằng ADB

Dưới đây là quy trình tổng hợp từ quá trình thực hiện thành công với hai ứng dụng **iGiaLai** và **Evernet**, sử dụng Windows PowerShell.

## 1. Chuẩn bị thiết bị

Cần có:

- Điện thoại Android đã cài ứng dụng cần kiểm thử.
- Máy tính đã cài ADB.
- LDPlayer 9 đã khởi động.
- Điện thoại kết nối với máy tính bằng USB.

Trên điện thoại:

1. Bật Developer options (Tùy chọn nhà phát triển).
2. Bật USB debugging (Gỡ lỗi USB).
3. Kết nối điện thoại với máy tính.
4. Chọn chế độ USB File Transfer nếu cần.

Kiểm tra thiết bị:

```powershell
adb devices
```

Kết quả thực tế:

```text
List of devices attached
yt5x5dbalfnfj7wg        device
emulator-5554           device
```

| Serial | Thiết bị |
|---|---|
| `yt5x5dbalfnfj7wg` | Điện thoại thật |
| `emulator-5554` | LDPlayer 9 |

**Lưu ý:** Luôn sử dụng `-s` để chỉ định đúng thiết bị, tránh thao tác nhầm giữa điện thoại thật và LDPlayer.

## 2. Tìm package name của ứng dụng

Liệt kê các ứng dụng bên thứ ba đã cài trên điện thoại:

```powershell
adb -s yt5x5dbalfnfj7wg shell pm list packages -3
```

Ví dụ kết quả:

```text
package:vn.gov.gialai.congdanso
package:com.inet.evernet
```

| Ứng dụng | Package name |
|---|---|
| iGiaLai | `vn.gov.gialai.congdanso` |
| Evernet | `com.inet.evernet` |

## 3. Xác định đường dẫn APK trên điện thoại

Sử dụng lệnh `pm path` để xác định vị trí các APK.

**iGiaLai:**

```powershell
adb -s yt5x5dbalfnfj7wg shell pm path vn.gov.gialai.congdanso
```

**Evernet:**

```powershell
adb -s yt5x5dbalfnfj7wg shell pm path com.inet.evernet
```

Kết quả trả về có dạng:

```text
package:/data/app/.../base.apk
package:/data/app/.../split_config.arm64_v8a.apk
package:/data/app/.../split_config.vi.apk
package:/data/app/.../split_config.xxhdpi.apk
```

**Giải thích:**

- `base.apk`: APK chính, chứa phần cốt lõi của ứng dụng.
- `split_config.arm64_v8a.apk`: Thành phần dành cho kiến trúc CPU ARM64.
- `split_config.vi.apk`: Thành phần ngôn ngữ tiếng Việt.
- `split_config.xxhdpi.apk`: Tài nguyên giao diện dành cho mật độ màn hình tương ứng.

Ứng dụng được cài theo dạng Split APK nên cần lấy đầy đủ các file được liệt kê, không chỉ lấy `base.apk`.

## 4. Tạo thư mục lưu APK trên máy tính

Chuyển đến thư mục:

```powershell
cd C:\Users\Acer
```

Tạo thư mục riêng cho từng ứng dụng:

```powershell
mkdir iGiaLai
mkdir Evernet
```

Cấu trúc thư mục sau khi hoàn thành:

```text
C:\Users\Acer
│
├── iGiaLai
│   ├── base.apk
│   ├── split_config.arm64_v8a.apk
│   ├── split_config.vi.apk
│   └── split_config.xxhdpi.apk
│
└── Evernet
    ├── base.apk
    ├── split_config.arm64_v8a.apk
    ├── split_config.vi.apk
    └── split_config.xxhdpi.apk
```

## 5. Trích xuất APK từ điện thoại về máy tính

Sử dụng `adb pull` để sao chép từng APK từ điện thoại thật về máy tính.

### 5.1. Trích xuất iGiaLai

```powershell
adb -s yt5x5dbalfnfj7wg pull "/data/app/~~DaVNJTlEG2BdSj1Niz6iHg==/vn.gov.gialai.congdanso-0PpcOKzWl7B9Xgw8ZQa8cA==/base.apk" ".\iGiaLai\base.apk"

adb -s yt5x5dbalfnfj7wg pull "/data/app/~~DaVNJTlEG2BdSj1Niz6iHg==/vn.gov.gialai.congdanso-0PpcOKzWl7B9Xgw8ZQa8cA==/split_config.arm64_v8a.apk" ".\iGiaLai\split_config.arm64_v8a.apk"

adb -s yt5x5dbalfnfj7wg pull "/data/app/~~DaVNJTlEG2BdSj1Niz6iHg==/vn.gov.gialai.congdanso-0PpcOKzWl7B9Xgw8ZQa8cA==/split_config.vi.apk" ".\iGiaLai\split_config.vi.apk"

adb -s yt5x5dbalfnfj7wg pull "/data/app/~~DaVNJTlEG2BdSj1Niz6iHg==/vn.gov.gialai.congdanso-0PpcOKzWl7B9Xgw8ZQa8cA==/split_config.xxhdpi.apk" ".\iGiaLai\split_config.xxhdpi.apk"
```

### 5.2. Trích xuất Evernet

```powershell
adb -s yt5x5dbalfnfj7wg pull "/data/app/~~F2laH1ahu3MRztkacw8RcQ==/com.inet.evernet--X_FSZOz6smnm9BWELNs7g==/base.apk" ".\Evernet\base.apk"

adb -s yt5x5dbalfnfj7wg pull "/data/app/~~F2laH1ahu3MRztkacw8RcQ==/com.inet.evernet--X_FSZOz6smnm9BWELNs7g==/split_config.arm64_v8a.apk" ".\Evernet\split_config.arm64_v8a.apk"

adb -s yt5x5dbalfnfj7wg pull "/data/app/~~F2laH1ahu3MRztkacw8RcQ==/com.inet.evernet--X_FSZOz6smnm9BWELNs7g==/split_config.vi.apk" ".\Evernet\split_config.vi.apk"

adb -s yt5x5dbalfnfj7wg pull "/data/app/~~F2laH1ahu3MRztkacw8RcQ==/com.inet.evernet--X_FSZOz6smnm9BWELNs7g==/split_config.xxhdpi.apk" ".\Evernet\split_config.xxhdpi.apk"
```

Kiểm tra các file đã được tải về:

```powershell
Get-ChildItem .\iGiaLai
Get-ChildItem .\Evernet
```

## 6. Cài đặt APK vào LDPlayer 9

Đây là bước đã gặp lỗi khi thực hiện lần đầu.

### 6.1. Nguyên nhân lỗi

Lệnh ban đầu:

```powershell
adb -s emulator-5554 install-multiple .\iGiaLai\*.apk
```

Trả về:

```text
adb.exe: failed to stat ".\iGiaLai\*.apk": No such file or directory
```

Nguyên nhân: PowerShell không tự mở rộng ký tự `*.apk` thành danh sách đường dẫn khi truyền trực tiếp cho chương trình `adb.exe`.

### 6.2. Cách xử lý thành công

Sử dụng `Get-ChildItem` để lấy danh sách đường dẫn APK, sau đó truyền danh sách đó cho ADB.

**Cài đặt iGiaLai:**

```powershell
$apks = (Get-ChildItem "C:\Users\Acer\iGiaLai\*.apk").FullName
adb -s emulator-5554 install-multiple $apks
```

**Cài đặt Evernet:**

```powershell
$apks = (Get-ChildItem "C:\Users\Acer\Evernet\*.apk").FullName
adb -s emulator-5554 install-multiple $apks
```

Kết quả thực tế của cả hai ứng dụng:

```text
Success
```

## 7. Kiểm tra ứng dụng trên LDPlayer

Kiểm tra package đã được cài đặt:

```powershell
adb -s emulator-5554 shell pm list packages -3 | findstr /i "evernet gialai"
```

Kết quả mong đợi:

```text
package:vn.gov.gialai.congdanso
package:com.inet.evernet
```

Sau đó mở LDPlayer, kiểm tra biểu tượng ứng dụng và thử khởi chạy.

## 8. Tổng kết quy trình

1. **Kết nối điện thoại và LDPlayer:** `adb devices`
2. **Tìm package name:** `pm list packages -3`
3. **Lấy đường dẫn APK:** `pm path package_name`
4. **Tạo thư mục lưu trữ:** `mkdir AppName`
5. **Trích xuất các APK:** `adb pull`
6. **Cài đặt Split APK vào LDPlayer:** `Get-ChildItem` kết hợp `adb install-multiple`
7. **Kiểm tra package và khởi chạy ứng dụng:** `pm list packages`

**Điểm cần nhớ:**

- Phải chỉ định đúng serial điện thoại thật khi `adb pull`.
- Phải lấy đầy đủ các APK split được `pm path` liệt kê.
- Không truyền trực tiếp `*.apk` cho `adb install-multiple` trong PowerShell.
- Phải chỉ định serial LDPlayer khi cài đặt bằng `adb install-multiple`.
- Không cần tải lại APK từ Google Play trên máy tính nếu ứng dụng đã được cài trên điện thoại và có thể trích xuất bằng ADB.

**Kết quả:** Quy trình đã được thực hiện thành công với cả hai ứng dụng iGiaLai và Evernet.
