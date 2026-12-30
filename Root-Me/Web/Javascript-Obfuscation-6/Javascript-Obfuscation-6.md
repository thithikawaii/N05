# Javascript Obfuscation 6

**Nguồn:** `NT334_NHOM8_CTF(1).pdf`  
**Người thực hiện:** Thái Thị Kim Quyên

> Bản chuyển đổi từ PDF; ảnh minh chứng được giữ trong `images/`.

---

<!-- Trang 57 của NT334_NHOM8_CTF(1).pdf -->

## Javascript - Obfuscation 6

![Minh chứng trang 57, ảnh 1](images/page-57-image-001.png)

Khi xem qua web thì có vẻ bài này là về  web xem phim lậu giả lập RMovies, đang mở phim

1

The Ice Scream (1998)

![Minh chứng trang 57, ảnh 2](images/page-57-image-002.png)


<!-- Trang 58 của NT334_NHOM8_CTF(1).pdf -->

Check thử  index.html  xem sao.

![Minh chứng trang 58, ảnh 3](images/page-58-image-003.png)

Có các script được nạp vào là  scripts/jquery_min.js ,  scripts/cipher.js  và  thẻ  <script>

2

inline bị obfuscate.

Đầu tiên là  scripts/cipher.js  (~78 KB, bị obfuscate nặng bằng  obfuscator.io ), sau đó em

deobfuscate rồi tìm hiểu về source. File này có chức năng là giải mã link phim trên

 index.html , có "chìa khóa" để tự giải mã trang ẩn  movies/revolution.html . Ở đây em sẽ nói

cụ thể sau. Ở trên encrypted cyberlocker link, em bấm thử vào nút play video thì nó giải mã

chuỗi đó nhưng thu lại không phải là flag.

![Minh chứng trang 58, ảnh 4](images/page-58-image-004.png)

Source  cipher.js  sau khi deobfuscate


<!-- Trang 59 của NT334_NHOM8_CTF(1).pdf -->

const crypto = require('crypto');

const Nr = 14;  const Nk = 8;

function MD5(buf) {    return crypto.createHash('md5').update(buf).digest();  }

const Base64 = {    decode(str) {      return Buffer.from(str, 'base64');    },  };

function openSSLKey(passwordBuf, salt) {    const rounds = Nr >= 12 ? 3 : 2;    const passAndSalt = Buffer.concat([passwordBuf, salt]);

  const hashes = [];    hashes[0] = MD5(passAndSalt);    let derived = hashes[0];

  for (let i = 1; i < rounds; i++) {      hashes[i] = MD5(Buffer.concat([hashes[i - 1], passAndSalt]));      derived = Buffer.concat([derived, hashes[i]]);    }

  return {      key: derived.subarray(0, 4 * Nk),      iv: derived.subarray(4 * Nk, 4 * Nk + 16),    };  }  function rawDecrypt(ciphertext, key, iv) {    const decipher = crypto.createDecipheriv('aes-256-cbc', key, iv);    return Buffer.concat([decipher.update(ciphertext), decipher.final()]).toString('utf8');  }

function Ox5f8(openSslBase64, password) {    const raw = Base64.decode(openSslBase64);    const salt = raw.subarray(8, 16);    const { key, iv } = openSSLKey(Buffer.from(password, 'utf8'), salt);    const ciphertext = raw.subarray(16);

  return rawDecrypt(ciphertext, key, iv);  }

module.exports = { Nr, Nk, openSSLKey, rawDecrypt, Ox5f8 };

  

Tiếp đến là  thẻ  <script>  inline bị obfuscate.

2

Inline script 1 (~5 KB): chạy khi event  window.load  xảy ra. Sau khi deobfuscate/chạy thử

trong sandbox, script này in ra console thông báo  "If you see this, you opened up the

right tool!"  và chèn  chuỗi base64 vào thẻ  #boxed-ciphered-url :

1


<!-- Trang 60 của NT334_NHOM8_CTF(1).pdf -->

 <center>VTJGc2RHVmtYMStQSElsT3hRbzM1V3B3QVo2TmNZNm84cEJ4SGpnODZEM1l1czNTNFBIRFNQZ2p1cytV

cER0azdEQm1xY1JUVlk0dHZkd29wMmVycm1hdE1HUGdlZkt3M2lkR2luUXhIY009</center> .

![Minh chứng trang 60, ảnh 5](images/page-60-image-005.png)

Giải mã lớp bên ngoài thì thu được chuỗi bắt đầu bằng  U2FsdGVkX1...  - định dạng

ciphertext OpenSSL  Salted_  mã hóa Base64:

 U2FsdGVkX1+PHIlOxQo35WpwAZ6NcY6o8pBxHjg86D3Yus3S4PHDSPgjus+UpDtk7DBmqcRTVY4tvdwop2errmat

MGPgefKw3idGinQxHcM= .

![Minh chứng trang 60, ảnh 6](images/page-60-image-006.png)

Inline script 2 (~12.5 KB): gắn event  click  vào nút  .play-button . Sau đó, lấy năm phát

hành  1998  từ DOM, tạo khóa  "rmovies.love" + (u[0] + u[2]) + year

( rmovie.love16106127361998 ), giải mã base64 lớp ngoài bằng  atob , gọi hàm  0x5f8()  để

giải mã AES-256-CBC rồi chèn URL kết quả vào  #boxed-unciphered-url .

Source inline script 2


<!-- Trang 61 của NT334_NHOM8_CTF(1).pdf -->

const playButton = document.getElementsByClassName('play-button')[0];

