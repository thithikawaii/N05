# Maranhao

**Nguồn:** `N05 (1).pdf`  
**Người thực hiện:** Nhóm N05

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 8 của N05 (1).pdf -->

 Bài tập 2: Maranhao Lab- CYBERDEFENDER: Blue team CTF Challenges | Maranhao

**Scenario:**A gaming enthusiast in a known organization has downloaded what they  believed to be a free mod launcher for a popular survival game. The file which  downloaded contained a ZIP archive with an installer that looked like a standard game  setup package. Eager to try it, the gamer downloaded the file and executed the installer.  Unbeknownst to him, the program silently dropped hidden files into a directory. One of  these files was configured to persist through registry keys, ensuring it would relaunch  every time the system started. Within a short time, unusual activity triggered alerts on  the Security Operations Center's (SOC) in GOAT Company's monitoring dashboard.  The gamer's machine was observed making outbound requests to a malicious domain  and a suspicious external IP address. Endpoint logs also showed evidence of process  injection, suggesting credential theft. The Security Operations Center (SOC) quickly  isolated the machine and saved a full disk image for your analysis.

## Câu 1:


<!-- Trang 9 của N05 (1).pdf -->

![Minh chứng trang 9, ảnh 1](images/page-09-image-001.png)

**Cách làm:**

**Bước 1:** Sử dụng FTK Imager để mở forensic image Maranhao.ad1,

Truy cập theo đường dẫn C:\Users\Levi\AppData\Local\Microsoft\Edge\User  Data\Default\ để tìm và export file History ra máy tính

![Minh chứng trang 9, ảnh 2](images/page-09-image-002.png)

**Bước 2:** Mở file History bằng DB Browser for SQL Lite và truy vấn dữ liệu

“Select d.tab_url, u.url, d.target_path

From downloads d


<!-- Trang 10 của N05 (1).pdf -->

Join downloads_url_chains u

On u.id = d.id” để tìm ra url

Bảng downloads cho biết file được lưu ở đâu trên máy, còn downloads_url_chains cho  biết url đã được sử dụng để tải file. Từ đó xác định archive độc hại  Fnafdoomlauncherd.7z và nguồn tải của nó.

![Minh chứng trang 10, ảnh 3](images/page-10-image-003.png)

## Câu 2: Tìm thời gian mà browser của nạn nhân bắt đầu download file chứa mã độc


<!-- Trang 11 của N05 (1).pdf -->

![Minh chứng trang 11, ảnh 4](images/page-11-image-004.png)

**Cách làm:** Truy vấn dữ liệu

“Select d.tab_url, u.url, d.target_path, d.start_time

From downloads d

Join downloads_url_chains u

On u.id = d.id

Order by start_time” để tìm ra thời gian dưới dạng WebKit.Microsoft Edge dựa trên  Chromium nên trường start_time được lưu theo WebKit timestamp, sau đó convert ra.

![Minh chứng trang 11, ảnh 5](images/page-11-image-005.png)

## Câu 3:


<!-- Trang 12 của N05 (1).pdf -->

![Minh chứng trang 12, ảnh 6](images/page-12-image-006.png)

**Cách làm:** Ở FTK Imager, theo đường dẫn C:\Windows\System32\winevt\Logs\ để tải  file Sysmon về máy tính.

![Minh chứng trang 12, ảnh 7](images/page-12-image-007.png)

Export file Microsoft-Windows-Sysmon%4Operational.evtx từ forensic image và mở  bằng Event Log Explorer. Lọc Event ID 11, sau đó tìm event có process 7z.exe/7zG.exe.  Trường TargetFilename cho biết file executable được tạo khi archive được giải nén.


<!-- Trang 13 của N05 (1).pdf -->

![Minh chứng trang 13, ảnh 8](images/page-13-image-008.png)

## Câu 4:

![Minh chứng trang 13, ảnh 9](images/page-13-image-009.png)

**Cách làm:**

Sử dụng công cụ: Event Log Explorer.

Lọc Sysmon Event ID 1 – Process Create, sau đó tìm process Fnafdoomlauncher.exe.  Trong Command Line , thấy được sát argument được truyền khi chạy installer:  /VERYSILENT

Đây là tham số thường được installer hỗ trợ để chạy ở chế độ rất ít hoặc không hiển thị  giao diện cho người dùng. Việc malware sử dụng tham số này giúp quá trình cài đặt  diễn ra kín đáo hơn.


<!-- Trang 14 của N05 (1).pdf -->

