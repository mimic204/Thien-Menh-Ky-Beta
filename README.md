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

## Chơi thử cùng người khác

- **Hai cửa sổ trên cùng máy** — chạy `Cho-2-nguoi.cmd` trong thư mục đã giải nén. Giữ cửa sổ lệnh mở khi chơi.
- **Máy chủ riêng** — người tạo máy chủ chạy `May-chu.cmd` và làm theo hướng dẫn trong cửa sổ lệnh. Gói tải không kèm địa chỉ máy chủ công cộng. Đừng gửi khóa riêng hay thư mục dữ liệu tài khoản cho người khác.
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
