# RedLine

**Nguồn:** `N05 (1).pdf`  
**Người thực hiện:** Nhóm N05

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 1 của N05 (1).pdf -->

 Bài tập 1: REDLINE LAB - CYBERDEFENDER: Blue team CTF Challenges | RedLine

**Scenario:** As a member of the Security Blue team, your assignment is to analyze a  memory dump using Redline and Volatility tools. Your goal is to trace the steps taken by  the attacker on the compromised machine and determine how they managed to bypass  the Network Intrusion Detection System (NIDS). Your investigation will identify the  specific malware family employed in the attack and its characteristics. Additionally,  your task is to identify and mitigate any traces or footprints left by the attacker.

![Minh chứng trang 1, ảnh 1](images/page-01-image-001.png)

**Hình:** Tên lab

## Câu 1: Hỏi về tên của một process đáng ngờ:


<!-- Trang 2 của N05 (1).pdf -->

![Minh chứng trang 2, ảnh 2](images/page-02-image-002.png)

**Cách làm:** Với công cụ volatility version 2, sử dụng lệnh: volatility -f MemoryDump.mem  (tên file) imageinfo để tìm ra Suggested Profiles. Ở đây là Win10x64_19041.

![Minh chứng trang 2, ảnh 3](images/page-02-image-003.png)

Sau đó sử dụng lệnh volatility -f MemoryDump.mem –profile==Win10x64_19041 pslist  để tìm ra tiến trình đáng ngờ. Ta tìm được tiến trình đáng ngờ là oneetx.exe với PID là  5896.


<!-- Trang 3 của N05 (1).pdf -->

![Minh chứng trang 3, ảnh 4](images/page-03-image-004.png)

## Câu 2: Tìm tiến trình con của tiến trình đáng ngờ

Ta thấy tiến trình rundll32.exe có PPID là 5896 -> đây là tiến trình con của tiến trình  oneetx.exe.

![Minh chứng trang 3, ảnh 5](images/page-03-image-005.png)

![Minh chứng trang 3, ảnh 6](images/page-03-image-006.png)


<!-- Trang 4 của N05 (1).pdf -->

## Câu 3:

![Minh chứng trang 4, ảnh 7](images/page-04-image-007.png)

Sử dụng lệnh volatility -f MemoryDump.mem –profile==Win10x64_19041 malfind -p  5896 để tìm, ta thấy dòng Vads Protection: PAGE_EXECUTE_REDWRITE, thường được  sử dụng cho mã shellcode. Plugin malfind dùng để phát hiện các vùng nhớ có đặc tính  bất thường trong process oneetx.exe (PID 5896). Kết quả cho thấy vùng VAD có quyền  PAGE_EXECUTE_READWRITE. Đây là quyền cho phép vùng nhớ vừa ghi vừa thực thi  mã, thường đáng chú ý trong quá trình điều tra shellcode hoặc code injection. Vì vậy  vùng nhớ này được xem là dấu hiệu cần tiếp tục phân tích.

![Minh chứng trang 4, ảnh 8](images/page-04-image-008.png)


<!-- Trang 5 của N05 (1).pdf -->

## Câu 4:

![Minh chứng trang 5, ảnh 9](images/page-05-image-009.png)

**Cách làm:** Sử dụng lệnh volatility -f MemoryDump.mem –profile==Win10x64_19041  pstree để tìm ra tên process

![Minh chứng trang 5, ảnh 10](images/page-05-image-010.png)

## Câu 5: Địa chỉ IP của attacker?

![Minh chứng trang 5, ảnh 11](images/page-05-image-011.png)


<!-- Trang 6 của N05 (1).pdf -->

**Cách làm:** Sử dụng plugin netscan để liệt kê các socket và network connection còn tồn  tại trong memory:  volatility -f MemoryDump.mem –profile==Win10x64_19041 netscan,  ta thấy địa chỉ IP có kết nối đến oneetx.exe là 77.91.124.20

![Minh chứng trang 6, ảnh 12](images/page-06-image-012.png)

## Câu 6: Sử dụng vol 3 để làm

![Minh chứng trang 6, ảnh 13](images/page-06-image-013.png)

**Cách làm:** đầu tiên dùng lệnh string -a MemoryDump.mem > ascii.txt và string -el  MemoryDump.mem > utf16.txt ra textfile.

Sau đó tìm bằng cách dùng lệnh: grep -hoE “htt[://77.\.91\.124\.20[^ \ “<>]*” ascii.txt |  sort | utf16.txt | sort | uniq -c | sort -rn để tìm những đường dẫn có địa chỉ IP của attacker.


<!-- Trang 7 của N05 (1).pdf -->

![Minh chứng trang 7, ảnh 14](images/page-07-image-014.png)

![Minh chứng trang 7, ảnh 15](images/page-07-image-015.png)

## Câu 7: tìm đường dẫn đầy đủa của file thực thi chứa mã độc

![Minh chứng trang 7, ảnh 16](images/page-07-image-016.png)

**Cách làm:** Dùng vol3 scan file bằng lệnh và nhập vào filescan.txt

```powershell
vol -f  MemoryDump.mem windows.filescan > filescan.txt
```

Tìm path chứa từ khóa “oneetx” bằng lệnh grep -i “oneetx” filescan.txt

![Minh chứng trang 7, ảnh 17](images/page-07-image-017.png)


<!-- Trang 8 của N05 (1).pdf -->

![Minh chứng trang 8, ảnh 18](images/page-08-image-018.png)
