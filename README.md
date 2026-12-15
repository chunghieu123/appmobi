& $env:ADB shell settings put global http_proxy 10.4.110.79:8089 <br> đổi thành proxy như vậy để có mạng nếu chạy lại mobsf thì đổi lại thành 127.0.0.1:1337
<img width="995" height="1012" alt="PixPin_2026-12-09_14-11-22" src="https://github.com/user-attachments/assets/023517d1-d563-4ba8-9338-5fca558a29c6" />
<img width="955" height="535" alt="PixPin_2026-12-09_14-16-14" src="https://github.com/user-attachments/assets/132db961-d77d-4d65-88b1-06f2ef82e9c4" />
<img width="1220" height="962" alt="image" src="https://github.com/user-attachments/assets/6c19f32c-3955-42b1-bba7-f417835a1cc1" />


InsecureBankv2.apk
       |
       v
MobSF (Quét tổng quan)
       |
       v
Quark-Engine (Quét bổ sung)
       |
       v
JADX-GUI (Phân tích logic)
       |
       v
Apktool (Manifest + Smali)
       |
       v
Tổng hợp phát hiện bảo mật
       |
       v
Dynamic Analysis (Burp + LDPlayer)











**1** Thiết lập môi trường
Cài đặt DLplayer 9 với burpsuitepro : Dữ liệu từ DLplayer 9 đi qua burpsuite ( bằng port) sau đó đi tời mạng bằng ip máy thật được wifi cấp) ( thiết lập chứng chỉ system ca và tls) <br>
Cài đặt ADB để thực hiện  điều khiển với Android bằng câu thông qua USB hoặc mạng TCP/IP.<br>
CÓ Thể dùng ./adb device để xem ip của điện thoại ảo hoặc thực hiện push apk vào điện thoại <br>
**2** mobsf
mobsf  giúp phân tích tĩnh động và kiểm tra phần mềm độc hại, api web
**3** apktool sẽ được sử dụng để decompile <br>
apktool giúp decompile file AndroidManifest về lại định dạng xml nguyên  cũng như resources.arsc file và classes.dex thành 1 ngôn ngữ gọi là SMALI <br>
Sau khi hoàn thành cấc thực mục định dạng như trên sẽ được tạo ra ( apktool yml original  res smali)
certificate pinning  <br>

**4** frida<br>

**5** root detection pypass

1lợi dụng một số trường ko xác thực trong Authorization: Bearer 
 . SỬA ĐỔI VÀ THẤY NÓ HOẠT ĐỘNG RIÊNG BIỆT CHỨ KHÔNG  liên kết với tài khoản rõ ràng <brd

2Ứng dụng có ghi nhật ký (log) trên thiết bị iOS,android có lưu mật khẩu đăng nhập người dùng

3Lộ thông tin nhạy cảm Để màn hình vẫn chứa nội dung khi đa nhiệm

4Thực hiện thay đổi số điện thoại thành số điện thoại đã tồn tại ở một tài khoản khác.

5Khi đăng kí lịch khám bệnh, thực hiện thêm trường appointmentStatus với giá trị Confirmed rồi gửi lại request tới máy chủ. ( thay đổi được giá trị )

6Các chức năng yêu cầu thiết lập mật khẩu như Đổi mật khẩu, Quên mật khẩu cho phép người dùng thiết lập mật khẩu có chính sách yếu

7Điều này dẫn đến kẻ tấn công có thể thay đổi giá trị tham số thành của người dùng khác để đánh cắp thông tin nhạy cảm như lịch sử khám bệnh của người dùng,

8Ứng dụng lưu trữ thông tin đăng nhập sai của người dùng dưới dạng plaintext trong file applog.txt gồm password, idNumber trong localStorage.

9Ứng dụng chưa xử lý dữ liệu đầu vào ở các trường tham số như fullName, relationship, address, ... Điều này dẫn đến kẻ tấn công có thể chèn các ký tự đặc biệt để tạo đoạn script




# ANDROID FUNDAMENTALS FOR MOBILE APPLICATION PENTESTING

## 1. Tổng quan về Android

### 1.1. Android là gì?

Android là hệ điều hành mã nguồn mở dựa trên nhân Linux, được thiết kế chủ yếu cho các thiết bị di động.

Android cung cấp môi trường để:
- Quản lý phần cứng và tài nguyên thiết bị.
- Thực thi ứng dụng.
- Quản lý bộ nhớ và tiến trình.
- Quản lý quyền truy cập.
- Cung cấp API cho ứng dụng giao tiếp với hệ điều hành.
- Quản lý giao tiếp giữa các ứng dụng.

**Góc độ Pentest:**

Cần hiểu Android hoạt động như thế nào để xác định:
- Ứng dụng lưu trữ dữ liệu ở đâu.
- Ứng dụng giao tiếp với hệ thống như thế nào.
- Quyền truy cập của ứng dụng được kiểm soát ra sao.
- Dữ liệu nhạy cảm có thể bị ứng dụng khác truy cập hay không.
- Các thành phần ứng dụng có thể bị khai thác thông qua cơ chế IPC hay không.

### 1.2. Kiến trúc tổng thể Android

Android được tổ chức thành nhiều lớp:

1. Linux Kernel.
2. Hardware Abstraction Layer (HAL).
3. Android Runtime (ART) và Native Libraries.
4. Java API Framework.
5. System Apps và User Apps.

### 1.3. Linux Kernel

Linux Kernel là lớp nền tảng thấp nhất của Android, chịu trách nhiệm quản lý tài nguyên và giao tiếp với phần cứng.

Các chức năng chính:

- Process Management: Quản lý tiến trình.
- Memory Management: Quản lý bộ nhớ.
- Network Management: Quản lý mạng.
- Device Drivers: Điều khiển thiết bị phần cứng.
- Security: Hỗ trợ cơ chế bảo mật và phân quyền.

Android sử dụng cơ chế Linux UID để cách ly ứng dụng.

Thông thường, mỗi ứng dụng Android được cấp một UID riêng. Các ứng dụng không thể tùy ý truy cập dữ liệu riêng tư của nhau.

**Góc độ Pentest:**

- Kiểm tra quyền truy cập file và thư mục.
- Kiểm tra dữ liệu ứng dụng có bị lộ do cấu hình quyền sai hay không.
- Kiểm tra ứng dụng có lưu dữ liệu nhạy cảm trong vùng lưu trữ không an toàn hay không.
- Tìm hiểu cơ chế Root và tác động của Root đối với bảo mật ứng dụng.

### 1.4. Hardware Abstraction Layer (HAL)