![Minh chứng trang 14, ảnh 10](images/page-14-image-010.png)

## Câu 5:

![Minh chứng trang 14, ảnh 11](images/page-14-image-011.png)

**Cách làm:** Lọc Sysmon Event ID 1 và tìm event process creation của malicious  executable . Trong phần Event Data, trường Hashes chứa các hash được Sysmon tính  cho executable, bao gồm SHA1.

![Minh chứng trang 14, ảnh 12](images/page-14-image-012.png)

## Câu 6:


<!-- Trang 15 của N05 (1).pdf -->

![Minh chứng trang 15, ảnh 13](images/page-15-image-013.png)

Từ FTK Imager, export: C:\Users\Levi\NTUSER.DAT Mở bằng Registry Explorer.  NTUSER.DAT chứa registry hive của riêng user Levi và được mount thành  HKEY_CURRENT_USER. Truy cập:  HKCU\Software\Microsoft\Windows\CurrentVersion\Run

Tại đây phát hiện một value trỏ tới: C:\Users\Levi\AppData\Local\Programs\Microsoft  Updater\Updater.exe. Đây là cơ chế persistence vì Windows sẽ thực thi chương trình  được đăng ký trong Run key khi user đăng nhập.

## Câu 7:


<!-- Trang 16 của N05 (1).pdf -->

![Minh chứng trang 16, ảnh 14](images/page-16-image-014.png)

Sau khi tìm được full path ở câu 6, tiếp tục tìm trong command line của từng event liên  quan , tiến trình được chạy kèm chuỗi UUID e90de8b2-eb79-4614-94f8-308f0f81573b.  Đây là tham số duy nhất được truyền cho secondary payload và được sử dụng để nhận  diện nạn nhân trên C2 server.

![Minh chứng trang 16, ảnh 15](images/page-16-image-015.png)

## Câu 8:


<!-- Trang 17 của N05 (1).pdf -->

![Minh chứng trang 17, ảnh 16](images/page-17-image-016.png)

Phân tích hive NTUSER.DAT của user Levi bằng Registry Explorer cho thấy tại key  HKCU\Software\Microsoft\Windows\CurrentVersion\Run tồn tại value updater. Value  này trỏ tới C:\Users\Levi\AppData\Local\Programs\Microsoft Updater\updater.exe.  Run key là cơ chế autostart của Windows, do đó payload sẽ được thực thi lại khi người  dùng đăng nhập sau khi khởi động máy.


<!-- Trang 18 của N05 (1).pdf -->

![Minh chứng trang 18, ảnh 17](images/page-18-image-017.png)

## Câu 9:

![Minh chứng trang 18, ảnh 18](images/page-18-image-018.png)

**Cách làm:** Tiếp tục phân tích key Run, kiểm tra trường Last Write Timestamp. Key có  thời gian cập nhật 2025-09-17 10:13:27

![Minh chứng trang 18, ảnh 19](images/page-18-image-019.png)

## Câu 10:


<!-- Trang 19 của N05 (1).pdf -->

![Minh chứng trang 19, ảnh 20](images/page-19-image-020.png)

**Cách làm:** Phân tích Sysmon Event ID 1 phát hiện cmd.exe thực thi tiện ích attrib với  hai tham số +h và +s. Trong đó h là hiden và s là System. Sử dụng attrib +h +s để ẩn  các artifact, được Windows coi là file/thư mục hệ thống, qua đó giảm khả năng bị phát  hiện bằng File Explorer.

![Minh chứng trang 19, ảnh 21](images/page-19-image-021.png)

## Câu 11:


<!-- Trang 20 của N05 (1).pdf -->

![Minh chứng trang 20, ảnh 22](images/page-20-image-022.png)

Alias os truy vấn thông tin hệ điều hành và thuộc tính Caption trả về tên phiên bản  Windows, chẳng hạn Microsoft Windows 10 Pro. Hành vi này cho thấy malware thực  hiện System Discovery nhằm xác định môi trường trước khi tiếp tục thực thi payload.

## Câu 12:

![Minh chứng trang 20, ảnh 23](images/page-20-image-023.png)

Malware thực thi lệnh wmic cpu get name để lấy tên và model của CPU. Thông tin  phần cứng này có thể được sử dụng để đánh giá tài nguyên của hệ thống hoặc hỗ trợ  nhận diện môi trường máy ảo/sandbox.


<!-- Trang 21 của N05 (1).pdf -->

## Câu 13:

