Vì sao Flutter app "lờ" proxy hệ thống
Đây là điều rất phổ biến khi pentest app Flutter: engine mạng của Dart (dart:io) không tự động tuân theo cấu hình proxy toàn hệ thống của Android (Settings → Wi-Fi → Proxy hay settings put global http_proxy). Proxy đó chỉ áp dụng cho WebView, trình duyệt, và các app Java/Kotlin dùng HttpURLConnection/OkHttp mặc định — không áp dụng cho socket mà Dart tự mở. Vì vậy dù bạn set proxy đúng cách, traffic của app Flutter vẫn đi thẳng, bỏ qua Burp hoàn toàn — không liên quan gì tới SSL pinning cả.

Vậy ProxyPin không phải "thay thế" Burp — nó là lớp trung gian bắt buộc để vượt qua việc Dart không đọc user CA, còn Burp vẫn là nơi bạn phân tích traffic cuối cùng.
GIẢI THÍCH Vì OPES (app mục tiêu) sẽ kiểm tra: "cert mà server gửi về có được ký bởi CA nào tao tin không?" — và CA đó phải nằm trong APEX store thì OPES mới tin.

Muốn pass pinning trước hết phải bỏ apk ra đầy đủ có cả lib thì cần apktool để decomplie và complie