HAL là lớp trung gian giúp Android Framework giao tiếp với phần cứng thông qua các giao diện được chuẩn hóa.

Ví dụ:

- Camera HAL: Giao tiếp với phần cứng camera.
- Audio HAL: Giao tiếp với phần cứng âm thanh.
- Bluetooth HAL: Giao tiếp với phần cứng Bluetooth.
- GPS/GNSS HAL: Hỗ trợ định vị.

HAL giúp Android Framework không phải phụ thuộc trực tiếp vào cách nhà sản xuất triển khai từng loại phần cứng.

**Góc độ Pentest:**

HAL không phải trọng tâm của kiểm thử ứng dụng Android thông thường. Tuy nhiên, hiểu HAL giúp phân biệt:
- Lỗ hổng thuộc ứng dụng.
- Lỗ hổng thuộc Android Framework.
- Lỗ hổng thuộc hệ điều hành hoặc thành phần nhà sản xuất.

### 1.5. Android Runtime (ART) và Native Libraries

**Android Runtime (ART)** là môi trường thực thi mã ứng dụng Android.

Ứng dụng Android thường được phát triển bằng Java hoặc Kotlin. Mã nguồn sau khi biên dịch được chuyển thành bytecode DEX để ART thực thi.

Các thành phần cần biết:

- DEX: Định dạng bytecode của ứng dụng Android.
- ART: Môi trường thực thi bytecode.
- AOT: Ahead-of-Time Compilation.
- JIT: Just-in-Time Compilation.

**Native Libraries** là các thư viện được triển khai bằng C/C++ hoặc ngôn ngữ native khác, cung cấp chức năng cho hệ điều hành và ứng dụng.

Ví dụ:

- SQLite: Cơ sở dữ liệu nhúng.
- OpenSSL/BoringSSL: Các thư viện mật mã và TLS.
- libc: Thư viện C tiêu chuẩn.
- Media Libraries: Xử lý âm thanh và hình ảnh.

**Góc độ Pentest:**

- Phân tích mã DEX bằng JADX.
- Phân tích APK bằng APKTool.
- Kiểm tra hardcoded credentials, API keys và endpoint.
- Phân tích thư viện native `.so`.
- Kiểm tra lỗi liên quan đến JNI và xử lý bộ nhớ native.

### 1.6. Java API Framework

Android Framework cung cấp các API để ứng dụng sử dụng chức năng của hệ điều hành.

Một số thành phần quan trọng:

| Thành phần | Chức năng |
|---|---|
| Activity Manager | Quản lý vòng đời Activity và tiến trình |
| Package Manager | Quản lý thông tin package và quyền |
| Window Manager | Quản lý cửa sổ ứng dụng |
| Content Providers | Chia sẻ và truy xuất dữ liệu |
| Notification Manager | Quản lý thông báo |
| Location Manager | Quản lý dịch vụ định vị |
| Resource Manager | Quản lý tài nguyên ứng dụng |

**Góc độ Pentest:**

Cần hiểu các API này để kiểm tra cách ứng dụng sử dụng quyền hệ thống, chia sẻ dữ liệu và tương tác với các thành phần Android.

---

## 2. Android Application Fundamentals

### 2.1. APK là gì?

APK (Android Package Kit) là định dạng gói cài đặt ứng dụng Android.

Một APK thường chứa:

| Thành phần | Chức năng |
|---|---|
| AndroidManifest.xml | Khai báo thông tin ứng dụng và component |
| classes.dex | Bytecode thực thi của ứng dụng |
| resources.arsc | Bảng tài nguyên đã biên dịch |
| res/ | Tài nguyên giao diện và hình ảnh |
| assets/ | Tài nguyên bổ sung |
| lib/ | Thư viện native `.so` |
| META-INF/ | Thông tin chữ ký trong một số định dạng APK |

**Góc độ Pentest:**

APK là đối tượng chính của Static Analysis.

Các nội dung cần kiểm tra:
- Thông tin package và phiên bản.
- Quyền ứng dụng yêu cầu.
- Component được export.
- API endpoint.
- Thông tin xác thực được hardcode.
- Cấu hình bảo mật.
- Thư viện bên thứ ba.
- Logic nghiệp vụ phía client.

### 2.2. AndroidManifest.xml

AndroidManifest.xml là tệp khai báo cấu hình và các thành phần quan trọng của ứng dụng.

Các thông tin thường xuất hiện:

- Package name.
- Application name.
- Activity.
- Service.
- Broadcast Receiver.
- Content Provider.
- Permissions.
- Intent Filters.
- Network Security Configuration.

Ví dụ:

```xml
<activity
    android:name=".LoginActivity"
    android:exported="true">

    <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <category android:name="android.intent.category.LAUNCHER"/>
    </intent-filter>

</activity>
```

Ý nghĩa:

- `android:name`: Tên Activity.
- `android:exported`: Cho biết component có được phép truy cập từ ứng dụng khác hay không.
- `intent-filter`: Khai báo loại Intent mà component có thể tiếp nhận.

**Góc độ Pentest:**

Kiểm tra:
- Component có được export không cần thiết hay không.
- Activity có thể bị gọi từ ứng dụng khác hay không.
- Service có tiếp nhận Intent không đáng tin cậy hay không.
- Provider có kiểm soát quyền truy cập không.
- Ứng dụng có khai báo cấu hình bảo mật mạng phù hợp không.

### 2.3. Application Components

Android có bốn thành phần ứng dụng chính.

#### A. Activity

Activity đại diện cho một màn hình giao diện mà người dùng tương tác.

Ví dụ:
- LoginActivity.
- MainActivity.
- RegisterActivity.
- ProfileActivity.

Vòng đời Activity:

```text
onCreate()
    |
onStart()
    |
onResume()
    |
[Activity đang hoạt động]
    |
onPause()
    |
onStop()
    |
onDestroy()
```

**Góc độ Pentest:**

- Kiểm tra Activity được export.
- Kiểm tra có thể truy cập màn hình nội bộ mà không qua xác thực hay không.
- Kiểm tra dữ liệu nhạy cảm truyền qua Intent.
- Kiểm tra Activity có xử lý đầu vào không an toàn hay không.

#### B. Service

Service là thành phần thực hiện các tác vụ nền mà không cần giao diện người dùng.

Ví dụ:
- Phát nhạc nền.
- Đồng bộ dữ liệu.
- Xử lý tác vụ nền.
- Duy trì kết nối.

**Góc độ Pentest:**

- Kiểm tra Service được export.
- Kiểm tra quyền truy cập Service.
- Kiểm tra dữ liệu đầu vào từ Intent.
- Kiểm tra khả năng gọi Service trái phép.

