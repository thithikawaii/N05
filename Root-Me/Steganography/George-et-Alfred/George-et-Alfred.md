# George et Alfred

**Nguồn:** `NT334_NHOM8_CTF(1).pdf`  
**Người thực hiện:** Thái Thị Kim Quyên

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 6 của NT334_NHOM8_CTF(1).pdf -->

TXT - George et Alfred

![Minh chứng trang 6, ảnh 1](images/page-06-image-001.png)

## Phân tích

File ch4.txt là một đoạn văn tiếng Pháp được trình bày như thư tình và thơ hồi đáp giữa

George và Alfred, mỗi đoạn là một thông điệp lần lượt của từng người.


<!-- Trang 7 của NT334_NHOM8_CTF(1).pdf -->

![Minh chứng trang 7, ảnh 2](images/page-07-image-002.png)

Với đoạn đầu tiên là bức thư từ George Sand gửi đến Alfred, nếu đọc toàn bộ sẽ thấy bức

thư hoàn toàn bình thường, nhưng nếu chỉ đọc các dòng lẻ của đoạn sẽ cho ra một thông

điệp hoàn toàn khác. Do đó ta thấy được bài này không sử dụng mã hóa mà chỉ ẩn thông tin

trong cách sắp xếp câu và dòng.

Ở đoạn 2 là đoạn Alfred gửi thư hồi đáp cho George, dòng 6 có gợi ý cách giải mã:  Avec

soin, de mes vers, lisez le premier mot , nghĩa là “Hãy cẩn thận đọc từ đầu tiên của mỗi câu

thơ.” Ta đọc từ đầu tiên của cả đoạn 2 thì thu được:  Quand voulez-vous que je couche avec

vous ? , nghĩa là "Khi nào nàng muốn ta ngủ cùng nàng ?"


<!-- Trang 8 của NT334_NHOM8_CTF(1).pdf -->

Đoạn cuối ta thấy George viết:  De la même manière George Sand a répondu ceci , nghĩa là

"Bằng chính cách tương tự, George Sand đã trả lời như sau", nên lấy từ đầu tiên của hai

dòng cuối sẽ có được flag

![Minh chứng trang 8, ảnh 3](images/page-08-image-003.png)

**Flag:**  cette nuit
