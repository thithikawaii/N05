# MasterKee

**Nguồn:** `NT334_NHOM8_CTF(1).pdf`  
**Người thực hiện:** Phùng Ngọc Thi

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 11 của NT334_NHOM8_CTF(1).pdf -->

## MasterKee

![Minh chứng trang 11, ảnh 1](images/page-11-image-001.png)

Công cụ sử dụng

file: kiểm tra định dạng file.

strings: trích x

uất chuỗi ký tự từ memory dump.

grep: tìm kiếm và lọc các chuỗi đáng chú ý.

keepass-dump-extractor: khôi phục master password từ memory dump của KeePass.

Phân tích

Challenge cung cấp 2 file là MasterKee.DMP và Masterkee.kdbx

![Minh chứng trang 11, ảnh 2](images/page-11-image-002.png)

Kiểm tra định dạng file bằng dòng lệnh: file MasterKee.DMP Masterkee.kdbx. Kết quả cho

thấy file .DMP là Windows minidump, còn file .kdbx là KeePass password database.


<!-- Trang 12 của NT334_NHOM8_CTF(1).pdf -->

![Minh chứng trang 12, ảnh 3](images/page-12-image-003.png)

Tiếp theo, trích xuất các chuỗi Unicode UTF-16LE từ memory dump: strings -el

MasterKee.DMP > dump_unicode.txt

và tìm các chuỗi liên quan đến Keepass. Trong kết quả xuất hiện đường dẫn C:\Program

Files\KeePass Password Safe 2\KeePass.exe, điều này xác nhận memory dump được lấy từ

tiến trình KeePass.

![Minh chứng trang 12, ảnh 4](images/page-12-image-004.png)

Khai thác CVE-2023-32784

KeePass 2.x trước phiên bản 2.54 mắc lỗ hổng CVE-2023-32784. Khi người dùng nhập

master password, ô nhập mật khẩu SecureTextBoxEx để lại các chuỗi trung gian trong bộ

nhớ. Các chuỗi này có dạng:

●e

●●r

●●●e Here_Is_My_V3ry_S3cr3t_P4ssw0rd2024!

●●●●_

…

Vì vậy có thể khôi phục gần như toàn bộ master password từ memory dump, trừ ký tự đầu

tiên.


<!-- Trang 13 của NT334_NHOM8_CTF(1).pdf -->

Sử dụng keepass-dump-extractor để trích xuất các mật khẩu có thể khả thi: keepass-

dump-extractor MasterKee.DMP -f all > result.txt

cat result.txt

![Minh chứng trang 13, ảnh 5](images/page-13-image-005.png)

Và còn thiếu ký tự đầu tiên. Dựa vào cấu trúc câu tiếng Anh, ký tự còn thiếu nhiều khả năng

là H, tạo thành: Here_Is_My_V3ry_S3cr3t_P4ssw0rd2024!

Mở database KeePass

Sử dụng mật khẩu vừa khôi phục để mở Masterkee.kdbx bằng KeePassXC:

![Minh chứng trang 13, ảnh 6](images/page-13-image-006.png)

Flag:  RM{Upd4T3_KeEPas5_t0_2.54}
