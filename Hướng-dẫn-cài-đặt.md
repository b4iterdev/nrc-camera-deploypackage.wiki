### Yêu cầu:
* Raspberry Pi Zero 2W
* Camera RPi: kết nối thông qua cổng CSI
* Thẻ nhớ: ưu tiên thẻ nhớ SDHC trở lên, dung lượng > 8gb và class 10

### Cài đặt Raspberry Pi OS:
Sử dụng Raspberry Pi Imager để cài đặt, tham khảo: https://raspberrypi.vn/huong-dan-cai-dieu-hanh-cho-raspberry-pi-2457.pi

Cài đặt Raspberry Pi OS Lite (64bit), và chọn sẵn tuỳ biến những yêu cầu quan trọng sau:
* Hostname: tên của máy, nên là tên khác biệt với các thiết bị còn lại trong mạng (VD: s4v-cam1.local). Địa chỉ này sẽ được sử dụng để dễ dàng truy cập đến thiết bị.
* Wi-Fi: Đặt wifi và mật khẩu với mạng trong môi trường cài đặt, khi hệ điều hành khởi động sẽ tự động kết nối đến thông tin wifi được cung cấp. Qua đó mới có thể ssh đến thiết bị và tiếp tục thiết lập.
* Bật SSH với password authenication: Cần thiết để thiết lập từ xa.

