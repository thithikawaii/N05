# CTF Challenge 2

**Nguồn:** `LAB2_N05.pdf`  
**Người thực hiện:** Nhóm N05

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 1 của LAB2_N05.pdf -->

Bài tập : CTF CHALLENGE 2

**FLAG:** inseclab{sur3_b4n_c0_ky_n4ng}

![Minh chứng trang 1, ảnh 1](images/page-01-image-001.png)

Khi mở ảnh, ta thấy vùng ảnh trắng chiếm đa phần, nếu thay đổi từ 255 sang 254 thì  khó nhận biết.

Ảnh có kích thước: 1024x560

## Bước 1: Dùng StegSolve để thử phân tích:

![Minh chứng trang 1, ảnh 2](images/page-01-image-002.png)

**Hình:** dải pixel bất thường phát hiện trong StegSolve.

-  Kiểm tra Blue Plane 0, phát hiện một dải pixel đen trắng bất thường nằm sát mép  trên của ảnh.
-  Do bit 0 là bit có trọng số thấp nhất trong mỗi kênh màu, đặt giả thuyết dữ liệu  được giấu bằng kỹ thuật LSB.


<!-- Trang 2 của LAB2_N05.pdf -->

## Bước 2: Trích xuất dữ liệu LSB

Chọn Analyse → Data Extract và thiết lập:

+ Bit Planes: Red 0, Green 0, Blue 0.
+ Extract By: Row.
+ Bit Order: MSB First.

Bit Plane Order: BGR.Nhấn Preview để xem dữ liệu trích xuất. Kết quả Hex Dump bắt  đầu bằng: 96 91 8C 9A 9C 93 9E 9D 84...

![Minh chứng trang 2, ảnh 3](images/page-02-image-003.png)

**Hình:** Cấu hình Data Extract và Hex Dump khi chọn BGR.

## Bước 3: Phân tích và giải mã dữ liệu

Vì thấy các byte không biểu diễn bằng ASCII thông thường. Cùng với đó data nằm trên  nền trắng, có thể cho rằng các bit có thể đang được lưu theo quy ước đảo ngược.

+  XOR với FF để đảo toàn bộ bit của mỗi byte.

Ví dụ:

96 XOR FF = 69, tương ứng ký tự i trong bảng ASCII. Tương tự, các byte tiếp theo sau  khi XOR tạo thành chuỗi inseclab{.

## Bước 4: Giải mã bằng CyberChef

Lưu dữ liệu trích xuất từ StegSolve bằng Save Bin. Mở CyberChef và đưa file  vào Input.

Sử dụng phép toán XOR với khóa FF ở định dạng HEX.

Quan sát kết quả giải mã và thu được flag.


<!-- Trang 3 của LAB2_N05.pdf -->

![Minh chứng trang 3, ảnh 4](images/page-03-image-004.png)

**Hình:** kết quả thu được

**Kết quả:** inseclab{sur3_b4n_c0_ky_n4ng}

**Kết luận:** Bài CTF sử dụng kỹ thuật giấu tin LSB trong các kênh màu RGB của ảnh  PNG. Thông qua việc phân tích bit-plane, kiểm tra thứ tự trích xuất BGR và thử đảo bit  bằng phép XOR FF, đã khôi phục thành công thông điệp ẩn
