# Exfiltration DNS

**Nguồn:** `NT334_NHOM8_CTF(1).pdf`  
**Người thực hiện:** Phùng Ngọc Thi

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 43 của NT334_NHOM8_CTF(1).pdf -->

Exfiltration DNS

![Minh chứng trang 43, ảnh 1](images/page-43-image-001.png)

## Đề bài

Challene yêu cầu tìm dữ liệu đã bị đánh cắp và gửi ra ngoài qua các truy vấn DNS.

Challge cung cấp file pcap: ch21.pcap

## Phân tích

Sử dụng wireshark để phân tích:


<!-- Trang 44 của NT334_NHOM8_CTF(1).pdf -->

![Minh chứng trang 44, ảnh 2](images/page-44-image-002.png)

Toàn bộ file ch21.pcap chỉ chứa 156 gói DNS qua UDP,không có giao thức nào khác, nên dữ

liệu bị đánh cắp chắc chắn nằm trong các truy vấn/phản hồi của DNS.

![Minh chứng trang 44, ảnh 3](images/page-44-image-003.png)

Trong ảnh, dữ liệu đang được gửi qua các truy vấn DNS tới tên miền: jz-n-bs.local. Phần

subdomain là các chuỗi hex. Máy 192.168.56.101 gửi dữ liệu ra ngoài, còn 192.168.56.1 là

máy chủ DNS trả lời. Vì vậy chỉ cần lấy các DNS query từ 192.168.56.101

Dùng tshark để trích xuất các tên miền

Lệnh tshark lấy các DNS query do máy 192.168.56.101 gửi đi, loại bỏ DNS response để tránh

trùng dữ liệu. Trường dns.qry.name (http://dns.qry.name) chứa toàn bộ tên miền được truy vấn,

bao gồm phần subdomain hex mang dữ liệu và hậu tố jz-n-bs.local.

![Minh chứng trang 44, ảnh 4](images/page-44-image-004.png)

Sau khi loại bỏ hậu tố tên miền và giải mã hex, lệnh file chưa nhận diện được data.bin vì dữ

liệu vẫn còn chứa header của DNS tunnel. Tuy nhiên, strings cho thấy các chunk đặc trưng

của PNG như IHDR, bKGD, pHYs, tIME, tEXt và IDAT. Ngoài ra còn xuất hiện dòng Created

with GIMP, chứng tỏ dữ liệu bị exfiltrate là một ảnh PNG được tạo bằng GIMP


<!-- Trang 45 của NT334_NHOM8_CTF(1).pdf -->

![Minh chứng trang 45, ảnh 5](images/page-45-image-005.png)

Dùng script python để loại bỏ header và khôi phục PNG.

![Minh chứng trang 45, ảnh 6](images/page-45-image-006.png)

Mỗi DNS query chứa 18 ký tự hex đầu tiên là header của DNS tunnel, tương ứng 9 byte.

Script loại bỏ phần header này khỏi từng query, ghép các phần payload còn lại theo thứ tự,

giải mã hex và tìm chữ ký PNG 89 50 4E 47 0D 0A 1A 0A. Chữ ký PNG bắt đầu tại offset 8.

Sau khi cắt dữ liệu từ vị trí này đến chunk IEND, ta thu được file recovered.png có kích


<!-- Trang 46 của NT334_NHOM8_CTF(1).pdf -->

thước 6929 byte.

Mở file ảnh:

```text
explorer.exe recovered.png
```

![Minh chứng trang 46, ảnh 7](images/page-46-image-007.png)

**Đáp án:**  FLAG{ExF1ltr4tion_15-s0_Bl4ck}
