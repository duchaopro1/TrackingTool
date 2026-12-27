# TrackingTool: Sổ tay cá nhân

App một file HTML: to do list, lịch deadline, kế hoạch năm, thu chi và két mật khẩu.

## Cách dùng
Mở `index.html` bằng Chrome hoặc Edge. Dữ liệu lưu trên máy: trong trình duyệt và, nếu đã chọn thư mục, trong `du-lieu.json`.

## Phiên bản
- `index.html` là bản đang dùng; `versions/` giữ các bản cũ.
- Thay đổi từng bản ghi ở [CHANGELOG.md](CHANGELOG.md).
- Mỗi lần sửa: tăng `VER` và `VDATE` trong `index.html`, lưu thêm một bản vào `versions/`, ghi vào `CHANGELOG.md`. Giữ nguyên định dạng dữ liệu cũ.

## Lưu ý
Không đưa dữ liệu cá nhân lên git. `.gitignore` đã chặn `du-lieu.json` và các file sao lưu.
