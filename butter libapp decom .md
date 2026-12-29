
# Hướng dẫn dùng Blutter (Windows)

Công cụ: [worawit/blutter](https://github.com/worawit/blutter) — dịch ngược Dart AOT snapshot (`libapp.so`) của app Flutter.

## 1. Cài đặt (chỉ làm 1 lần)

1. Cài **Git** và **Python 3** (nhớ tick "Add to PATH").
2. Cài **Visual Studio 2022** (bản Community được), chọn workload:
   - ✅ Desktop development with C++
   - ✅ C++ CMake tools for Windows
3. Clone repo:
   ```cmd
   git clone --recurse-submodules https://github.com/worawit/blutter.git
   cd blutter
   ```
4. Mở **"x64 Native Tools Command Prompt for VS 2022"**, `cd` vào thư mục `blutter`, rồi chạy:
   ```cmd
   python scripts\init_env_win.py
   ```
5. Cài thư viện Python còn thiếu (nếu báo lỗi `ModuleNotFoundError`):
   ```cmd
   pip install pyelftools requests
   ```

## 2. Chuẩn bị input

Cần thư mục chứa **cả 2 file**:
```
lib/arm64-v8a/
├── libapp.so       # Dart AOT snapshot
└── libflutter.so   # dùng để xác định đúng version Dart SDK
```
Thiếu `libflutter.so` sẽ không xác định được version Dart và báo lỗi.

## 3. Chạy phân tích (quy trình dùng lại mỗi lần)

1. Mở **"x64 Native Tools Command Prompt for VS 2022"**.
2. `cd` vào thư mục blutter:
   ```cmd
   cd D:\mobi\flutter\blutter
   ```
3. Chạy:
   ```cmd
   python blutter.py "D:\duong-dan-den\lib\arm64-v8a" out_dir
   ```
   (Đặt đường dẫn trong ngoặc kép nếu có khoảng trắng/ký tự đặc biệt.)

   Để ép build lại từ đầu:
   ```cmd
   python blutter.py "D:\duong-dan-den\lib\arm64-v8a" out_dir --rebuild
   ```

   Để tạo project Visual Studio (phục vụ phát triển/debug sâu hơn):
   ```cmd
   python blutter.py "D:\duong-dan-den\lib\arm64-v8a" build\vs --vs-sln
   ```

> Mỗi app khác nhau nên đổi tên `out_dir` (vd. `out_appA`, `out_appB`) để không đè kết quả cũ. Lần đầu chạy với version Dart mới sẽ lâu vì phải build thêm runtime tương ứng; các lần sau cùng version sẽ nhanh vì đã cache sẵn trong thư mục `bin`.

## 4. Kết quả (trong `out_dir`)

| File/thư mục | Nội dung |
|---|---|
| `asm/*` | Disassembly của libapp, đã gắn tên class/method/field khôi phục được |
| `objs.txt` | Dump toàn bộ Object trong Object Pool (dạng cây lồng nhau) |
| `pp.txt` | Toàn bộ Dart object trong pool |
| `blutter_frida.js` | Script mẫu để hook runtime bằng Frida |

## 5. Tự đặt tên (rename) theo ý mình

- Sửa trực tiếp trong các file `.asm` bằng text editor (chỉ là text, không ảnh hưởng gì).
- Hoặc import output vào **Ghidra/IDA** để rename tương tác (chuột phải → Rename), lưu project để làm dần.

## Lưu ý

- Nếu app bị **obfuscate** lúc build (`--obfuscate`), Blutter sẽ dịch được ít hàm hơn nhiều so với bản không obfuscate.
- Nếu không chạy từ "x64 Native Tools Command Prompt", build C++ (bước build Dart runtime) sẽ lỗi do thiếu `cl.exe` trong PATH — đây là lỗi hay gặp nhất.
