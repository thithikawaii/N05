# Poem from Space

**Nguồn:** `NT334_NHOM8_CTF(1).pdf`  
**Người thực hiện:** Thái Thị Kim Quyên

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 13 của NT334_NHOM8_CTF(1).pdf -->

Poem from Space

![Minh chứng trang 13, ảnh 1](images/page-13-image-001.png)

## Phân tích

File ch19.txt chứa nội dung bài thơ The Charge of the Light Brigade của Lord Alfred

Tennyson.

Khi kiểm tra các byte thô của từng dòng, em phát hiện mỗi dòng đều có một chuỗi ký tự

khoảng trắng thừa ở cuối dòng gồm Space và Tab. Cộng với gợi ý từ tên bài "Poem from

Space" và cấu trúc chỉ gồm 3 ký tự Space, Tab, LF (\n), em thấy đây là chương trình viết

bằng ngôn ngữ lập trình ẩn Whitespace

Thấy rằng không thể lấy tất cả dấu cách và tab trong file vì bài thơ cũng có khoảng

trắng bình thường giữa các từ. Nên em viết script chỉ lấy Space và Tab ở cuối mỗi dòng,

rồi giữ lại ký tự xuống dòng để phân cách các dòng mã:


<!-- Trang 14 của NT334_NHOM8_CTF(1).pdf -->

```python
ws_program = "\n".join(      line[len(line.rstrip(" \t")):]      for line in text.split("\n")  )
```

![Minh chứng trang 14, ảnh 2](images/page-14-image-002.png)

![Minh chứng trang 14, ảnh 3](images/page-14-image-003.png)

**Flag:**  RootMe{Wh1t3_Sp4c3}
