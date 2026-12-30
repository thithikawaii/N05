# DELETED FILE

**Nguồn:** `NT334_NHOM8_CTF(1).pdf`  
**Người thực hiện:** Phùng Ngọc Thi

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 5 của NT334_NHOM8_CTF(1).pdf -->

DELETED FILE

![Minh chứng trang 5, ảnh 1](images/page-05-image-001.png)

## Đề bài

Challenge cung cấp tệp: ch39, sau đó kiểm tra định dạng

![Minh chứng trang 5, ảnh 2](images/page-05-image-002.png)

## Các bước thực hiện

Phát hiện ch39 là file tar, sau đó giải nén

Sau đó thấy file usb.image, tiếp tục khôi phục tệp đã xóa:

```bash
foremost -i usb.image -o recovered
```

```bash
find recovered -type f
```

![Minh chứng trang 5, ảnh 3](images/page-05-image-003.png)

Quan sát thấy file ảnh khôi phục được là: recovered/png/00000168.png. Sau đó đọc


<!-- Trang 6 của NT334_NHOM8_CTF(1).pdf -->

metadata bằng exiftool và tìm ra được Creator là Javier Turcot, theo định dạng của bài thì

đáp án là javier_turcot.

![Minh chứng trang 6, ảnh 4](images/page-06-image-004.png)

**Đáp án:**  javier_turcot
