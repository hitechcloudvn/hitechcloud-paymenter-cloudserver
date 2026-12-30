<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Cloud Server cho Paymenter"></p>

# Showcase: HiTechCloud Cloud Server cho Paymenter

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Extension Paymenter bán Cloud Server của HiTechCloud: hoá đơn trả xong là đặt dịch vụ.

Tải về: [PowerPoint](hitechcloud-paymenter-cloudserver-vi.pptx) · [PDF](hitechcloud-paymenter-cloudserver-vi.pdf)

## Bán máy chủ đám mây ngay trên bảng đang dùng

| Trước đây | Với dự án này |
| --- | --- |
| Khách trả tiền xong vẫn phải chờ nhân viên đặt máy ở cổng khác | createServer tự đặt đơn và trả bằng số dư của bạn |
| Thanh toán lỗi dễ thành đặt trùng đơn | Chạy lại sau khi thanh toán lỗi chỉ trả hoá đơn còn mở |
| Khách phải gửi ticket để khởi động lại máy ảo | Nút bật, tắt, khởi động lại ở trang dịch vụ Paymenter |

## Extension Paymenter làm được gì

<img src="images/features-vi.png" alt="Đặt đơn khi trả lần đầu; Nút điều khiển máy ảo; Gia hạn theo hoá đơn; Nhập bằng artisan; Tạm ngưng thật; Nâng cấp và chấm dứt">

## Từ hoá đơn đã trả đến máy chủ chạy được

<img src="images/flow-vi.png" alt="Trả hoá đơn đầu → Đặt đơn và trả tiền → Bàn giao máy chủ → Trả hoá đơn gia hạn">

## Extension gồm những gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| HiTechCloudCloudserver.php | Lớp extension của nhóm này, dựa trên BaseServer |
| lib/ (release zip) | hitechcloud-paymenter-core, engine đại lý và SDK PHP kèm autoloader riêng |
| hitechcloud:import | Lệnh artisan: markup, làm tròn, tỷ giá, publish và chạy thử |
| RenewalListener | Listener của lõi trên Invoice\Paid để gia hạn dịch vụ |

## Cài lên Paymenter

1. Giải nén zip phát hành vào extensions/Servers/
2. Admin, Servers, New: chọn extension, OTE sandbox và token
3. Chạy hitechcloud:import với --dry-run, rồi chạy thật

```bash
cd /path/to/paymenter
unzip hitechcloud-paymenter-cloudserver-vX.Y.Z.zip \
  -d extensions/Servers/

# Admin > Servers > New, then:
php artisan hitechcloud:import cloudserver \
  --server=<server id> \
  --markup=1.2 --rounding=1000 \
  --currency=VND --dry-run
```

## Cần kiểm tra trước khi bán

- **Chưa chạy trọn luồng trong Paymenter.** Lời gọi API đã chạy trên OTE. Extension Storage dựng từ cùng lõi đã thử trong Paymenter 1.6.1
- **Chu kỳ cố định.** Plan phải dùng 1, 3, 6 tháng hoặc 1 đến 5 năm; chu kỳ khác bị từ chối trước khi đặt đơn
- **Yêu cầu.** Paymenter 1.6+, PHP 8.3+, tài khoản HiTechCloud có token cá nhân và đủ số dư
- **OTE chưa mô phỏng máy ảo.** Lệnh tạm ngưng nhận 501 ote_not_simulated và được báo là lỗi; chưa kiểm trên production

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-paymenter-cloudserver-vi.pdf)
