### Yêu cầu
* Raspberry Pi Zero 2W
* Camera RPi: kết nối thông qua cổng CSI
* Thẻ nhớ: ưu tiên thẻ nhớ SDHC trở lên, dung lượng > 8gb và class 10

### Cài đặt Raspberry Pi OS
Sử dụng Raspberry Pi Imager để cài đặt, tham khảo: https://raspberrypi.vn/huong-dan-cai-dieu-hanh-cho-raspberry-pi-2457.pi

Cài đặt Raspberry Pi OS Lite (64bit), và chọn sẵn tuỳ biến những yêu cầu quan trọng sau:
* Hostname: tên của máy, nên là tên khác biệt với các thiết bị còn lại trong mạng (VD: s4v-cam1.local). Địa chỉ này sẽ được sử dụng để dễ dàng truy cập đến thiết bị.
* Người dùng mặc định: Ghi nhớ tên tài khoản và mật khẩu.
* Wi-Fi: Đặt wifi và mật khẩu với mạng trong môi trường cài đặt, khi hệ điều hành khởi động sẽ tự động kết nối đến thông tin wifi được cung cấp. Qua đó mới có thể ssh đến thiết bị và tiếp tục thiết lập.
* Bật SSH với password authenication: Cần thiết để thiết lập từ xa.

### Đăng nhập vào hệ điều hành
Sau khi cài đặt RPi OS vào thẻ nhớ, gắn thẻ nhớ vào mạch, bật nguồn và đợi 5p, sau đó thử ssh vào mạch:
```bash
$ ssh username@s4v-cam1.local
```
Sau đó nhập mật khẩu của người dùng.

### Cài đặt USB Serial Gadget để điều khiển mà không cần phải kết nối tới mạng.

Trong terminal của RPi OS, nhập:
```bash
$ sudo nano /boot/firmware/config.txt
```
Đi xuống cuối file, thêm dòng ở cuối file sao cho giống như sau:
```
[all]
dtoverlay=dwc2,dr_mode=peripheral
```
Nhập Ctrl/Control + X để thoát, nhập Y khi được hỏi lưu và bấm enter để lưu file với đúng tên ban đầu.

Tương tự với file `/boot/firmware/cmdline.txt`, thêm dòng sau vào phía cuối của dãy dòng đầu tiên, không được phép xuống dòng:
```
modules-load=dwc2,g_cdc
```
Sau khi lưu file, nhập lệnh sau:
```bash
$ sudo systemctl enable getty@ttyGS0.service
```
Cuối cùng là tắt mạch:
```
$ sudo shutdown now
```
Sau khi mạch tắt hẳn, thay vì cấp nguồn qua cổng PWR IN, cấp thông qua cổng USB. Lúc này mạch sẽ nhận COM/Serial và hãy dùng PuTTY(Windows) hoặc `screen` (macOS/Linux) để kết nối với tốc độ `115200` baudrate:
```bash
$ screen /dev/cu.usbmodem1403 -k 115200
```
Để xác định các cổng serial mà hệ thống nhận được, trên macOS:
```bash
$ ls /dev/{tty,cu}.*
```
Trên linux:
```bash
$ ls /dev/{ttyS,ttyUSB}.*
```
Trên Windows, sử dụng Device Manager.
### Cài đặt RPi-WebRTC
Trên terminal, cài đặt `git`:
```bash
$ sudo apt update && sudo apt install git
```
Sau khi cài đặt `git`, tải repo này về:
```bash
$ git clone https://github.com/b4iterdev/nrc-camera-deploypackage.git
```
Sau đó cấp quyền thực thi cho file cài đặt:
```bash
$ chmod +x ./nrc-camera-deploypackage/setup.sh
```
Sau đó chạy file cài đặt:
```bash
$ sudo ./nrc-camera-deploypackage/setup.sh
```
Quá trình trên sẽ mất khoảng 15-30p tuỳ vào điều kiện mạng.