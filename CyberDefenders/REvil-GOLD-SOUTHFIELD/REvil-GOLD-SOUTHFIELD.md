# REvil GOLD SOUTHFIELD

**Nguồn:** `N09_LAB5_BONUS2.pdf`  
**Người thực hiện:** Nhóm N05

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 1 của N09_LAB5_BONUS2.pdf -->

## REvil - GOLD SOUTHFIELD Lab

**Scenario:** Analyze Sysmon logs in Elastic SIEM to investigate REvil ransomware  attack behaviors, decode recovery sabotage commands, and identify IOCs  including the C2 onion domain.

## Câu 1: To begin your investigation, can you identify the filename of the note that  the ransomware left behind?

**Đáp án:** 5uizv5660t-readme.txt

![Minh chứng trang 1, ảnh 1](images/page-01-image-001.png)

![Minh chứng trang 1, ảnh 2](images/page-01-image-002.png)

Sử dụng công cụ Splunk để đọc log và truy tìm dấu vết.  Câu 1 hỏi về note mà attacker đã tạo để thông báo về Ransomware. Thông thường,  khi tấn công mã độc đòi tiền chuộc, attacker sẽ thông báo cho hệ thống hoặc máy  chủ biết rằng dữ liệu đã bị mã hóa, đồng thời cung cấp hướng dẫn khôi phục dữ  liệu hoặc thanh toán tiền chuộc. Các file này thường có tên chứa những từ khóa  như README, HELP, RECOVER hoặc DECRYPT..  Ta lọc các event có id là 11 - FileCreation để tìm các file đã được tạo và tìm kiếm  theo bảng với thời gian, host, tên file và đường dẫn tương đối bằng lệnh SPL

```spl
index=* "11" "TargetFilename"  | table _time host winlog.event_data.TargetFilename  winlog.event_data.CurrentDirectory
```

Trong đó:


<!-- Trang 2 của N09_LAB5_BONUS2.pdf -->

● index=*: Tìm kiếm log trong tất cả các index có quyền truy cập.  ● “11” “TargetFilename”: Tìm các sự kiện chứa hai giá trị này.  ● _time: Thời điểm ghi nhận sự kiện.  ● host: Máy tính phát sinh log.  ● winlog.event_data.TargetFilename: Đường dẫn đầy đủ của file được tạo.  ● winlog.event_data.CurrentDirectory: Thư mục làm việc của tiến trình, nếu

được ghi nhận trong log.  Khi đọc log, phát hiện tại các thư mục từ Downloads, Libraries, Music…attacker  đều để tạo nên 1 file tên 5uizv5660t-readme.txt

## Câu 2: After identifying the ransom note, the next step is to pinpoint the source.  What's the process ID of the ransomware that's likely involved

**Đáp án:** 5348

![Minh chứng trang 2, ảnh 3](images/page-02-image-003.png)

![Minh chứng trang 2, ảnh 4](images/page-02-image-004.png)


<!-- Trang 3 của N09_LAB5_BONUS2.pdf -->

Sau khi biết được note attacker để lại là “5uizv5660t-readme.txt”, tiếp tục tìm  processid bằng lệnh:

```spl
index=* "5uizv5660t-readme.txt"  | table _time host winlog.event_data.TargetFilename winlog.event_data.ProcessId
```

Trong đó: winlog.event_data.ProcessId là PID cần tìm.

## Câu 3: Having determined the ransomware's process ID, the next logical step is to  locate its origin. Where can we find the ransomware's executable file?

**Đáp án:** C:\Users\Administrator\Downloads\facebook assistant.exe

![Minh chứng trang 3, ảnh 5](images/page-03-image-005.png)

![Minh chứng trang 3, ảnh 6](images/page-03-image-006.png)

Sau khi đã biết tiến trình 5348, tiếp tục tìm vị trí file thực thi của ransomware trên  hệ thống bằng bộ lọc:

```spl
index=* "5348"  | table _time host winlog.event_data.TargetFilename winlog.event_data.Image
```

Trong đó:

● index=*: Tìm kiếm trong tất cả các index có quyền truy cập.  ● _time: Thời điểm xảy ra sự kiện.  ● host: Máy tính ghi nhận sự kiện.  ● winlog.event_data.TargetFilename: Đường dẫn file được tạo


<!-- Trang 4 của N09_LAB5_BONUS2.pdf -->

● winlog.event_data.Image: Đường dẫn file thực thi của tiến trình liên quan.  Qua kiểm tra các sự kiện liên quan đến PID 5348, xác định trường  winlog.event_data.Image chứa đường dẫn:  C\Users\Administrator\Downloads\facebook assistant.exe  Điều này cho thấy tiến trình ransomware được thực thi từ file facebook  assistant.exe nằm trong thư mục Downloads của tài khoản Administrator.

## Câu 4: Now that you've pinpointed the ransomware's executable location, let's dig  deeper. It's a common tactic for ransomware to disrupt system recovery methods.  Can you identify the command that was used for this purpose?

**Đáp án:** Get-WmiObject Win32_Shadowcopy | ForEach-Object {$_.Delete();}

![Minh chứng trang 4, ảnh 7](images/page-04-image-007.png)

![Minh chứng trang 4, ảnh 8](images/page-04-image-008.png)

Để tìm command nhằm can thiệp vào cơ chế khôi phục dữ liệu của Windows.  Sử dụng câu lệnh SQL:

