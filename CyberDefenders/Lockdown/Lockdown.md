# Lockdown

**Nguồn:** `N09_LAB05_BONUS2.pdf`  
**Người thực hiện:** Nhóm N05

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 1 của N09_LAB05_BONUS2.pdf -->

## LOCKDOWN LAB

Link: Blue team CTF Challenges | Lockdown

**Scenario:** TechNova Systems’ SOC has detected suspicious outbound traffic from a  public-facing IIS server in its cloud platform—activity suggestive of a web-shell  drop and covert connections to an unknown host.  As the forensic examiner, you have three critical artefacts in hand: a PCAP  capturing the initial traffic, a full memory image of the server, and a malware  sample recovered from disk. Reconstruct the intrusion and all of the attacker’s  activities so TechNova can contain the breach and strengthen its defenses.

## Câu 1:

![Minh chứng trang 1, ảnh 1](images/page-01-image-001.png)

**Đáp án:** 10.0.2.4

![Minh chứng trang 1, ảnh 2](images/page-01-image-002.png)

Trong phần conversation ở Wireshark, nhận thấy địa chỉ IP 10.0.2.4 (nghi ngờ  flooding) liên tục gửi gói tin đến địa chỉ 10.0.2.15 (IIS server) (6007 packet)

## Câu 2:

![Minh chứng trang 1, ảnh 3](images/page-01-image-003.png)

**Đáp án:** nmap


<!-- Trang 2 của N09_LAB05_BONUS2.pdf -->

![Minh chứng trang 2, ảnh 4](images/page-02-image-004.png)

Quan sát thấy khi filter http.request.method == GET, có gói tin hiện uri có chứa  nmap - một nền tảng scan target.

## Câu 3:

![Minh chứng trang 2, ảnh 5](images/page-02-image-005.png)

**Đáp án:** \\10.0.2.15\Documents, \\10.0.2.15\IPC$  filter smb2 trên thanh tìm kiếm để quan sát smb traffic

![Minh chứng trang 2, ảnh 6](images/page-02-image-006.png)

![Minh chứng trang 2, ảnh 7](images/page-02-image-007.png)

Lọc lưu lượng SMB2 để lấy các Tree Connect Request. Vì SMB client phải gửi Tree  Connect Request chứa đường dẫn UNC đầy đủ trước khi truy cập share, hai  đường dẫn này chính là hai share đầu tiên kẻ xâm nhập dò trên máy IIS.


<!-- Trang 3 của N09_LAB05_BONUS2.pdf -->

## Câu 4:

![Minh chứng trang 3, ảnh 8](images/page-03-image-008.png)

**Đáp án:** shell.aspx

![Minh chứng trang 3, ảnh 9](images/page-03-image-009.png)

Trong lưu lượng SMB2 từ 10.0.2.4 tới máy IIS 10.0.2.15, frame 2783 là Create  Request cho shell.aspx, frame 3505 là Write Request ghi 1.015.024 byte tại offset 0,  sau đó file được đóng ở frame 3509–3510. Kích thước ghi khớp kích thước  shell.aspx xuất hiện trong directory listing /Documents/, và file này sau đó được  gọi qua HTTP. Vì vậy payload mà kẻ tấn công tải lên là shell.aspx

## Câu 5:

![Minh chứng trang 3, ảnh 10](images/page-03-image-010.png)

**Đáp án:** 4443

![Minh chứng trang 3, ảnh 11](images/page-03-image-011.png)

Sau khi GET /Documents/shell.aspx được IIS xử lý lúc 05:49:51 GMT, em lọc các  gói SYN do máy IIS 10.0.2.15 chủ động gửi. Frame 3585 lúc 05:49:51.952875Z cho  thấy máy IIS mở kết nối TCP mới tới máy kẻ xâm nhập 10.0.2.4 với source port  49688 và destination port 4443. Vì reverse shell là kết nối máy nạn nhân gọi ngược  về listener của kẻ tấn công, cổng lắng nghe cần tìm là destination port 4443,  không phải source port tạm 49688.
