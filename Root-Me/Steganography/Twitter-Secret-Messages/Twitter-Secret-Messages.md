# Twitter Secret Messages

**Nguồn:** `NT334_NHOM8_CTF(1).pdf`  
**Người thực hiện:** Thái Thị Kim Quyên

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 8 của NT334_NHOM8_CTF(1).pdf -->

Twitter Secret Messages

![Minh chứng trang 8, ảnh 1](images/page-08-image-001.png)

## Phân tích

Tweet trông như một câu tiếng Anh bình thường nhưng có một số chữ được thay bằng ký tự

Fullwidth, Greek hoặc Cyrillic, các ký tự này nhìn gần như giống chữ thường nhưng có mã

Unicode khác. Ngoài ra ở giữa mỗi cặp từ có tới  ký tự khoảng trắng, và ở cuối câu có thêm

 khoảng trắng thừa (tổng cộng   ký tự khoảng trắng), bao gồm   loại khác nhau:

2  24  56  14

 U+0020 ,  U+2000 - U+2009 ,  U+2028  (Line Separator),  U+2029  (Paragraph Separator),  U+202F

(Narrow No-Break Space).

Dựa vào những ký tự đã biết được, cộng thêm tên đề bài, em có thể đoán được bài này có

dùng kỹ thuật mã hóa của công cụ nổi tiếng Twitter Secret Messages.

Về cơ chế:

Đầu tiên, em có bảng ký tự thông điệp ẩn (6 bit/ký tự) là

abcdefghijklmnopqrstuvwxyz123456789'0.:/\\%-_?&;

Tiếp theo, mỗi ký tự gốc trong  cover text  có  N  biến thể homoglyph sẽ mã hóa được

 bit:

⌊log2(N + 1)⌋

Ký tự gốc (ASCII) mang giá trị  (toàn bit ), biến thể thứ  i  ( 1..N ) mang giá trị nhị

0  0

phân của  i .


<!-- Trang 9 của NT334_NHOM8_CTF(1).pdf -->

Ký tự có  biến thể (ví dụ  a ,  b ,  e , …) với dạng Fullwidth  U+FFxx   mang  bit ( 0

1  →  1

hoặc  1 ).

Ký tự có  biến thể (ví dụ  C ,  i ,  o ,  v ) với Fullwidth/Greek/Cyrillic)   mang  bit

3  →  2

( 00 ,  01 ,  10 ,  11 ).

Dấu cách  " "  có   biến thể ( 2000 ,  2001 , …)   tổng   lựa chọn, mang  bit (từ

15  →  16  4

 0000  đến  1111 ).

Sau khi biết được, em duyệt từng tweet, tra ngược bảng để nối thành chuỗi nhị phân

liên tiếp, sau đó cắt từng block  bit rồi đổi sang bảng ký tự ở trên là ra flag.

6

![Minh chứng trang 9, ảnh 2](images/page-09-image-002.png)

![Minh chứng trang 9, ảnh 3](images/page-09-image-003.png)

**Flag:**  grand central terminal