#### C. Broadcast Receiver

Broadcast Receiver tiếp nhận và xử lý các thông điệp broadcast từ hệ thống hoặc ứng dụng khác.

Ví dụ:
- Thông báo trạng thái pin.
- Thay đổi trạng thái mạng.
- Sự kiện khởi động thiết bị.

**Góc độ Pentest:**

- Kiểm tra Receiver có export không.
- Kiểm tra ứng dụng có tin tưởng broadcast từ nguồn không đáng tin cậy hay không.
- Kiểm tra khả năng giả mạo broadcast.
- Kiểm tra dữ liệu đầu vào khi xử lý broadcast.

#### D. Content Provider

Content Provider cung cấp cơ chế chia sẻ và truy xuất dữ liệu giữa các ứng dụng.

Ví dụ:
- Danh bạ.
- Dữ liệu ứng dụng.
- Thông tin người dùng.

Content Provider thường được truy cập thông qua URI.

Ví dụ:

```text
content://com.example.app.provider/users
```

**Góc độ Pentest:**

- Kiểm tra Provider được export.
- Kiểm tra quyền đọc và ghi dữ liệu.
- Kiểm tra khả năng truy xuất dữ liệu trái phép.
- Kiểm tra SQL Injection nếu Provider sử dụng SQLite và xử lý truy vấn không an toàn.

### 2.4. Intent và Intent Filter

Intent là cơ chế truyền thông điệp giúp các thành phần Android giao tiếp với nhau.

Có hai loại chính:

**Explicit Intent**

Chỉ định trực tiếp component cần gọi.

```java
Intent intent = new Intent(
    this,
    ProfileActivity.class
);

startActivity(intent);
```

**Implicit Intent**

Chỉ định hành động cần thực hiện, Android sẽ tìm component phù hợp.

```java
Intent intent = new Intent(
    Intent.ACTION_VIEW,
    Uri.parse("https://example.com")
);

startActivity(intent);
```

Intent Filter xác định loại Intent mà component có thể tiếp nhận.

**Góc độ Pentest:**

- Kiểm tra Intent có chứa dữ liệu nhạy cảm không.
- Kiểm tra component có xác thực nguồn gọi hay không.
- Kiểm tra khả năng Intent Redirection.
- Kiểm tra Deep Link và App Link.
- Kiểm tra ứng dụng có xử lý URI không an toàn hay không.

---

## 3. Android Storage Fundamentals

### 3.1. Internal Storage

Internal Storage là vùng lưu trữ riêng của ứng dụng.

Đường dẫn thường gặp:

```text
/data/data/<package_name>/
```

Ví dụ:

```text
/data/data/com.example.app/
```

Các thư mục thường gặp:

| Thư mục | Chức năng |
|---|---|
| shared_prefs/ | Lưu dữ liệu cấu hình XML |
| databases/ | Lưu cơ sở dữ liệu SQLite |
| files/ | Lưu dữ liệu ứng dụng |
| cache/ | Lưu dữ liệu tạm thời |
| code_cache/ | Lưu dữ liệu phục vụ thực thi |

Thông thường, ứng dụng khác không thể truy cập trực tiếp vùng dữ liệu này do cơ chế sandbox.

**Góc độ Pentest:**

Kiểm tra:
- Username và password.
- Access token và refresh token.
- Session ID.
- Thông tin cá nhân.
- Dữ liệu nhạy cảm trong cache.
- Dữ liệu còn tồn tại sau khi đăng xuất.

### 3.2. SharedPreferences

SharedPreferences là cơ chế lưu trữ các cặp key-value dưới dạng XML.

Ví dụ:

```xml
<map>
    <string name="username">admin</string>
    <string name="token">abc123</string>
</map>
```

**Góc độ Pentest:**

Kiểm tra ứng dụng có lưu thông tin xác thực hoặc dữ liệu nhạy cảm dưới dạng plaintext hay không.

### 3.3. SQLite

SQLite là hệ quản trị cơ sở dữ liệu quan hệ dạng nhúng.

Ứng dụng Android có thể sử dụng SQLite để lưu:
- Thông tin người dùng.
- Lịch sử giao dịch.
- Dữ liệu ứng dụng.
- Thông tin phiên đăng nhập.

**Góc độ Pentest:**

- Kiểm tra dữ liệu nhạy cảm được lưu trong database.
- Kiểm tra dữ liệu có được mã hóa khi cần thiết hay không.
- Kiểm tra SQL Injection.
- Kiểm tra database có thể bị truy cập trái phép hay không.

### 3.4. External Storage

External Storage là vùng lưu trữ có thể được chia sẻ hoặc truy cập bởi nhiều ứng dụng tùy theo phiên bản Android và cơ chế phân quyền.

Ví dụ:

```text
/storage/emulated/0/Android/data/
```

**Góc độ Pentest:**

Kiểm tra ứng dụng có lưu dữ liệu nhạy cảm trong vùng lưu trữ có khả năng bị ứng dụng khác truy cập hay không.

---

## 4. Android Security Fundamentals

### 4.1. Application Sandbox

Application Sandbox là cơ chế cô lập ứng dụng Android.

Mỗi ứng dụng thường có UID riêng và vùng dữ liệu riêng.

Mục tiêu:
- Ngăn ứng dụng truy cập dữ liệu của ứng dụng khác.
- Hạn chế quyền truy cập tài nguyên hệ thống.
- Giảm ảnh hưởng khi một ứng dụng bị khai thác.

**Pentest:** Kiểm tra các trường hợp ứng dụng vô tình làm lộ dữ liệu thông qua file, provider, IPC hoặc cấu hình quyền không an toàn.

### 4.2. Android Permission Model

Permission là cơ chế kiểm soát quyền truy cập tài nguyên và chức năng hệ thống.

Ví dụ:

| Permission | Chức năng |
|---|---|
| CAMERA | Truy cập camera |
| RECORD_AUDIO | Ghi âm |
| ACCESS_FINE_LOCATION | Truy cập vị trí chính xác |
| READ_CONTACTS | Đọc danh bạ |
| READ_SMS | Đọc SMS |

Một số nhóm quyền cần phân biệt:
- Normal Permissions.
- Dangerous Permissions.
- Signature Permissions.
- Special Permissions.

**Pentest:**

- Kiểm tra ứng dụng yêu cầu quyền có cần thiết không.
- Kiểm tra ứng dụng xử lý khi người dùng từ chối quyền.
- Kiểm tra chức năng nhạy cảm có được bảo vệ phù hợp không.

### 4.3. Android Keystore

