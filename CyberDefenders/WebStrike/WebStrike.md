# WebStrike

**Nguồn:** `N05_LAB3.pdf`  
**Người thực hiện:** Nhóm N05

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 19 của N05_LAB3.pdf -->

Bài tập 3: WebStrike Lab  Link:  Blue team CTF Challenges | WebStrike

**Scenario:** A suspicious file was identified on a company web server, raising alarms  within the intranet. The Development team flagged the anomaly, suspecting potential  malicious activity. To address the issue, the network team captured critical network  traffic and prepared a PCAP file for review.

Your task is to analyze the provided PCAP file to uncover how the file appeared and  determine the extent of any unauthorized activity.

## Câu 1: Identifying the geographical origin of the attack facilitates the implementation of  geo-blocking measures and the analysis of threat intelligence. From which city did the  attack originate?

**Đáp án:** TianJin

![Minh chứng trang 19, ảnh 1](images/page-19-image-001.png)


<!-- Trang 20 của N05_LAB3.pdf -->

![Minh chứng trang 20, ảnh 2](images/page-20-image-002.png)

**Cách làm:** Mở file PCAP đã được cung cấp, filter “http.request.method == GET”, quan  sát thấy chỉ có địa chỉ IP 117.11.88.124 liên tục gửi request với endpoint nhạy cảm như  /admin, /admin/uploads đến IP target.

Truy cập đến https://ipgeolocation.io/ nhằm truy vấn thông tin địa chỉ IP này, ta thấy  địa điểm nằm ở Tianjin, China.

![Minh chứng trang 20, ảnh 3](images/page-20-image-003.png)

## Câu 2: Knowing the attacker's User-Agent assists in creating robust filtering rules.  What's the attacker's Full User-Agent?

**Đáp án:** Mozilla/5.0 (X11; Linux x86_64; rv:109.0) Gecko/20100101 Firefox/115.0

![Minh chứng trang 20, ảnh 4](images/page-20-image-004.png)


<!-- Trang 21 của N05_LAB3.pdf -->

![Minh chứng trang 21, ảnh 5](images/page-21-image-005.png)

Mở gói tin 73 lên, ta quan sát được trường User-Agent như đáp án.

## Câu 3: We need to determine if any vulnerabilities were exploited. What is the name of  the malicious web shell that was successfully uploaded?

**Đáp án:** image.jpg.php

![Minh chứng trang 21, ảnh 6](images/page-21-image-006.png)

Filter “http.request.method == POST” để tìm xem attacker gửi dữ liệu đến server có vul  gì

![Minh chứng trang 21, ảnh 7](images/page-21-image-007.png)


<!-- Trang 22 của N05_LAB3.pdf -->

![Minh chứng trang 22, ảnh 8](images/page-22-image-008.png)

Ở gói tin 63, nhấn follow - HTTP Stream. Quan sát thấy attacker đã upload 1 file php  với tên image.jpg.php -> đáp án cần tìm.

## Câu 4: Identifying the directory where uploaded files are stored is crucial for locating  the vulnerable page and removing any malicious files. Which directory is used by the  website to store the uploaded files?

**Đáp án:** /reviews/uploads/

![Minh chứng trang 22, ảnh 9](images/page-22-image-009.png)

Filter “http.request.uri == “image.jpg.php”, ta thấy, đường dẫn  /reviews/uploads/image.jpg.php dùng để chứa file mã độc đã upload.


<!-- Trang 23 của N05_LAB3.pdf -->

![Minh chứng trang 23, ảnh 10](images/page-23-image-010.png)

## Câu 5: Which port, opened on the attacker's machine, was targeted by the malicious  web shell for establishing unauthorized outbound communication?

**Đáp án:** 8080

![Minh chứng trang 23, ảnh 11](images/page-23-image-011.png)

![Minh chứng trang 23, ảnh 12](images/page-23-image-012.png)

Mở TCP Stream của packet 63, quan sát thấy reverse shell connect đến máy attacker với  port 8080


<!-- Trang 24 của N05_LAB3.pdf -->

![Minh chứng trang 24, ảnh 13](images/page-24-image-013.png)

## Câu 6: Recognizing the significance of compromised data helps prioritize incident  response actions. Which file was the attacker attempting to exfiltrate?

**Đáp án:**  passwd

![Minh chứng trang 24, ảnh 14](images/page-24-image-014.png)


<!-- Trang 25 của N05_LAB3.pdf -->

![Minh chứng trang 25, ảnh 15](images/page-25-image-015.png)

Filter packet với tcp.dstport == 8080. Mở TCP Stream, lướt xuống dưới cùng, ta thấy  attacker đang cố gắng truy cập đến /etc/passwd.

![Minh chứng trang 25, ảnh 16](images/page-25-image-016.png)