const uncipheredBoxHtml =    "<div id='boxed-unciphered-url'><b> &#160 Here is the unciphered cyberlocker link: </b></

playButton.addEventListener('click', handlePlayClick);

function handlePlayClick() {    this.classList.toggle('active');

  const u = [622295868, 805306368, 988316868, 9883146268, 404531368];

  const releaseYear = document      .querySelector('div.meta:nth-child(5) > div:nth-child(3) > span:nth-child(2)')      .innerText.match(/\d{4}/g)      .toString();

  const keySuffix = (u[0] + u[2]).toString() + releaseYear;

  const outerBase64 = document.querySelector('#boxed-ciphered-url > center:nth-child(2)').i    const openSslCiphertext = atob(outerBase64);

  const decryptedUrl = Ox5f8(openSslCiphertext, 'rmovies.love' + keySuffix);

  document.getElementById('player').innerHTML += uncipheredBoxHtml;    document.getElementById('boxed-unciphered-url').innerHTML +=      '<center>' + decryptedUrl + '</center>';

  console.log('You clicked the play button! Hence, the link is now decoded!');  }

  

Giờ thì em đã hiểu đại khái các script được nạp vào bài này. Tiếp đến, em dò thử web còn gì

không thì thấy trong mục phim gợi ý bên dưới trang  index.html  có bộ phim To revolt or not

to revolt dùng ảnh poster  images/films/fflag.jpg  trỏ đến trang  movies/revolution.html .


<!-- Trang 62 của NT334_NHOM8_CTF(1).pdf -->

![Minh chứng trang 62, ảnh 7](images/page-62-image-007.png)


<!-- Trang 63 của NT334_NHOM8_CTF(1).pdf -->

![Minh chứng trang 63, ảnh 8](images/page-63-image-008.png)

Bấm thử nút play thì nó không decrypt cho mình.

![Minh chứng trang 63, ảnh 9](images/page-63-image-009.png)

Xem qua source bài này.

![Minh chứng trang 63, ảnh 10](images/page-63-image-010.png)

Bài này nạp script defer như lúc nãy, ngoài ra còn nạp thêm  script  detector.js  để phát

1

hiện kích thước cửa sổ + độ trễ và phát event  devtoolschange  và nhiều thứ khác (những cái

này dùng để chống debug, anti-devtools). Ngoài ra, nó không nạp script  cipher.js  vào nên

đó là lý do mà em bấm nút play mà nó không decrypt cho mình.


<!-- Trang 64 của NT334_NHOM8_CTF(1).pdf -->

![Minh chứng trang 64, ảnh 11](images/page-64-image-011.png)

Mò thêm  chút thì em thấy phim này thực chất là ra mắt vào ngày  24-06-1793  chứ không

1

phải  1789  như trên tiêu đề lúc nãy.

![Minh chứng trang 64, ảnh 12](images/page-64-image-012.png)

Sau khi hiểu được phần trước thì phần này ta biết luôn key là  rmovies.love16106127361793

Lúc này em đã có key, có cipher cũng như biết được cách mã hóa rồi thì tới đây đơn giản,

chỉ cần viết script giải là xong.


<!-- Trang 65 của NT334_NHOM8_CTF(1).pdf -->

const crypto = require('crypto');

function opensslAes256CbcDecrypt(b64OpenSsl, password) {    const raw = Buffer.from(b64OpenSsl, 'base64');    if (raw.subarray(0, 8).toString('ascii') !== 'Salted__') {      throw new Error('Missing OpenSSL Salted__ header');    }    const salt = raw.subarray(8, 16);    const ciphertext = raw.subarray(16);

  const passBuf = Buffer.from(password, 'utf8');    let derived = Buffer.alloc(0);    let prev = Buffer.alloc(0);    while (derived.length < 48) {      prev = crypto.createHash('md5').update(Buffer.concat([prev, passBuf, salt])).digest();      derived = Buffer.concat([derived, prev]);    }    const key = derived.subarray(0, 32);    const iv = derived.subarray(32, 48);

  const decipher = crypto.createDecipheriv('aes-256-cbc', key, iv);    return Buffer.concat([decipher.update(ciphertext), decipher.final()]).toString('utf8');  }

const u = [622295868, 805306368, 988316868, 9883146268, 404531368];  const prefix = 'rmovies.love' + String(u[0] + u[2]);

const targets = [    {      name: 'index.html (The Ice Scream)',      year: '1998',      outerB64:        'VTJGc2RHVmtYMStQSElsT3hRbzM1V3B3QVo2TmNZNm84cEJ4SGpnODZEM1l1czNTNFBIRFNQZ2p1cytVcER0    },    {      name: 'movies/revolution.html (To revolt or not to revolt)',      year: '1793',      outerB64:        'VTJGc2RHVmtYMS9DTmlvRHI3R0lwVFNncVMwV21XSXphNmY5cnNIMjBuYmhNN2k4bXA4K3FyMjNLa0x0QUhX    },  ];

for (const t of targets) {    const innerB64 = Buffer.from(t.outerB64, 'base64').toString('utf8');    const key = prefix + t.year;    const plain = opensslAes256CbcDecrypt(innerB64, key);    console.log(`[${t.name}]`);    console.log(`  Key   : ${key}`);    console.log(`  URL   : ${plain}`);  }

  


<!-- Trang 66 của NT334_NHOM8_CTF(1).pdf -->

![Minh chứng trang 66, ảnh 13](images/page-66-image-013.png)

![Minh chứng trang 66, ảnh 14](images/page-66-image-014.png)

Flag:  D3obfusc4tion_for_v1ct0ry