Android Keystore là hệ thống cung cấp khả năng quản lý và sử dụng khóa mật mã.

Ứng dụng có thể sử dụng Keystore để:
- Tạo khóa mã hóa.
- Lưu trữ khóa.
- Thực hiện ký và giải mã.
- Hạn chế khả năng trích xuất khóa bí mật.

**Pentest:**

Kiểm tra:
- Ứng dụng có sử dụng Keystore khi cần thiết không.
- Khóa mã hóa có bị hardcode không.
- Khóa có được lưu trữ không an toàn không.
- Dữ liệu nhạy cảm có được bảo vệ đúng cách không.

### 4.4. Network Security Configuration

Network Security Configuration cho phép ứng dụng cấu hình các chính sách bảo mật mạng.

Ví dụ:

```xml
<network-security-config>
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors>
            <certificates src="system"/>
        </trust-anchors>
    </base-config>
</network-security-config>
```

Các nội dung quan trọng:
- Cleartext Traffic.
- Trusted Certificates.
- Custom Certificate Authorities.
- Certificate Pinning (cơ chế riêng, không đồng nhất với Network Security Configuration).

**Pentest:**

- Kiểm tra HTTP có được sử dụng cho dữ liệu nhạy cảm không.
- Kiểm tra xác thực chứng chỉ TLS.
- Kiểm tra cấu hình trust anchors.
- Kiểm tra certificate pinning nếu ứng dụng triển khai.
- Kiểm tra khả năng quan sát và can thiệp traffic bằng Burp Suite trong môi trường được phép.

### 4.5. Root và Jailbreak

Root là quá trình giành quyền quản trị cao nhất trên Android.

Thiết bị Root có thể cho phép:
- Truy cập thư mục dữ liệu ứng dụng.
- Thay đổi file hệ thống.
- Theo dõi tiến trình.
- Can thiệp vào hoạt động của ứng dụng.

**Pentest:**

Root hỗ trợ Dynamic Analysis, tuy nhiên cần phân biệt:
- Lỗi do ứng dụng.
- Hành vi chỉ xảy ra khi thiết bị đã Root.
- Cơ chế phát hiện Root.
- Cơ chế bảo vệ ứng dụng trước môi trường bị can thiệp.

---

## 5. Android Application Communication

### 5.1. IPC (Inter-Process Communication)

IPC là cơ chế cho phép các tiến trình giao tiếp với nhau.

Android sử dụng nhiều cơ chế IPC như:
- Binder.
- Intent.
- Content Provider.
- Messenger.
- AIDL.

**Pentest:**

Tập trung kiểm tra dữ liệu và quyền truy cập khi các thành phần giao tiếp qua IPC.

### 5.2. Deep Link

Deep Link cho phép mở trực tiếp một màn hình hoặc chức năng trong ứng dụng thông qua URI.

Ví dụ:

```text
myapp://profile?id=123
```

**Pentest:**

- Kiểm tra khả năng truy cập chức năng không cần xác thực.
- Kiểm tra tham số URI.
- Kiểm tra Open Redirect.
- Kiểm tra Intent Redirection.
- Kiểm tra dữ liệu đầu vào không an toàn.

### 5.3. WebView

WebView là thành phần cho phép hiển thị nội dung web bên trong ứng dụng Android.

Ví dụ:

```java
WebView webView = findViewById(R.id.webview);

webView.loadUrl("https://example.com");
```

Các cấu hình cần quan tâm:
- JavaScript Enabled.
- JavaScript Interface.
- File Access.
- Content Access.
- Mixed Content.
- URL Validation.

**Pentest:**

- Kiểm tra JavaScript Interface.
- Kiểm tra khả năng thực thi JavaScript không an toàn.
- Kiểm tra URL được tải.
- Kiểm tra truy cập file cục bộ.
- Kiểm tra XSS trong WebView.
- Kiểm tra khả năng truy cập chức năng native trái phép.

---

## 6. Android Application Network Fundamentals

### 6.1. HTTP và HTTPS

Ứng dụng Android thường giao tiếp với backend thông qua HTTP hoặc HTTPS.

Các thư viện phổ biến:
- OkHttp.
- Retrofit.
- HttpURLConnection.
- Volley.

**Pentest:**

Sử dụng Burp Suite để kiểm tra:
- Authentication.
- Authorization.
- Session Management.
- API Parameters.
- Input Validation.
- Business Logic.
- Sensitive Data Exposure.

### 6.2. REST API

REST API là kiến trúc giao tiếp phổ biến giữa ứng dụng Android và backend.

Ví dụ:

```http
GET /api/users/123 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJ...
```

Các phương thức HTTP thường gặp:

| Method | Chức năng |
|---|---|
| GET | Lấy dữ liệu |
| POST | Tạo hoặc xử lý dữ liệu |
| PUT | Cập nhật tài nguyên |
| PATCH | Cập nhật một phần |
| DELETE | Xóa tài nguyên |

**Pentest:**

- Kiểm tra Broken Access Control.
- Kiểm tra IDOR/BOLA.
- Kiểm tra Authentication.
- Kiểm tra Mass Assignment.
- Kiểm tra Rate Limiting.
- Kiểm tra Business Logic.

### 6.3. JSON và Serialization

JSON là định dạng dữ liệu phổ biến được sử dụng trong giao tiếp API.

Ví dụ:

```json
{
    "username": "admin",
    "role": "user",
    "email": "admin@example.com"
}
```

**Pentest:**

- Kiểm tra dữ liệu đầu vào.
- Kiểm tra ứng dụng có tin tưởng dữ liệu phía client không.
- Kiểm tra các trường có thể bị sửa đổi.
- Kiểm tra logic phân quyền phía backend.

---

## 7. APK Analysis Fundamentals

### 7.1. Static Analysis

Static Analysis là quá trình phân tích ứng dụng mà không cần thực thi ứng dụng.

Công cụ:
- JADX.
- APKTool.
- MobSF.
- apkleaks.
- strings.

Các nội dung cần kiểm tra:

| Đối tượng | Mục tiêu |
|---|---|
| Manifest | Permissions, exported components |
| DEX | Logic ứng dụng, hardcoded secrets |
| Resources | API endpoint, cấu hình |
| Assets | File cấu hình, dữ liệu nhúng |
| Native Libraries | Thư viện `.so`, JNI |
| Network Config | Cấu hình TLS và cleartext |

### 7.2. Dynamic Analysis

Dynamic Analysis là quá trình kiểm thử ứng dụng trong khi ứng dụng đang chạy.

Công cụ:
- Android Emulator / LDPlayer.
- ADB.
- Burp Suite.
- Frida.
- Objection.
- Logcat.