![Minh chứng trang 21, ảnh 24](images/page-21-image-024.png)

 WMI class Win32_VideoController cung cấp thông tin về card đồ họa của máy.  Malware có thể sử dụng thông tin này để fingerprint môi trường và phân biệt  workstation thật với một số môi trường máy ảo có video adapter đặc trưng.

## Câu 14:

![Minh chứng trang 21, ảnh 25](images/page-21-image-025.png)

Malware thực hiện wmic csproduct get UUID để lấy UUID của hệ thống thông qua  thông tin Computer System Product. Vì identifier này gắn với thông tin phần  cứng/firmware và tương đối ổn định, nó có thể được sử dụng để tạo victim ID và phân  biệt các máy nạn nhân trên hạ tầng C2.

## Câu 15:


<!-- Trang 22 của N05 (1).pdf -->

![Minh chứng trang 22, ảnh 26](images/page-22-image-026.png)

 Lệnh này liệt kê các logical drive cùng ký tự ổ đĩa, dung lượng còn trống, tổng dung  lượng và mô tả. Đây là hành vi Storage Discovery, giúp attacker đánh giá tài nguyên lưu  trữ và khả năng thu thập hoặc exfiltrate dữ liệu.

## Câu 16:

![Minh chứng trang 22, ảnh 27](images/page-22-image-027.png)

## Câu 17:


<!-- Trang 23 của N05 (1).pdf -->

![Minh chứng trang 23, ảnh 28](images/page-23-image-028.png)

![Minh chứng trang 23, ảnh 29](images/page-23-image-029.png)

Malware thực thi taskkill /F /IM msedge.exe. Tham số /F buộc tiến trình kết thúc và  /IM chỉ định tên image cần kết thúc. Việc đóng toàn bộ Microsoft Edge trước giai đoạn  credential theft có thể giúp giải phóng các database/browser resources đang bị trình  duyệt giữ hoặc phục vụ thao tác thu thập dữ liệu trình duyệt tiếp theo.

## Câu 18:


<!-- Trang 24 của N05 (1).pdf -->

![Minh chứng trang 24, ảnh 30](images/page-24-image-030.png)

Lọc Sysmon Event ID 17 cho thấy infoprocess.exe tạo named pipe  ChromeDecryptIPC_e7e223c5-50d5-40ae-8513-64c9962789c2. Named pipe là một cơ  chế inter-process communication của Windows. Trong attack chain này, pipe được sử  dụng làm kênh giao tiếp giữa các process tham gia vào hoạt động thu thập/giải mã dữ  liệu trình duyệt.

![Minh chứng trang 24, ảnh 31](images/page-24-image-031.png)

## Câu 19:


<!-- Trang 25 của N05 (1).pdf -->

![Minh chứng trang 25, ảnh 32](images/page-25-image-032.png)

![Minh chứng trang 25, ảnh 33](images/page-25-image-033.png)

Lọc Sysmon Event ID 22 cho thấy updater.exe thực hiện truy vấn DNS tới ip-api.com.  Đây là một dịch vụ tra cứu thông tin IP/geolocation. Việc truy vấn dịch vụ này cho thấy  malware thu thập thông tin vị trí mạng của nạn nhân trước khi tiếp tục liên lạc với hạ  tầng C2.

## Câu 20:


<!-- Trang 26 của N05 (1).pdf -->

![Minh chứng trang 26, ảnh 34](images/page-26-image-034.png)

Từ cùng sự kiện DNS Query của ip-api.com, QueryResults cho thấy domain được phân  giải thành địa chỉ 208.95.112.1. Vì vậy IP này được ghi nhận là IOC mạng liên quan đến  dịch vụ geolocation mà malware đã sử dụng

## Câu 21:

![Minh chứng trang 26, ảnh 35](images/page-26-image-035.png)

**Cách làm:** Tiếp tục phân tích Sysmon DNS Query cho process updater.exe, phát hiện  truy vấn tới domain api.maranhaogang.fun. QueryResults trả về hai địa chỉ  172.67.144.96 và 104.21.71.100. Hai IP này là địa chỉ được trả về trong quá trình phân  giải domain và theo ngữ cảnh của challenge thuộc lớp trung gian Cloudflare, cho thấy  C2 được đặt sau hạ tầng proxy/CDN nhằm che giấu máy chủ gốc.


<!-- Trang 27 của N05 (1).pdf -->

![Minh chứng trang 27, ảnh 36](images/page-27-image-036.png)
