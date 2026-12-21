
```html
1. Enable Root – quyền root.
2. Writable system disk – cho phép ghi phân vùng hệ thống.
3. Android Debug Bridge (ADB) – cấu hình kết nối ADB.
4. Device model / Brand – thông tin thiết bị giả lập.
5. Android version – phiên bản Android.
6. Disk sharing – quyền chia sẻ và ghi dữ liệu.
7. Network / Bridge mode – kết nối mạng để Burp bắt traffic.
$env:ADB = "C:\Program Files\Netease\MuMuPlayer\nx_main\adb.exe" 

& $env:ADB devices 
& $env:ADB root


adb root
adb shell id
```