Các nội dung cần kiểm tra:

- Hành vi ứng dụng.
- Dữ liệu được ghi vào thiết bị.
- Traffic HTTP/HTTPS.
- IPC.
- Runtime Permissions.
- Authentication và Authorization.
- Hành vi khi ứng dụng chạy trên thiết bị Root.

### 7.3. Reverse Engineering

Reverse Engineering là quá trình phân tích ứng dụng đã biên dịch nhằm hiểu cấu trúc và logic hoạt động.

Các kỹ thuật:
- DEX Decompilation.
- Smali Analysis.
- Native Library Analysis.
- Runtime Instrumentation.
- Function Hooking.

**Góc độ Pentest:**

Dùng để hiểu logic client, xác định điểm kiểm soát bảo mật và kiểm tra khả năng bị can thiệp.

---

## 8. Các công cụ cần biết

| Công cụ | Mục đích |
|---|---|
| ADB | Giao tiếp và quản lý thiết bị Android |
| JADX | Decompile DEX sang Java |
| APKTool | Giải mã APK và phân tích Smali |
| MobSF | Phân tích bảo mật ứng dụng tự động |
| Burp Suite | Intercept và phân tích HTTP/HTTPS |
| Frida | Runtime Instrumentation |
| Objection | Mobile Runtime Exploration |
| Logcat | Theo dõi log hệ thống và ứng dụng |
| SQLite Browser | Phân tích database SQLite |
| apksigner | Kiểm tra và ký APK |

---

## 9. Mapping Android Fundamentals với Mobile Pentest

| Kiến thức | Hạng mục kiểm thử |
|---|---|
| APK Structure | Static Analysis |
| AndroidManifest | Exported Components |
| Activity | Unauthorized Activity Access |
| Service | Service Exposure |
| Broadcast Receiver | Broadcast Injection |
| Content Provider | Data Exposure, SQL Injection |
| Intent | Intent Redirection |
| Deep Link | Deep Link Hijacking |
| WebView | WebView Security |
| Internal Storage | Sensitive Data Storage |
| SharedPreferences | Hardcoded/Sensitive Data |
| SQLite | Database Security |
| Permission Model | Permission Misconfiguration |
| Android Keystore | Cryptographic Security |
| Network Security Configuration | TLS Misconfiguration |
| REST API | API Security Testing |
| ART / DEX | Reverse Engineering |
| Native Libraries | Native Code Analysis |
| IPC / Binder | Inter-Process Communication Security |

---

## 10. Lộ trình thực hành

### Giai đoạn 1: Android Fundamentals
- Hiểu kiến trúc Android.
- Hiểu APK.
- Hiểu AndroidManifest.
- Hiểu Activity, Service, Receiver, Provider.
- Hiểu Intent và IPC.
- Hiểu Android Storage.
- Hiểu Permission và Sandbox.

### Giai đoạn 2: Android Static Analysis
- Giải nén APK.
- Đọc AndroidManifest.
- Decompile bằng JADX.
- Phân tích Smali cơ bản.
- Tìm API endpoint.
- Tìm hardcoded credentials.
- Kiểm tra cấu hình bảo mật.

### Giai đoạn 3: Android Dynamic Analysis
- Sử dụng ADB.
- Theo dõi Logcat.
- Kiểm tra dữ liệu ứng dụng.
- Intercept traffic bằng Burp Suite.
- Kiểm tra Intent và Deep Link.
- Kiểm tra hành vi ứng dụng khi chạy.

### Giai đoạn 4: Runtime Analysis
- Tìm hiểu Frida.
- Tìm hiểu Objection.
- Hook method.
- Kiểm tra Root Detection.
- Kiểm tra SSL Pinning.
- Phân tích logic runtime.

### Giai đoạn 5: Vulnerability Assessment
- Insecure Data Storage.
- Insecure Communication.
- Improper Platform Usage.
- Insecure Authentication.
- Insecure Authorization.
- Code Quality Issues.
- Insufficient Cryptography.
- Security Misconfiguration.

Tham chiếu OWASP MASVS và OWASP MASTG để xây dựng checklist kiểm thử.

---

## 11. Kết luận

Android Fundamentals không chỉ nhằm hiểu cách hệ điều hành hoạt động mà còn giúp xác định vị trí, cơ chế và bề mặt tấn công của ứng dụng.

Khi thực hiện Mobile Application Pentest, cần kết nối kiến thức nền tảng với ba hướng phân tích chính:

1. **Static Analysis:** Hiểu cấu trúc và logic ứng dụng thông qua APK.
2. **Dynamic Analysis:** Quan sát hành vi ứng dụng khi thực thi.
3. **Network Analysis:** Phân tích giao tiếp giữa ứng dụng và backend.

Mục tiêu cuối cùng là xác định được dữ liệu nào cần bảo vệ, thành phần nào có thể bị truy cập trái phép, cơ chế bảo mật nào đang được sử dụng và cách kiểm chứng các điểm yếu đó.






















# Android Security – Các thuộc tính và API cần lưu ý khi Pentest

## 1. Input Fields – Kiểm soát dữ liệu nhập

Các thuộc tính này thường được sử dụng trong `EditText` và các trường nhập liệu.

| Thuộc tính | Chức năng | Lưu ý Pentest |
|---|---|---|
| `textPassword` | Đánh dấu trường nhập mật khẩu | Kiểm tra mật khẩu có được che và bàn phím xử lý đúng không |
| `textVisiblePassword` | Hiển thị mật khẩu dạng văn bản | Không phù hợp nếu không có nhu cầu hiển thị |
| `textNoSuggestions` | Yêu cầu không hiển thị gợi ý | Hạn chế bàn phím học nội dung nhập |
| `textEmailAddress` | Trường nhập email | Cân nhắc dữ liệu nhạy cảm |
| `textUri` | Trường nhập URL | Có thể bật gợi ý từ bàn phím |
| `textPersonName` | Trường nhập tên người | Cân nhắc dữ liệu cá nhân |
| `textMultiLine` | Cho phép nhập nhiều dòng | Kiểm tra xử lý dữ liệu đầu vào |
| `numberPassword` | Trường nhập mật khẩu dạng số | Kiểm tra bàn phím và khả năng ghi nhớ |
| `number` | Chỉ định kiểu nhập số | Không thay thế kiểm tra dữ liệu đầu vào |
| `phone` | Kiểu nhập số điện thoại | Cân nhắc dữ liệu cá nhân |

**Nguồn Android:** `android.text.InputType`

## 2. Autofill – Tự động điền dữ liệu

