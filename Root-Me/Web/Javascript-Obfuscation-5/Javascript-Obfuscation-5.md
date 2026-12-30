# Javascript Obfuscation 5

**Nguồn:** `NT334_NHOM8_CTF(1).pdf`  
**Người thực hiện:** Thái Thị Kim Quyên

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 50 của NT334_NHOM8_CTF(1).pdf -->

## Javascript - Obfuscation 5

![Minh chứng trang 50, ảnh 1](images/page-50-image-001.png)

Start challenge thì em thấy giao diện giống như để check password.

![Minh chứng trang 50, ảnh 2](images/page-50-image-002.png)

Nhập thử password là rootme thì thấy cũng không có gì đặc biệt.

![Minh chứng trang 50, ảnh 3](images/page-50-image-003.png)

Tiếp theo em thử đọc source code thì thấy ở phần script có  đoạn code Javascript khá khó

1

hiểu, cộng thêm đề bài là Javascript Obfuscation nên em nghĩ đoạn code này đã bị làm rối.


<!-- Trang 51 của NT334_NHOM8_CTF(1).pdf -->

![Minh chứng trang 51, ảnh 4](images/page-51-image-004.png)

Dịch thử đoạn comment ở trên. Có vẻ là để chạy được script thì tác giả muốn chúng ta

decode file  ttt.js

![Minh chứng trang 51, ảnh 5](images/page-51-image-005.png)

Đây là file  ttt.js

![Minh chứng trang 51, ảnh 6](images/page-51-image-006.png)

Nhìn khó hiểu hơn cả script JS ở trên nữa.

Sau khi xem kỹ file  ttt.js  thì em thấy nó là  định dạng  VBScript Encoded Script File , nôm

na là  file mã nguồn  VBScript (.vbe)  nhưng đã bị obfuscated bằng  Microsoft Script

1  1

Encoder  nhằm che giấu nội dung bên trong. Cấu trúc của nó sẽ mở đầu bằng chuỗi  #@~^  và


<!-- Trang 52 của NT334_NHOM8_CTF(1).pdf -->

kết thúc bằng  ^#~@  như ảnh bên dưới.

![Minh chứng trang 52, ảnh 7](images/page-52-image-007.png)

Cơ chế mã hóa của nó:

Chọn bảng tra cứu theo chu kỳ 64: Thuật toán sử dụng 3 bảng ánh xạ ký tự cố định. Với

mỗi ký tự ở vị trí thứ  của mã gốc, hệ thống tra vào một mảng quy luật cố định dài 64

i

phần tử (lặp lại theo phép tính  i % 64 ) để quyết định dùng bảng nào trong 3 bảng đó.

Thay thế ký tự: Ký tự gốc (nằm trong dải ASCII từ  0x09  đến  0x7E ) được thay thế bằng

ký tự tương ứng trong bảng đã chọn.

Xử lý ký tự đặc biệt (Escaping): Để đoạn mã không làm lỗi cấu trúc file hoặc thẻ

