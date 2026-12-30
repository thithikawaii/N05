# Full stop

**Nguồn:** `NT334_NHOM8_CTF(1).pdf`  
**Người thực hiện:** Thái Thị Kim Quyên

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 9 của NT334_NHOM8_CTF(1).pdf -->

Full stop

![Minh chứng trang 9, ảnh 1](images/page-09-image-001.png)

## Phân tích

Giải nén file ch5.zip em có được ảnh journal.jpg 500 × 390. Ảnh là JPEG màu xám, với nội

dung của ảnh là một mẩu tin rao vặt báo chí tiếng Pháp:

```text
 A vendre charmante maison a Chevilly 5 pieces 1 chambre. 1 sous-sol et 1 garage. douche sur

terrasse toilette, buanderie + evier .separe par 1 porte. salon spacieux et meubles . A

l'etage cuisine equipee. et veranda. salle a manger. 1 chambre de 15m 2 une salle de bain + 1

douche. A l'etage chm. ami petit bureau cabinet de toilette dressing.
```

Tên bài là Full stop, nghĩa là dấu chấm. Trong mẩu rao vặt có nhiều dấu chấm xuất hiện

ở vị trí khá bất thường và khoảng cách giữa các từ cũng có vẻ được chỉnh sửa.


<!-- Trang 10 của NT334_NHOM8_CTF(1).pdf -->

Từ đó, em thấy manh mối là vị trí của các dấu chấm: mỗi dấu chấm được đặt thẳng hàng

với một chữ cái hoặc chữ số ở dòng ngay phía trên. Vì thế, ta lần lượt nhìn thẳng lên từ

từng dấu chấm để lấy ký tự được chỉ ra.

![Minh chứng trang 10, ảnh 2](images/page-10-image-002.png)

Các ký tự khi gióng từ dấu chấm lên hàng trên lần lượt là: c, h, a, t, e, l, e, t, 1, 5, h

![Minh chứng trang 10, ảnh 3](images/page-10-image-003.png)

**Flag:**  chatelet15h


<!-- Trang 11 của NT334_NHOM8_CTF(1).pdf -->

Easy