| Thuộc tính | Chức năng | Lưu ý Pentest |
|---|---|---|
| `importantForAutofill="no"` | Không cho View tham gia Autofill | Kiểm tra dữ liệu nhạy cảm có bị Autofill thu thập không |
| `importantForAutofill="noExcludeDescendants"` | Không cho View và các View con tham gia Autofill | Áp dụng khi cần loại trừ cả một nhóm giao diện |
| `importantForAutofill="yes"` | Đánh dấu View quan trọng với Autofill | Kiểm tra trường nhạy cảm |
| `importantForAutofill="yesExcludeDescendants"` | Chỉ View này tham gia Autofill, không bao gồm View con | Kiểm tra phạm vi áp dụng |

**Nguồn Android:** `android.view.View`

## 3. Screenshot và Recent Apps

Kiểm soát khả năng chụp màn hình và hiển thị nội dung trong màn hình ứng dụng gần đây.

| Thuộc tính | Chức năng | Lưu ý Pentest |
|---|---|---|
| `FLAG_SECURE` | Ngăn chụp màn hình và hiển thị nội dung trong màn hình không an toàn | Kiểm tra màn hình chứa dữ liệu nhạy cảm |
| `windowIsSecure` | Cấu hình cửa sổ an toàn trong theme | Kiểm tra khả năng chụp màn hình |

Ví dụ:

```java
getWindow().setFlags(
    WindowManager.LayoutParams.FLAG_SECURE,
    WindowManager.LayoutParams.FLAG_SECURE
);
```

## 4. Clipboard – Sao chép dữ liệu

| Thành phần | Chức năng | Lưu ý Pentest |
|---|---|---|
| `ClipboardManager` | Quản lý dữ liệu Clipboard | Kiểm tra ứng dụng có sao chép mật khẩu, OTP, token không |
| `ClipData` | Đóng gói dữ liệu Clipboard | Kiểm tra nội dung được đưa vào Clipboard |
| `ClipDescription.EXTRA_IS_SENSITIVE` | Đánh dấu dữ liệu Clipboard nhạy cảm trên Android hỗ trợ | Hạn chế hiển thị bản xem trước trên Clipboard |

Ví dụ:

```java
ClipData clip = ClipData.newPlainText("password", password);

clip.getDescription().getExtras()
    .putBoolean("android.content.extra.IS_SENSITIVE", true);

clipboardManager.setPrimaryClip(clip);
```

## 5. Logging – Ghi nhật ký

| Thành phần | Chức năng | Lưu ý Pentest |
|---|---|---|
| `Log.d()` | Debug log | Kiểm tra dữ liệu nhạy cảm |
| `Log.i()` | Information log | Kiểm tra dữ liệu nhạy cảm |
| `Log.w()` | Warning log | Kiểm tra dữ liệu nhạy cảm |
| `Log.e()` | Error log | Kiểm tra dữ liệu nhạy cảm |
| `System.out.println()` | In dữ liệu ra standard output | Kiểm tra thông tin nhạy cảm |

Không nên ghi mật khẩu, OTP, access token, refresh token hoặc dữ liệu cá nhân vào log.

## 6. Data Storage – Lưu trữ dữ liệu

| Thuộc tính / API | Chức năng | Lưu ý Pentest |
|---|---|---|
| `android:allowBackup` | Cho phép hoặc hạn chế backup dữ liệu ứng dụng | Kiểm tra khả năng trích xuất dữ liệu qua backup |
| `android:fullBackupContent` | Chỉ định quy tắc backup | Kiểm tra file nhạy cảm có bị backup không |
| `android:dataExtractionRules` | Quy định backup và chuyển dữ liệu trên Android mới | Kiểm tra dữ liệu được phép trích xuất |
| `Context.MODE_PRIVATE` | Giới hạn quyền truy cập file theo cơ chế sandbox | Kiểm tra file có bị ứng dụng khác truy cập không |
| `MODE_WORLD_READABLE` | Chế độ file có thể đọc bởi ứng dụng khác | API cũ, không còn được hỗ trợ từ Android 7.0 |
| `MODE_WORLD_WRITEABLE` | Chế độ file có thể ghi bởi ứng dụng khác | API cũ, không còn được hỗ trợ từ Android 7.0 |
| `EncryptedSharedPreferences` | Mã hóa dữ liệu SharedPreferences | Kiểm tra cách quản lý khóa và dữ liệu |
| `EncryptedFile` | Mã hóa file lưu trữ | Kiểm tra khóa mã hóa và cách sử dụng |

## 7. Network Security – Bảo mật kết nối mạng

| Thuộc tính / cấu hình | Chức năng | Lưu ý Pentest |
|---|---|---|
| `android:usesCleartextTraffic` | Kiểm soát cho phép HTTP không mã hóa | Kiểm tra ứng dụng có chấp nhận HTTP không |
| `android:networkSecurityConfig` | Chỉ định cấu hình bảo mật mạng | Kiểm tra chính sách TLS và CA |
| `cleartextTrafficPermitted` | Cho phép hoặc cấm cleartext traffic theo domain | Kiểm tra domain nào được phép HTTP |
| `trust-anchors` | Xác định CA được tin cậy | Kiểm tra CA hệ thống và CA tùy chỉnh |
| `debug-overrides` | Cấu hình CA bổ sung trong chế độ debug | Kiểm tra cấu hình debug có xuất hiện trong bản Release không |
| `pin-set` | Cấu hình certificate pinning | Kiểm tra pinning có thực sự được thực thi |

Ví dụ:

```xml
<application
    android:usesCleartextTraffic="false"
    android:networkSecurityConfig="@xml/network_security_config">
</application>
```

## 8. AndroidManifest – Thành phần và quyền ứng dụng

| Thuộc tính | Chức năng | Lưu ý Pentest |
|---|---|---|
| `android:exported` | Xác định component có thể được ứng dụng khác truy cập hay không | Kiểm tra Activity, Service, Receiver, Provider |
| `android:permission` | Yêu cầu quyền khi truy cập component | Kiểm tra quyền bảo vệ component |
| `android:grantUriPermissions` | Cho phép cấp quyền truy cập URI | Kiểm tra khả năng truy cập dữ liệu ngoài ý muốn |
| `android:readPermission` | Quyền đọc Content Provider | Kiểm tra kiểm soát truy cập |
| `android:writePermission` | Quyền ghi Content Provider | Kiểm tra khả năng sửa dữ liệu |
| `android:allowBackup` | Kiểm soát backup | Kiểm tra dữ liệu ứng dụng |
| `android:debuggable` | Cho phép debug ứng dụng | Bản Release không nên bật |
| `android:testOnly` | Đánh dấu ứng dụng chỉ dành cho kiểm thử | Kiểm tra cấu hình bản phát hành |
| `android:usesCleartextTraffic` | Kiểm soát HTTP | Kiểm tra kết nối không mã hóa |

