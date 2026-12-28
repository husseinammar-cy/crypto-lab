<!-- banner -->
<p align="center"><img src="docs/banner.svg" alt="CryptoLab" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript">
</p>
<!-- /banner -->

<p align="center"><img src="docs/screenshot.png" alt="CryptoLab screenshot" width="90%"></p>

# crypto-lab
Encrypt, decrypt, and hash text using real cryptographic algorithms — all running client-side in the browser
**[🌐 جرّب المشروع مباشرة](https://husseinammar-cy.github.io/crypto-lab/)**

# 🔐 CryptoLab — مكتبة التشفير التفاعلية

منصة ويب تفاعلية تجمع أهم خوارزميات التشفير في مكان واحد،
مع شرح مبسّط لكل خوارزمية وإمكانية التشفير وفك التشفير مباشرة من المتصفح
---

## ✨ المميزات

- تشفير وفك تشفير مباشر بدون سيرفر — كل العمليات في المتصفح
- شرح مبسّط لكل خوارزمية وتاريخها ونقاط قوتها وضعفها
- واجهة عربية احترافية مع دعم RTL كامل

---

## 🔑 الخوارزميات المدعومة

### Symmetric Encryption
| الخوارزمية | المفتاح | الحالة |
|---|---|---|
| AES-256 (CBC/ECB) | 256-bit | ✅ آمن |
| ChaCha20-Poly1305 | 256-bit | ✅ آمن |
| DES / 3DES | 56/168-bit | ⚠️ قديم |

### Asymmetric Encryption
| الخوارزمية | المفتاح | الاستخدام |
|---|---|---|
| RSA-OAEP | 2048/4096-bit | تشفير + توقيع |
| ECDH (P-256/P-384) | ECC | تبادل مفاتيح |

### Hash Functions
| الخوارزمية | الحجم | الحالة |
|---|---|---|
| MD5 | 128-bit | ❌ مكسور |
| SHA-1 | 160-bit | ❌ مكسور |
| SHA-256 | 256-bit | ✅ آمن |
| SHA-512 | 512-bit | ✅ آمن |
| HMAC-SHA256 | 256-bit | ✅ آمن |
| PBKDF2 | 256-bit | ✅ كلمات مرور |

### Classical Ciphers
- Caesar Cipher · Vigenère · Atbash · XOR

### Encoding
- Base64 · Hex · Binary · URL Encode · ROT13

---

## 🛠️ التقنيات المستخدمة

- Vanilla HTML/CSS/JS — بدون frameworks أو dependencies
- Web Crypto API — للعمليات الأمنية الحقيقية (AES, RSA, ECDH, HMAC, PBKDF2)
- Zero backend — كل العمليات تعمل client-side بالكامل

---

## 🚀 التشغيل المحلي

`bash
git clone https://github.com/username/cryptolab.git
cd cryptolab
# افتح index.html مباشرة في المتصفح
open index.html


<!-- author-footer -->
---

<div align="center">

**Developed by [Hussein Ammar](https://github.com/husseinammar-cy)** · حسين عمار

</div>
