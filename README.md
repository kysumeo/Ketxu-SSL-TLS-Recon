# Ketxu SSL/TLS Recon
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d69f429f-528a-4828-b55c-ec1781f36d4a" />

[![Download Latest Release](https://img.shields.io/badge/Download-Latest%20Release-00ff41?style=for-the-badge&logo=github)](https://github.com/kysumeo/Ketxu-SSL-TLS-Recon/releases/latest)

**Ketxu SSL/TLS Recon** là công cụ desktop nhỏ gọn cho Windows giúp kiểm tra nhanh tình trạng bảo mật HTTPS/TLS của bất kỳ website nào — đặc biệt tập trung phát hiện nguy cơ bị **Google Chrome chặn toàn màn hình từ 15/03/2027** (chính sách ngừng tin tưởng CA dùng khóa ECDSA P-256).

Ứng dụng được thiết kế theo phong cách **Pure DOS / Hacker Terminal** kèm hiệu ứng gõ lệnh, âm thanh và cảnh báo trực quan, đồng thời có thể chuyển nhanh sang chế độ tra cứu tức thì chỉ bằng một phím bấm.

---

## Tính năng chính

* **Kiểm tra Chrome P-256 CA Distrust:** Phân tích toàn bộ chuỗi chứng chỉ (Certificate Chain) để phát hiện Root CA hoặc Intermediate CA đang sử dụng khóa `ECDSA P-256` sẽ bị Chrome chặn từ 15/03/2027.
* **Kiểm tra thời hạn chứng chỉ SSL:** Hiển thị số ngày còn lại, ngày cấp, ngày hết hạn và cảnh báo sớm khi chứng chỉ sắp hết hạn.
* **Dò phiên bản giao thức TLS (1.0 / 1.1 / 1.2 / 1.3):** Gửi gói tin bắt tay độc lập để phát hiện server còn bật TLS 1.0/1.1 lỗi thời hay đã hỗ trợ chuẩn TLS 1.3 mới nhất.
* **Kiểm tra mã hóa hậu lượng tử (Post-Quantum):** Gửi gói tin `ClientHello` kiểm tra hỗ trợ thuật toán trao đổi khóa lai `X25519MLKEM768` (`0x11EC`).
* **Kiểm tra HSTS & Hạ tầng Server:** Phát hiện thiếu header `Strict-Transport-Security`, đọc thông tin `Server/CDN`, bộ mã hóa `Cipher Suite` và chuyển hướng (Redirect).
* **Liệt kê danh sách tên miền (SANs):** Trích xuất toàn bộ các tên miền/subdomain dùng chung chứng chỉ SSL.
* **Phân tích & Hướng dẫn khắc phục bằng tiếng Việt:** Giao diện 2 cột tách biệt — chọn mục nào bên trái, bên phải hiển thị giải thích ý nghĩa và câu lệnh/hướng dẫn sửa lỗi cụ thể (Nginx, Apache, Cloudflare...).

---

## Phím tắt & Chế độ sử dụng

| Phím tắt | Chức năng |
| :--- | :--- |
| `Enter` | Bắt đầu quét tên miền đang nhập |
| `F8` | Bật/Tắt chế độ **Hacker Animation** (tắt để chuyển sang chế độ tra cứu nhanh, không delay, không hiệu ứng âm thanh) |
| `F9` | Bật/Tắt nhạc nền (`BGM`) |
| `F11` | Chuyển đổi qua lại giữa **Full Screen** và chế độ cửa sổ nhỏ |
| `F10` / `ESC` | Thoát ứng dụng |

---

## Tải về & Cách dùng

* **Tải bản mới nhất tại đây:** [Ketxu SSL/TLS Recon (Latest Release)](https://github.com/kysumeo/Ketxu-SSL-TLS-Recon/releases/latest)
* **Hệ điều hành:** Windows 10 / 11 (tích hợp sẵn .NET Framework 4.8).
* **Không cần cài đặt:** Tải file `.exe` về và chạy trực tiếp. Nhập tên miền cần kiểm tra (ví dụ: `google.com`) rồi nhấn `Enter`.

---

## Lưu ý về cơ chế hoạt động

Công cụ chỉ thực hiện bắt tay mạng công khai (DNS, TLS Handshake cổng `443` và `HTTP HEAD`), hoàn toàn không can thiệp hay xâm nhập vào máy chủ mục tiêu.

---

## Tác giả & Bản quyền

* Phát triển bởi **@Kỹ sư Méo** (`Ketxu's Tools`).
* Phát hành miễn phí cho mục đích sử dụng cá nhân, học tập và kiểm tra hệ thống (Phi thương mại). Vui lòng giữ nguyên thông tin tác giả **@Kỹ sư Méo** khi chia sẻ lại.