## 9. WebView – Bảo mật WebView

| API / thuộc tính | Chức năng | Lưu ý Pentest |
|---|---|---|
| `setJavaScriptEnabled()` | Bật JavaScript | Kiểm tra JavaScript có thực sự cần thiết |
| `addJavascriptInterface()` | Cho phép JavaScript gọi phương thức Java/Kotlin | Kiểm tra nguy cơ truy cập chức năng native |
| `setAllowFileAccess()` | Cho phép truy cập file qua WebView | Kiểm tra truy cập file cục bộ |
| `setAllowContentAccess()` | Cho phép truy cập Content Provider | Kiểm tra khả năng truy cập nội dung |
| `setAllowFileAccessFromFileURLs()` | Cho phép file URL truy cập file URL khác | Kiểm tra nguy cơ đọc dữ liệu cục bộ |
| `setAllowUniversalAccessFromFileURLs()` | Cho phép file URL truy cập nguồn khác | Kiểm tra nguy cơ truy cập trái phép |
| `setMixedContentMode()` | Kiểm soát nội dung HTTP trong trang HTTPS | Kiểm tra mixed content |
| `setSafeBrowsingEnabled()` | Bật hoặc tắt Safe Browsing | Kiểm tra cấu hình bảo vệ trang độc hại |

## 10. Intent và Deep Links

| Thuộc tính / API | Chức năng | Lưu ý Pentest |
|---|---|---|
| `android:autoVerify` | Yêu cầu xác minh Android App Links | Kiểm tra domain association |
| `android:exported` | Kiểm soát component có thể nhận Intent từ bên ngoài | Kiểm tra Intent injection |
| `android:scheme` | Khai báo scheme của URI | Kiểm tra Custom URL Scheme |
| `android:host` | Khai báo host của URI | Kiểm tra domain được chấp nhận |
| `android:pathPrefix` | Khai báo tiền tố đường dẫn | Kiểm tra phạm vi Deep Link |
| `Intent.getStringExtra()` | Đọc dữ liệu truyền qua Intent | Kiểm tra dữ liệu đầu vào không đáng tin cậy |

## 11. Biometric và Authentication

| API / thuộc tính | Chức năng | Lưu ý Pentest |
|---|---|---|
| `BiometricPrompt` | Xác thực sinh trắc học | Kiểm tra luồng xác thực |
| `setAllowedAuthenticators()` | Chọn phương thức xác thực được chấp nhận | Kiểm tra có cho phép PIN/device credential không |
| `KeyGenParameterSpec` | Cấu hình khóa trong Android Keystore | Kiểm tra chính sách khóa |
| `setUserAuthenticationRequired()` | Yêu cầu xác thực người dùng khi sử dụng khóa | Kiểm tra việc bảo vệ khóa |
| `setInvalidatedByBiometricEnrollment()` | Vô hiệu hóa khóa khi thay đổi đăng ký sinh trắc học trong trường hợp hỗ trợ | Kiểm tra vòng đời khóa |

## 12. Permissions – Quyền truy cập

| Permission / API | Chức năng | Lưu ý Pentest |
|---|---|---|
| `CAMERA` | Truy cập camera | Kiểm tra quyền có được yêu cầu đúng lúc |
| `RECORD_AUDIO` | Ghi âm | Kiểm tra khả năng ghi âm |
| `READ_CONTACTS` | Đọc danh bạ | Kiểm tra thu thập dữ liệu cá nhân |
| `ACCESS_FINE_LOCATION` | Vị trí chính xác | Kiểm tra thu thập vị trí |
| `READ_MEDIA_IMAGES` | Đọc hình ảnh | Kiểm tra phạm vi truy cập |
| `POST_NOTIFICATIONS` | Gửi thông báo | Kiểm tra thông tin nhạy cảm trên notification |
| `requestPermissions()` | Yêu cầu quyền runtime | Kiểm tra cách xử lý khi người dùng từ chối |
| `shouldShowRequestPermissionRationale()` | Kiểm tra có nên giải thích lý do yêu cầu quyền | Kiểm tra UX và luồng xin quyền |

## 13. Notifications – Thông báo

| API / thuộc tính | Chức năng | Lưu ý Pentest |
|---|---|---|
| `Notification.Builder` | Tạo thông báo | Kiểm tra dữ liệu hiển thị |
| `setVisibility()` | Thiết lập mức độ hiển thị trên màn hình khóa | Hạn chế lộ OTP, nội dung riêng tư |
| `VISIBILITY_PRIVATE` | Ẩn nội dung chi tiết trên màn hình khóa | Kiểm tra nội dung preview |
| `VISIBILITY_SECRET` | Không hiển thị thông báo trên màn hình khóa bảo mật | Kiểm tra thông tin nhạy cảm |
| `setPublicVersion()` | Cung cấp phiên bản thông báo công khai | Kiểm tra nội dung thay thế |

## 14. Process và Debugging

| API / thuộc tính | Chức năng | Lưu ý Pentest |
|---|---|---|
| `android:debuggable` | Cho phép debug | Kiểm tra bản Release |
| `android:profileable` | Cho phép profiling theo cấu hình | Kiểm tra khả năng profiling |
| `WebView.setWebContentsDebuggingEnabled()` | Cho phép debug WebView | Không nên bật tùy tiện trong Release |
| `StrictMode` | Phát hiện một số hành vi vi phạm chính sách lập trình | Kiểm tra cấu hình debug |
| `BuildConfig.DEBUG` | Xác định trạng thái build debug | Kiểm tra logic debug có bị giữ trong Release |

## 15. Các thuộc tính khác đáng chú ý

| API / thuộc tính | Chức năng | Lưu ý Pentest |
|---|---|---|
| `android:windowIsTranslucent` | Cấu hình cửa sổ trong suốt | Không phải cơ chế bảo mật |
| `android:exported` | Kiểm soát truy cập component | Kiểm tra bề mặt tấn công |
| `android:launchMode` | Quy định cách tạo và tái sử dụng Activity | Kiểm tra luồng Activity và Intent |
| `android:taskAffinity` | Xác định task liên quan đến Activity | Kiểm tra task hijacking trong ngữ cảnh phù hợp |
| `android:usesNonSdkApi` | Khai báo việc sử dụng API không thuộc SDK công khai | Kiểm tra khả năng tương thích và hành vi không được hỗ trợ |
| `android:directBootAware` | Cho phép component hoạt động trước khi người dùng mở khóa thiết bị | Kiểm tra dữ liệu có thể truy cập trước khi unlock |