```spl
index=* "5348"  | table _time host winlog.event_data.Image winlog.event_data.CommandLine  winlog.event_data.ParentImage
```

Trong đó:

● index=*: Tìm kiếm log trong tất cả các index có quyền truy cập.  ● “5348”: Tìm các sự kiện chứa PID đã xác định.


<!-- Trang 5 của N09_LAB5_BONUS2.pdf -->

● winlog.event_data.Image: Xác định file thực thi của tiến trình.  ● winlog.event_data.CommandLine: Hiển thị câu lệnh được sử dụng khi

khởi chạy tiến trình.  ● winlog.event_data.ParentImage: Xác định tiến trình cha đã tạo ra tiến trình

đang được phân tích.

Qua đó, phát hiện tiến trình có command line có tiến trình powershell thực thi  với tham số -e kèm theo 1 chuỗi Base64. Và trường ParentImage cho thấy tiến  trình PowerShell được khởi chạy từ facebook assistant.exe, là file ransomware đã  xác định ở câu trước

![Minh chứng trang 5, ảnh 9](images/page-05-image-009.png)

Tham số -e (EncodedCommand) cho phép PowerShell nhận câu lệnh đã được  biểu diễn dưới dạng Base64. Do đó, tiến hành sử dụng công cụ CyberChef để giải  mã và xác định nội dung thực thi. Xác định chuyển từ base64 thành decode text  với UTF-16LE (Chuyển dữ liệu đã giải mã thành văn bản PowerShell.)


<!-- Trang 6 của N09_LAB5_BONUS2.pdf -->

![Minh chứng trang 6, ảnh 10](images/page-06-image-010.png)

Sau khi giải mã thu được câu lệnh Get-WmiObject Win32_Shadowcopy | ForEach-  Object {$_.Delete();}  Giải thích:

● Get-WmiObject Win32_Shadowcopy: Truy vấn các bản sao Shadow Copy

được Windows quản lý thông qua WMI.  ● ForEach-Object: Duyệt qua từng đối tượng Shadow Copy được trả về.  ● $_: Đại diện cho đối tượng đang được xử lý.  ● .Delete(): Gọi phương thức xóa đối tượng Shadow Copy tương ứng.

Câu lệnh này cho thấy ransomware đã cố gắng xóa các bản sao Shadow Copy trên  hệ thống, nhằm làm giảm khả năng khôi phục dữ liệu của nạn nhân sau khi bị  mã hóa. Hành vi này phù hợp với kỹ thuật Inhibit System Recovery (MITRE  ATT&CK T1490), thường được sử dụng trong các cuộc tấn công ransomware.

## Câu 5: As we trace the ransomware's steps, a deeper verification is needed. Can  you provide the sha256 hash of the ransomware's executable to cross-check with  known malicious signatures?

**Đáp án:**  B8D7FB4488C0556385498271AB9FFFDF0EB38BB2A330265D9852E3A6288092A


<!-- Trang 7 của N09_LAB5_BONUS2.pdf -->

A

![Minh chứng trang 7, ảnh 11](images/page-07-image-011.png)

Sau khi xác định được file thực thi ransomware là C:  \Users\Administrator\Downloads\facebook assistant.exe, tiếp tục sử dụng công  cụ Splunk để tìm kiếm mã băm SHA256 của file này nhằm phục vụ việc nhận  diện và đối chiếu với các mẫu mã độc đã biết.Sử dụng câu lệnh SPL:

```spl
index=* "facebook assistant.exe"  | table _time winlog.event_data.Image winlog.event_data.Hashes
```

Trong đó:

● index=*: Tìm kiếm log trong tất cả các index có quyền truy cập.  ● “facebook assistant.exe”: Tìm các sự kiện chứa tên file thực thi

ransomware.  ● _time: Hiển thị thời điểm xảy ra sự kiện.  ● winlog.event_data.Image: Hiển thị đường dẫn file thực thi của tiến trình.  ● winlog.event_data.Hashes: Chứa các giá trị băm của file thực thi, bao gồm

SHA1, MD5 và SHA256 tùy theo cấu hình Sysmon.

![Minh chứng trang 7, ảnh 12](images/page-07-image-012.png)


<!-- Trang 8 của N09_LAB5_BONUS2.pdf -->

![Minh chứng trang 8, ảnh 13](images/page-08-image-013.png)

Qua kiểm tra kết quả truy vấn Splunk, phát hiện trường  winlog.event_data.Hashes của tiến trình facebook assistant.exe chứa giá trị  SHA256:B8D7FB4488C0556385498271AB9FFFDF0EB38BB2A330265D9852E3A6  288092AA  Giá trị SHA256 này tương ứng với file thực thi ransomware đã xác định ở câu  trước. SHA256 là thuật toán băm tạo ra giá trị dài 256 bit (64 ký tự hexadecimal),  thường được sử dụng trong phân tích mã độc để nhận diện file và đối chiếu với  các cơ sở dữ liệu threat intelligence. Giá trị này có thể được sử dụng như một chỉ  dấu nhận diện file (IOC – Indicator of Compromise) để phục vụ quá trình điều tra  và truy tìm các mẫu file có cùng nội dung.

## Câu 6:

**Đáp án:** aplebzu47wgazapdqks6vrcv6zcnjppkbxbr6wketf56nf6aq2nmyoyd.onion