HTML/ASP, 5 ký tự nhạy cảm sẽ được đổi thành cặp ký tự bắt đầu bằng @ (ví dụ:  \r

thành  @# ,  \n  thành  @& ,  <  thành  @! ,  >  thành  @* ,  @  thành  @$ ).

Đóng gói Header & Footer:

Header: Gắn chuỗi  #@~^  + độ dài đoạn mã gốc (dạng Base64) + ==.

Footer: Cộng dồn mã ASCII của toàn bộ ký tự gốc để tạo mã kiểm tra lỗi

(checksum), chuyển sang Base64 rồi gắn thêm  ==^#~@ .

Sau khi ngồi mày mò decode và đổi tên biến, hàm và viết lại cho dễ hiểu thì em thu được

1

đoạn code như thế này.


<!-- Trang 53 của NT334_NHOM8_CTF(1).pdf -->

function entryPoint(password) {    return checkTimingAndRun(password);  }

function checkTimingAndRun(password) {    const now = new Date();    const currentSeconds = now.getSeconds();    let elapsed = currentSeconds - startSeconds;

  if (elapsed < 0 && elapsed == 2) elapsed = 2;    if (elapsed > 1 && elapsed == 2) elapsed = 2;    if (elapsed > 1 && elapsed != 2) elapsed = 3;    if (elapsed < 0 && elapsed != 2) elapsed = 3;

  xorKey = 1.565685956 + elapsed;

  validateStage1(password);  }

function validateStage1(password) {    const encodedCodes =      '37.13R53.14R65.78R37.45R51.14R53.75R90.125R101.2365R' +      '37.145R53.789R65.123R37.745R51.258R56.348R90.368R120.125R' +      '37.785R53.78R65.1R88.842R37.11R53.785R65.78R37.82R54.46R' +      '68.13R90.82R99.193R37.73R53.769R65.71R53.46';

  const parts = encodedCodes.split('R');    let rawTarget = '';    for (let n = 0; n < parts.length; n++) {      rawTarget += String.fromCharCode(parseInt(parts[n], 10));    }

  const lookupTable = [      '%5A%58', // ZX      '%5A%65', // Ze      '%5A%32', // Z2      '%5A%35', // Z5      '%5A%72', // Zr      '%5A%6C', // Zl      '%5A%73', // Zs      '%5A%76', // Zv      '%5A%69', // Zi      '%5A%70', // Zp      '%5A%38', // Z8      '%5A%77', // Zw      '%5A%66', // Zf      '%5A%70', // Zp (trùng)      '%5A%78', // Zx      '%5A%6D', // Zm      '%5A%63', // Zc    ];

  let filtered = '';    for (let i = 0; i < password.length; i++) {      const ch = password.substr(i, identity(1));

    for (let j = 0; j < lookupTable.length; j++) {


<!-- Trang 54 của NT334_NHOM8_CTF(1).pdf -->

      const tableChar = unescape(lookupTable[j].substr(3, 3));        if (tableChar == ch) {          filtered += lookupTable[j];        }

      if ((lookupTable[j] << 2) == '\x00' || (lookupTable[j] << 2) == '\xBF') {          filtered += '%5D%12';        }      }    }

  if (unescape(filtered) == unescape(rawTarget)) {      validateStage2(password, unescape(filtered));    } else {      alert('fo');    }  }

function identity(value) {    return value;  }

Đầu tiên, khi nhập  password  vào ô mà em đã thử nhập  rootme  ở đầu tiên, luồng sẽ đưa

 password  vào hàm  checkTimingAndRun .

Ở hàm  checkTimingAndRun , hàm này sẽ chống debug bằng thời gian và sinh khóa XOR, cụ thể

sẽ lấy giây hiện tại trừ cho giây bắt đầu ( startSeconds  được lưu trong  index.html ) để tính

thời gian đã trôi qua (biến  elapsed ). Nếu chương trình chạy bình thường đúng 2s thì biến

toàn cục  xorKey  sẽ nhận giá trị  1.565685956 + 2 = 3.565685956  (khi dùng phép XOR bitwise

sẽ ép về số nguyên 3). Sau khi có  xorKey  thì đưa  password  qua hàm  validateStage1 .

Đầu tiên, ta có chuỗi  encodedCodes , ta sẽ tách nó ra theo ký tự  R , lấy phần nguyên, đổi sang

mã ASCII, thu được chuỗi  %5A%35Ze%5A%38Zx%5AX%5A%6DZc%5A5 , sau đó  unescape  bằng cách so

trong bảng  lookupTable , thu được chuỗi  Z5ZeZ8ZxZXZmZcZ5 . Cuối cùng là chương trình đẩy

 password  và chuỗi này tới hàm  validateStage2 . Ngoài ra hàm  identity  ở cuối chỉ nhằm làm

rối chương trình.


<!-- Trang 55 của NT334_NHOM8_CTF(1).pdf -->

function validateStage2(password, stage1Result) {    const alphabet = '8aZ{E$+rT yU}1#2(IOP<qs,DFg.)H*Jk~L6M7]W;X%VxB:N!^-03/9[4&5|"?Kz';

  const input = escape(stage1Result + password + 'eDer');

  let output = customBase64Encode(input, alphabet);

  const expected =      xorStr('}8\x7fiH\x7f5:}Ypi}*VL}', 13) +      '^2d2S*,~' +      ':' +      String.fromCharCode(        74,76,69,83,70,48,32,40,39,55,112,40,44,53,        74,39,60,44,50,112,114,70,69,47,87      );    if (xorStr(output, xorKey) == expected) {      window.location.href = password + '.php';    } else {      alert('MOUHAHAHAHHAHAHAHAHA');    }  }

function xorStr(str, key) {    let res = '';    for (let i = 0; i < str.length; i++) {      res += String.fromCharCode(key ^ str.charCodeAt(i));    }    return res;  }

Còn đây là đoạn script trong source  index.html  lúc đầu mà em nói khó hiểu (đã được

deobfuscate).

Giải thích sơ về đoạn code này, thì đây là hàm  validateStage2  sau khi đã chạy hết source

 ttt.js  ở trên.

Đầu tiên, chương trình ghép chuỗi đầu vào:  input = escape(stage1Result + password + 'eDer' .

Tiếp theo, nó mã hóa Base64 rồi lưu vào biến  output , nhưng không dùng bảng chữ cái như

thông thường mà dùng bảng này thay thế  8aZ{E$+rT

yU}1#2(IOP<qs,DFg.)H*Jk~L6M7]W;X%VxB:N!^-03/9[4&5|"?Kz

Sau đó, chương trình tính giá trị của biến  expected  bằng cách lấy từng ký tự của chuỗi đầu

đem xor với  , chuỗi thứ  giữ nguyên và chuỗi chuỗi là đổi mảng số nguyên ra thành

13  2  1

chuỗi ASCII. Sau khi ghép lại thì thu được giá trị biến  expected =

"p5rdEr87pT}dp'[Ap^2d2S*,~:JLESF0 ('7p(,5J'<,2prFE/W" .

Cuối cùng là dùng  output  đã mã hóa base64 lúc nãy, đem xor với xorKey ở trong file ttt.js,

nếu ra giá trị bằng với giá trị biến  expected  thì xong bài.

Vậy để giải bài này thì cũng khá dễ, vì ta có thể làm ngược lại, bài này chỉ dùng XOR, base64

và ghép chuỗi thôi nên cũng không khó lắm.

Source solve:


<!-- Trang 56 của NT334_NHOM8_CTF(1).pdf -->

const ALPHABET = '8aZ{E$+rT yU}1#2(IOP<qs,DFg.)H*Jk~L6M7]W;X%VxB:N!^-03/9[4&5|"?Kz';

function xorStr(str, key) {    let out = '';    for (let i = 0; i < str.length; i++) {      out += String.fromCharCode(key ^ str.charCodeAt(i));    }    return out;  }

function customBase64Decode(b64) {    let out = '';    for (let i = 0; i < b64.length; i += 4) {      const e1 = ALPHABET.indexOf(b64[i]);      const e2 = ALPHABET.indexOf(b64[i + 1]);      const e3 = i + 2 < b64.length ? ALPHABET.indexOf(b64[i + 2]) : -1;      const e4 = i + 3 < b64.length ? ALPHABET.indexOf(b64[i + 3]) : -1;      out += String.fromCharCode((e1 << 2) | (e2 >> 4));      if (e3 >= 0) out += String.fromCharCode(((e2 & 15) << 4) | (e3 >> 2));      if (e4 >= 0) out += String.fromCharCode(((e3 & 3) << 6) | e4);    }    return out;  }

const stage1Target = 'Z5ZeZ8ZxZXZmZcZ5';  const xorKey = (1.565685956 + 2) | 0;  const expected =    xorStr('}8\x7fiH\x7f5:}Ypi}*VL}', 13) +    '^2d2S*,~:' +    String.fromCharCode(      74, 76, 69, 83, 70, 48, 32, 40, 39, 55, 112, 40, 44,      53, 74, 39, 60, 44, 50, 112, 114, 70, 69, 47, 87    );

const b64 = xorStr(expected, xorKey);  const payload = unescape(customBase64Decode(b64));  const password = payload.slice(stage1Target.length, -4);

console.log('Expected :', expected);  console.log('Base64   :', b64);  console.log('Payload  :', payload);  console.log('Password :', password);


<!-- Trang 57 của NT334_NHOM8_CTF(1).pdf -->

![Minh chứng trang 57, ảnh 8](images/page-57-image-008.png)

![Minh chứng trang 57, ảnh 9](images/page-57-image-009.png)

Flag:  753dRe148axXmcD_u5