## 16. Ưu tiên học khi Android Pentest

| Thứ tự | Nhóm | MASVS liên quan |
|---:|---|---|
| 1 | Input Fields, Keyboard Cache | MASVS-STORAGE |
| 2 | Data Storage | MASVS-STORAGE |
| 3 | Screenshot, Clipboard | MASVS-STORAGE |
| 4 | Logging | MASVS-STORAGE |
| 5 | Network Security | MASVS-NETWORK |
| 6 | AndroidManifest, Exported Components | MASVS-PLATFORM |
| 7 | WebView | MASVS-PLATFORM |
| 8 | Intent, Deep Links | MASVS-PLATFORM |
| 9 | Biometric, Android Keystore | MASVS-AUTH |
| 10 | Permissions, Notifications | MASVS-PRIVACY |

## 17. Phân biệt XML và API

Không phải thuộc tính nào cũng được cấu hình trong XML.

| Cách cấu hình | Ví dụ |
|---|---|
| XML Layout | `android:inputType="textPassword"` |
| AndroidManifest.xml | `android:debuggable="false"` |
| Network Security Config | `cleartextTrafficPermitted="false"` |
| Java/Kotlin API | `setFlags(FLAG_SECURE)` |
| Runtime Permission | `requestPermissions()` |

### 17.1. Vị trí kiểm tra trong APK

| Vị trí | Nội dung cần kiểm tra |
|---|---|
| `AndroidManifest.xml` | Component, permission, exported, debuggable, backup, network security config |
| `res/layout/` | EditText, inputType, autofill, giao diện nhập dữ liệu |
| `res/xml/` | Network Security Config, backup rules, data extraction rules |
| `classes.dex` | Clipboard, logging, WebView, FLAG_SECURE, Keystore, BiometricPrompt và các cấu hình runtime |

## 18. Tài liệu tham khảo

- [OWASP MASTG – Mobile Application Security Testing Guide](https://mas.owasp.org/MASTG/)
- [OWASP MASVS – Mobile Application Security Verification Standard](https://mas.owasp.org/MASVS/)
- [Android Developers – App Development](https://developer.android.com/develop)
- [Android InputType](https://developer.android.com/reference/android/text/InputType)
- [Android View – importantForAutofill](https://developer.android.com/reference/android/view/View#attr_android:importantForAutofill)

---

**Lưu ý khi sử dụng checklist:**

- Đây là danh sách các API và cấu hình đáng chú ý, không phải toàn bộ Android SDK.
- Một số thuộc tính chỉ có từ những phiên bản Android nhất định. Cần đối chiếu `minSdkVersion`, `targetSdkVersion` và phiên bản thiết bị thử nghiệm.
- Có cấu hình không đồng nghĩa với việc ứng dụng đã được bảo vệ. Cần kiểm tra hành vi thực tế.
- Phân biệt cơ chế do ứng dụng kiểm soát với cơ chế do Android OS hoặc ứng dụng bàn phím kiểm soát.
- Không kết luận lỗ hổng chỉ dựa trên việc thiếu một thuộc tính; cần đánh giá ngữ cảnh và khả năng khai thác thực tế.

<img width="1052" height="516" alt="image" src="https://github.com/user-attachments/assets/1ed7e16b-e880-4cdd-b8c3-dac19256a61b" />



Danh sách Android trên OWASP MASTG
Đây là danh sách theo mã định danh trên trang OWASP, không phải thứ tự ưu tiên học:
ID	Ứng dụng	Trạng thái
MASTG-APP-0001	AndroGoat	Current
MASTG-APP-0002	Android License Validator	Current
MASTG-APP-0003	Android UnCrackable L1	Current
MASTG-APP-0004	Android UnCrackable L2	Current
MASTG-APP-0005	Android UnCrackable L3	Current
MASTG-APP-0006	Digitalbank	Current
MASTG-APP-0007	DIVA Android	Current
MASTG-APP-0008	DodoVulnerableBank	Current
MASTG-APP-0009	DVHMA	Current
MASTG-APP-0010	InsecureBankv2	Current
MASTG-APP-0011	MASTG Hacking Playground (Java)	Current
MASTG-APP-0012	MASTG Hacking Playground (Kotlin)	Current
MASTG-APP-0013	OVAA	Current
MASTG-APP-0014	InsecureShop	Deprecated
MASTG-APP-0015	Android UnCrackable L4	Current
MASTG-APP-0016	Finstergram	Current
MASTG-APP-0017	Disable-flutter-tls-verification	Current
MASTG-APP-0018	MASTestApp-Android-NETWORK	Current
MASTG-APP-0029	BugBazaar	Current
MASTG-APP-0031	VulnForum	Current
MASTG-APP-0032	RootBeer Sample	Current
MASTG-APP-0033	Android RASP Sample	Current

Nguồn: OWASP MASTG – Reference Applications. 
OWASP Mobile Application Security

2. Tại sao danh sách trước khác?
Có ba điểm cần phân biệt:
- MASTG Reference Applications: Danh mục ứng dụng được OWASP liệt kê làm tài liệu đào tạo.
- MASTG Crackmes: Các ứng dụng thử thách Reverse Engineering.
- Các ứng dụng Android vulnerable khác: Có thể dùng để luyện tập nhưng không đồng nghĩa được OWASP duy trì.
OWASP cũng ghi rõ chỉ các MASTG Apps và Crackmes được dự án MAS kiểm thử và duy trì. 
OWASP Mobile Application Security+1

3. Nên học theo thứ tự nào?
Nếu mục tiêu là Android Pentester, mình đề xuất:
1. InsecureBankv2 – Authentication, Authorization, API, Storage.
2. AndroGoat – Network, WebView, Storage, Platform.
3. MASTG Hacking Playground Java – Thực hành theo test case.
4. MASTG Hacking Playground Kotlin – Đối chiếu ứng dụng Kotlin.
5. DIVA Android – Các thử thách bảo mật cơ bản.
6. UnCrackable L1–L4 – Reverse Engineering và Runtime Protection.
Đây là thứ tự học đề xuất, không phải thứ hạng do OWASP công bố.

Một lưu ý quan trọng: Không nên hiểu rằng cài đủ 22 ứng dụng là hoàn thành OWASP Mobile Pentest. Mục tiêu thực sự là thực hiện các bài kiểm thử theo MASTG và đối chiếu kết quả với MASVS.
