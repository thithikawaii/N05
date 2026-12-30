# T1595

**Nguồn:** `N05_LAB3.pdf`  
**Người thực hiện:** Nhóm N05

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---


<!-- Trang 1 của N05_LAB3.pdf -->

Bài tập 1: T1595 Lab  Link:  Blue team CTF Challenges | T1595

Scenario: Kẻ tấn công có thể thực hiện các hoạt động quét chủ động (Active Scanning)  nhằm thu thập thông tin phục vụ cho việc lựa chọn và xác định mục tiêu tấn công.  Trong quá trình này, kẻ tấn công chủ động gửi lưu lượng mạng đến hệ thống hoặc hạ  tầng của nạn nhân để thăm dò, thay vì chỉ thu thập thông tin một cách thụ động mà  không tương tác trực tiếp với mục tiêu.

Tùy vào loại thông tin cần thu thập, kẻ tấn công có thể sử dụng nhiều hình thức quét  khác nhau. Việc quét cũng có thể được thực hiện bằng nhiều phương pháp, chẳng hạn  như tận dụng các tính năng có sẵn của giao thức mạng như ICMP.

Thông tin thu được từ quá trình quét có thể giúp kẻ tấn công xác định các cơ hội để  thực hiện những hoạt động tiếp theo, bao gồm:

- Mở rộng hoạt động trinh sát: Tìm kiếm thông tin trên các website hoặc tên miền công  khai (Search Open Websites/Domains – T1593), hoặc tra cứu các cơ sở dữ liệu kỹ thuật  công khai (Search Open Technical Databases – T1596).

- Chuẩn bị tài nguyên phục vụ tấn công: Tự phát triển công cụ, hạ tầng hoặc năng lực  cần thiết (Develop Capabilities – T1587), hoặc tìm cách có được những công cụ và tài  nguyên sẵn có (Obtain Capabilities – T1588).

- Tìm cách xâm nhập ban đầu (Initial Access): Khai thác các dịch vụ truy cập từ xa  (External Remote Services – T1133) hoặc khai thác lỗ hổng trong những ứng dụng được  công khai trên Internet (Exploit Public-Facing Application – T1190).

![Minh chứng trang 1, ảnh 1](images/page-01-image-001.png)

Hình: Scenario

Câu 1: What is the Zero-tier network ID?


<!-- Trang 2 của N05_LAB3.pdf -->

![Minh chứng trang 2, ảnh 2](images/page-02-image-002.png)

Đáp án: 544aaeed1673158e

![Minh chứng trang 2, ảnh 3](images/page-02-image-003.png)

Cách làm: Lab cung cấp sẵn file pcapng.

Mở file

![Minh chứng trang 2, ảnh 4](images/page-02-image-004.png)

Chọn mục Statistics - Capture File Properties


<!-- Trang 3 của N05_LAB3.pdf -->

![Minh chứng trang 3, ảnh 5](images/page-03-image-005.png)

Sẽ thấy mã số ID ZeroTier1. ZeroTier Network ID là một mã định danh duy nhất dùng  để xác định một mạng LAN ảo (Virtual Network) được tạo trên ZeroTier.

Câu 2: What is the size of ARP packets in bytes?

Đáp án: 9184

![Minh chứng trang 3, ảnh 6](images/page-03-image-006.png)


<!-- Trang 4 của N05_LAB3.pdf -->

![Minh chứng trang 4, ảnh 7](images/page-04-image-007.png)

Chọn mục Statistics - Protocol Hierarchy Statistics để quan sát size của ARP.

Câu 3: What is the address that sent the most packets?

Đáp án: 243.208.197.200

![Minh chứng trang 4, ảnh 8](images/page-04-image-008.png)

Cách làm: Vào Conversations, ở mục IPv4 nhấn vào chổ Packet để xem số gói tin được  gửi từ cao đến thấp, quan sát địa chỉ IP nào gửi nhiều gói tin nhất.

![Minh chứng trang 4, ảnh 9](images/page-04-image-009.png)

Câu 4: What is the City of the IP is connected to in the Philippines?

Đáp án: La Trinidad


<!-- Trang 5 của N05_LAB3.pdf -->

![Minh chứng trang 5, ảnh 10](images/page-05-image-010.png)

![Minh chứng trang 5, ảnh 11](images/page-05-image-011.png)

Cách làm: Vào Statistics - Endpoint: Tìm thành phố thuộc Philippines.

Câu 5:  How many DHCP Discover messages are in the PCAPNG file?

Đáp án: 27

![Minh chứng trang 5, ảnh 12](images/page-05-image-012.png)

![Minh chứng trang 5, ảnh 13](images/page-05-image-013.png)

Câu 6: What is the "Target MAC address" for packet 37?


<!-- Trang 6 của N05_LAB3.pdf -->

Đáp án: 0e:9d:89:55:b2:02

![Minh chứng trang 6, ảnh 14](images/page-06-image-014.png)

![Minh chứng trang 6, ảnh 15](images/page-06-image-015.png)

Câu 7: How many ARP reply packets are present in the PCAPNG file?

Đáp án: 164

![Minh chứng trang 6, ảnh 16](images/page-06-image-016.png)


<!-- Trang 7 của N05_LAB3.pdf -->

![Minh chứng trang 7, ảnh 17](images/page-07-image-017.png)

Câu 8: What is the time packet 55 sent?

Đáp án: 2022-06-25  04:29

![Minh chứng trang 7, ảnh 18](images/page-07-image-018.png)

![Minh chứng trang 7, ảnh 19](images/page-07-image-019.png)

Câu 9: What is the range of the targeted network IP addresses?

Đáp án: 192.168.196.0/24

![Minh chứng trang 7, ảnh 20](images/page-07-image-020.png)


<!-- Trang 8 của N05_LAB3.pdf -->

![Minh chứng trang 8, ảnh 21](images/page-08-image-021.png)

Câu 10: What are the port numbers targeted by the attacker?

Đáp án: 445,1433

![Minh chứng trang 8, ảnh 22](images/page-08-image-022.png)

![Minh chứng trang 8, ảnh 23](images/page-08-image-023.png)

Câu 11: What is the country where the attacker is located?

Đáp án: Slovakia

![Minh chứng trang 8, ảnh 24](images/page-08-image-024.png)


<!-- Trang 9 của N05_LAB3.pdf -->

![Minh chứng trang 9, ảnh 25](images/page-09-image-025.png)

Câu 12: What is the name of the Threat Actor with which this technique is associated?

Đáp án: apt28

![Minh chứng trang 9, ảnh 26](images/page-09-image-026.png)

![Minh chứng trang 9, ảnh 27](images/page-09-image-027.png)
