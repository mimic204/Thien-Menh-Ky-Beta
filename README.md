# Thiên Mệnh Ký · Beta 1

Game nhập vai tu tiên 2D pixel art cho **Windows 64-bit**.

**[Tải game cho Windows · 292 MB](https://github.com/mimic204/Thien-Menh-Ky-Beta/releases/download/v0.1.0-beta.1/Thien-Menh-Ky-v0.1.0-beta.1-Windows-x64.zip)** · [Trang phát hành](https://github.com/mimic204/Thien-Menh-Ky-Beta/releases/tag/v0.1.0-beta.1) · [Báo lỗi](https://github.com/mimic204/Thien-Menh-Ky-Beta/issues)

## Cài đặt và chơi lần đầu

1. Bấm **Tải game cho Windows** ở trên. Nếu tải từ trang phát hành, mở mục **Assets** và chọn `Thien-Menh-Ky-v0.1.0-beta.1-Windows-x64.zip`. Mục **Source code** chỉ chứa tài liệu của kho.
2. Chuẩn bị khoảng **700 MB trống** để giữ cả tệp tải về và thư mục đã giải nén. Nhấp chuột phải vào ZIP, chọn **Extract All… / Giải nén tất cả…** rồi chọn thư mục bạn có quyền ghi.
3. Mở thư mục vừa giải nén. Kiểm tra `Thien-Menh-Ky.exe` và `Thien-Menh-Ky.pck` nằm cạnh nhau. Giữ nguyên các thư mục `runtime`, `exchange` và các tệp đi kèm.
4. Nhấp đúp **Thien-Menh-Ky.exe** rồi chọn **Chơi offline**. Bạn có thể chơi ngay mà không cần cài Godot, Python hay đăng ký tài khoản.
5. Tạo nhân vật, chọn **1 linh căn** và **3 thiên phú** rồi bấm **Bắt đầu**. Khi vào Đào Hoa Thôn, đến gần Lão sư và nhấn **F** để tương tác.

Muốn mở game từ màn hình chính, hãy tạo lối tắt đến tệp EXE để giữ nguyên vị trí các tệp game.

## Điều khiển

| Phím | Thao tác |
| --- | --- |
| A / D | Di chuyển trái / phải |
| Space | Nhảy |
| J | Chém |
| K | Lướt |
| F | Tương tác |
| X | Mở hành lý |

<a id="choi-online"></a>

## Chơi online với máy chủ của nhóm phát triển

**[Tải may-chu.crt](https://github.com/mimic204/Thien-Menh-Ky-Beta/releases/download/v0.1.0-beta.1/may-chu.crt)** · Chứng chỉ dành riêng cho máy chủ của nhóm phát triển. Bạn cần nhận thêm địa chỉ IP hoặc tên miền từ người vận hành máy chủ khi máy chủ mở.

1. Thoát game. Tải tệp ở trên rồi **chép vào thư mục có `Thien-Menh-Ky.exe`**. Không cần mở tệp hoặc cài chứng chỉ vào Windows.
2. Ngay trong thư mục đó, tạo tệp văn bản tên `may-chu.txt`. Bật hiển thị phần mở rộng tệp để tránh đặt nhầm thành `may-chu.txt.txt`.
3. Dán **chỉ địa chỉ máy chủ** vào dòng đầu tiên, ví dụ `192.168.1.10` nếu chơi trong cùng mạng nhà. Thay địa chỉ ví dụ bằng địa chỉ thật do chủ máy cung cấp. Bỏ tiền tố https, số cổng và dấu gạch chéo. Lưu tệp.
4. Mở `Thien-Menh-Ky.exe`, chọn **Đăng ký tài khoản** nếu lần đầu chơi trên máy chủ này, sau đó đăng nhập. Nếu đã lưu phiên, chọn **Chơi online**.

Các tệp cần nằm cùng thư mục như sau

```text
Thien-Menh-Ky.exe
Thien-Menh-Ky.pck
may-chu.crt
may-chu.txt
```

**Nếu không kết nối được**, kiểm tra máy chủ có đang mở, địa chỉ có truy cập được từ mạng của bạn và chứng chỉ có đúng máy chủ không. Địa chỉ LAN chỉ dùng trong mạng tương ứng. Kết nối qua Internet chưa được xác minh.

SHA-256 của tệp `may-chu.crt` là `6898fda45a727e3e69e13a80a392773aacd52b23a16cd753fa20896763a749aa`.

## Chơi thử cùng người khác

- **Hai cửa sổ trên cùng máy** — chạy `Cho-2-nguoi.cmd` trong thư mục đã giải nén. Giữ cửa sổ lệnh mở khi chơi.
- **Máy chủ riêng** — người tạo máy chủ chạy `May-chu.cmd` và làm theo hướng dẫn trong cửa sổ lệnh. Nếu tự mở máy chủ, hãy gửi riêng cho người chơi tệp `may-chu.crt` do máy của bạn tạo cạnh EXE và địa chỉ hiển thị trong cửa sổ máy chủ. Chứng chỉ trên GitHub chỉ dùng cho máy chủ của nhóm phát triển. Đừng gửi khóa riêng hay thư mục dữ liệu tài khoản cho người khác.
- Máy chủ đã được thử cục bộ. Kết nối qua Internet chưa được xác minh.

## Sao lưu và cập nhật

1. Thoát game và dừng máy chủ nếu đang chạy.
2. Nhấn **Win + R**, nhập `%APPDATA%\VanKiem_Beta` rồi nhấn Enter. Sao chép thư mục này vào nơi riêng để sao lưu nhân vật. Làm tương tự với `%LOCALAPPDATA%\VanKiem_Beta` nếu thư mục này tồn tại.
3. Giải nén bản mới vào thư mục riêng và mở game kiểm tra nhân vật trước khi xóa bản cũ. Bản beta dùng dữ liệu riêng với bản preview.

## Xử lý sự cố

| Hiện tượng | Cách xử lý |
| --- | --- |
| Chỉ thấy README, không có EXE | Tải đúng ZIP Windows ở đầu trang. |
| Báo thiếu PCK hoặc DLL | Giải nén lại toàn bộ ZIP. Chạy EXE từ thư mục đã giải nén. |
| Không vào được online | Chọn **Chơi offline** để chơi ngay. Nếu có máy chủ riêng, kiểm tra máy chủ đang chạy và thông tin kết nối do chủ máy chủ cung cấp. |
| Vẫn không mở được | [Tạo báo lỗi](https://github.com/mimic204/Thien-Menh-Ky-Beta/issues/new) kèm phiên bản Windows, tên card đồ họa, các bước xảy ra lỗi và ảnh thông báo. Che thông tin cá nhân, không đăng mật khẩu hay tệp phiên đăng nhập. |

## Kiểm tra tệp tải về

Trong thư mục chứa ZIP, mở PowerShell rồi chạy

```powershell
Get-FileHash .\Thien-Menh-Ky-v0.1.0-beta.1-Windows-x64.zip -Algorithm SHA256
```

SHA-256 của bản này là `086eb0e583086f637faefcb60476acb868581dccfbc5acb36a9c4d10849ef79a`.

Tệp hướng dẫn trong ZIP còn ghi “thử nội bộ” từ đợt kiểm thử trước. Bản beta này mở cho mọi người tải và chơi. Quyền sử dụng và giấy phép thành phần được ghi trong `LICENSE.txt` và `THIRD_PARTY_NOTICES.txt` đi kèm.
