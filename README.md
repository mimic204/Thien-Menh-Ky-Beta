# Thiên Mệnh Ký · 0.4.0

Game nhập vai tu tiên 2D pixel art cho **Windows 10/11, 64-bit**. Bản này có đủ mọi tính năng hiện có, kể cả chơi online và sạp ký gửi.

**[Tải bản 0.4.0 cho Windows · 429 MB](https://github.com/mimic204/Thien-Menh-Ky-Beta/releases/download/v0.4.0/Thien-Menh-Ky-v0.4.0-Windows-x64.zip)** · [Trang phát hành](https://github.com/mimic204/Thien-Menh-Ky-Beta/releases/tag/v0.4.0) · [Báo lỗi](https://github.com/mimic204/Thien-Menh-Ky-Beta/issues)

## Cài đặt

1. Tải file ZIP ở trên. Mục **Source code** trên trang phát hành chỉ chứa tài liệu này.
2. Nhấp chuột phải vào ZIP, chọn **Extract All… / Giải nén tất cả…**. Đừng chạy game ngay trong file nén.
3. Mở **Thien-Menh-Ky.exe**. Nếu Windows hiện “Windows protected your PC”, chọn **More info** rồi **Run anyway**; thông báo này có vì game chưa có chữ ký số.
4. Đăng ký tài khoản để chơi online, hoặc bấm **Chơi offline**.

Game không cần cài thêm gì. Các phím điều khiển ghi trong `HUONG-DAN.txt` đi kèm.

## Chơi cùng nhau

Mở game, đăng ký hoặc đăng nhập, rồi bấm **Chơi online**. Game tự tìm máy chủ chung, tối đa 10 người cùng lúc, và mã hóa đường truyền. Nút **Máy chủ** ở màn đăng nhập cho biết máy chủ đang Online hay Offline. Mọi người nên dùng cùng một bản.

Máy chủ chung chỉ có khi người vận hành đang mở máy. Nếu chưa có địa chỉ máy chủ chung, game mở một máy chủ riêng trên máy bạn và bạn chơi một mình. Bạn cũng có thể tự mở máy chủ cho nhóm bằng `May-chu.cmd`, theo `HUONG-DAN.txt`.

Đừng dùng lại mật khẩu của tài khoản khác.

## Có gì mới trong 0.4.0

- Di chuyển và chém nhạy hơn: chạy, dừng tức thì, vừa chạy hoặc nhảy vừa chém.
- Boss mới cho người mới chơi: Thạch Nhũ Vương, trong hang dưới làng. Xích Diệm Hồ có lớp giáp lửa phải phá.
- Hai thử thách thật cho Ấn Phù Vân và Phá kiếm trận.
- Chọn máy chủ và xem máy chủ đang Online hay Offline.
- Ba nhân vật mẫu có hình HD khi vận chiêu và cưỡi thú; bộ chân dung mới.
- Máy chủ đi kèm chặn người chưa đăng nhập, kể cả khi mở qua đường hầm.

## Từ bản cũ lên 0.4.0

- Giải nén vào thư mục mới. Nhân vật và tài khoản đã lưu trên máy vẫn còn.
- Muốn sao lưu, thoát game rồi chép hai thư mục `%APPDATA%\VanKiem_Beta` và `%LOCALAPPDATA%\VanKiem_Beta`.

## Kiểm tra file tải về

```powershell
Get-FileHash .\Thien-Menh-Ky-v0.4.0-Windows-x64.zip -Algorithm SHA256
```

SHA-256: `c7549589dd11e91de7095a8455546552aa568ac629f0619d59baaf6b34d0ee91`

## Bản quyền

Bản quyền © 2026 An Hoang. Bảo lưu mọi quyền. Xem [LICENSE.txt](LICENSE.txt). Godot Engine, Python và phông chữ đi kèm có giấy phép riêng, nằm trong thư mục `GHI-CONG` của gói game.
