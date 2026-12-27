# Thiên Mệnh Ký · Beta 2

Game nhập vai tu tiên 2D pixel art cho **Windows 10/11, 64-bit**. Bản này có đủ mọi tính năng hiện có, kể cả chơi online và sạp ký gửi.

**[Tải Beta 2 cho Windows · 256 MB](https://github.com/mimic204/Thien-Menh-Ky-Beta/releases/download/v0.1.0-beta.2/Thien-Menh-Ky-v0.1.0-beta.2-Windows-x64.zip)** · [Trang phát hành](https://github.com/mimic204/Thien-Menh-Ky-Beta/releases/tag/v0.1.0-beta.2) · [Báo lỗi](https://github.com/mimic204/Thien-Menh-Ky-Beta/issues)

## Cài đặt

1. Tải file ZIP ở trên. Mục **Source code** trên trang phát hành chỉ chứa tài liệu này.
2. Nhấp chuột phải vào ZIP, chọn **Extract All… / Giải nén tất cả…**. Đừng chạy game ngay trong file nén.
3. Mở **Thien-Menh-Ky.exe**. Nếu Windows hiện “Windows protected your PC”, chọn **More info** rồi **Run anyway**; thông báo này có vì game chưa có chữ ký số.
4. Đăng ký tài khoản để chơi online, hoặc bấm **Chơi offline**.

Game không cần cài thêm gì. Các phím điều khiển ghi trong `HUONG-DAN.txt` đi kèm.

## Chơi cùng nhau

Mở game, đăng ký hoặc đăng nhập, rồi bấm **Chơi online**. Game tự tìm máy chủ chung, tối đa 10 người cùng lúc, và mã hóa đường truyền. Mọi người cần dùng cùng một bản: Beta 1 không vào chung với Beta 2 được.

Máy chủ chung chỉ có khi người vận hành đang mở máy. Nếu chưa có địa chỉ máy chủ chung, game mở một máy chủ riêng trên máy bạn và bạn chơi một mình. Bạn cũng có thể tự mở máy chủ cho nhóm bằng `May-chu.cmd`, theo `HUONG-DAN.txt`.

Đừng dùng lại mật khẩu của tài khoản khác.

## Từ Beta 1 lên Beta 2

- Giải nén Beta 2 vào thư mục mới. Nhân vật Beta 1 vẫn còn trên máy.
- Nhân vật trên máy chủ chung là nhân vật mới. Muốn chơi tiếp nhân vật Beta 1, tạo file `may-chu.txt` cạnh game, bên trong ghi `127.0.0.1`. Xóa file đó để vào lại máy chủ chung.
- Muốn sao lưu, thoát game rồi chép hai thư mục `%APPDATA%\VanKiem_Beta` và `%LOCALAPPDATA%\VanKiem_Beta`.

## Kiểm tra file tải về

```powershell
Get-FileHash .\Thien-Menh-Ky-v0.1.0-beta.2-Windows-x64.zip -Algorithm SHA256
```

SHA-256: `22b071025175a6e3449063a5608d8d334f16b36366ab6b0e3d17f7622628123b`

## Bản quyền

Bản quyền © 2026 An Hoang. Bảo lưu mọi quyền. Xem [LICENSE.txt](LICENSE.txt). Godot Engine, Python và phông chữ đi kèm có giấy phép riêng, nằm trong thư mục `GHI-CONG` của gói game.
