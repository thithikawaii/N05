# Active Directory GPO

**Nguồn:** `NT334_NHOM8_CTF(1).pdf`  
**Người thực hiện:** Phùng Ngọc Thi

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 31 của NT334_NHOM8_CTF(1).pdf -->

## Active Directory - GPO

Challenge yêu cầu tìm mật khẩu của tài khoản administrator trong ảnh chụp lưu lượng mạng

lúc máy trạm thuộc Active Directory khởi động.

Điểm yếu nằm ở cơ chế Group Policy Preferences (GPP) cũ của Windows. Khi quản trị viên

tạo tài khoản qua Group Policy, mật khẩu được lưu trong file Groups.xml trên SYSVOL dưới

dạng thuộc tính: cpassword="…". Chuỗi cpassword này không phải mật khẩu gốc, mà đã

được mã hóa AES. Tuy nhiên Microsoft từng công bố khóa AES dùng để mã hóa, nên bất kỳ

ai đọc được Groups.xml cũng có thể giải mã và lấy mật khẩu thật. Đây là lỗ hổng MS14-025.

![Minh chứng trang 31, ảnh 1](images/page-31-image-001.png)

Công cụ sử dụng


<!-- Trang 32 của NT334_NHOM8_CTF(1).pdf -->

Wireshark: phân tích file capture mạng.

Cyberchef: giải mã thuộc tính cpassword của Group Policy Preferences.

Cách làm:

Mở file ch12.pcap bằng Wireshark và lọc lưu lượng SMB. Khi máy trạm thuộc Active

Directory khởi động, nó cần đọc các chính sách nhóm từ Domain Controller. Các file

chính sách này nằm trong thư mục dùng chung SYSVOL, và máy trạm truy cập SYSVOL

thông qua SMB.:

![Minh chứng trang 32, ảnh 2](images/page-32-image-002.png)

Đây là file cấu hình GPO dùng để tạo hoặc cập nhật tài khoản người dùng local.Xuất file

này bằng File → Export Objects → SMB, sau đó mở nội dung Groups.xml.

![Minh chứng trang 32, ảnh 3](images/page-32-image-003.png)

Quan sát thấy phần cpassword được mã hóa, thực hiện giải mã bằng cyberchef


<!-- Trang 33 của NT334_NHOM8_CTF(1).pdf -->

![Minh chứng trang 33, ảnh 4](images/page-33-image-004.png)

Sau khi lấy được cpassword của tài khoản Administrateur từ Groups.xml,thực hiện đưa

chuỗi này vào CyberChef để giải mã. Recipe gồm ba thao tác: From Base64 để chuyển

chuỗi Base64 thành dữ liệu nhị phân, AES Decrypt ở chế độ CBC với khóa AES cố định

của Group Policy Preferences và IV toàn số 0, cuối cùng là Decode text với encoding

UTF-16LE để chuyển dữ liệu sau giải mã thành văn bản đọc được. Đây là công thức

khóa cố định AES256 được microsoft công bố dành cho GPO.

Đáp án:  TuM@sTrouv3
