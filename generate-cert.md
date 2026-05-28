# generate-cert.sh

Script untuk membuat sertifikat SSL domain yang ditandatangani Root CA lokal.

> Sebelum menjalankan script ini, pastikan Root CA sudah dibuat dengan [`generate-ca.sh`](generate-ca).

---

## Cara Menjalankan

```bash
./generate-cert.sh
```

Atau langsung dari GitHub tanpa download:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/cuytamvan/generate-ssl-for-local/main/generate-cert.sh)
```

---

## Alur Interaktif

### 1. Domain Name

```
Input domain name (contoh: cuydev.local):
```

Nama domain utama yang akan dicover sertifikat. Wajib diisi. Contoh: `myapp.local`, `api.dev`, `edan.local`.

### 2. DNS Tambahan (Opsional)

```
Input DNS tambahan (optional, pisahkan dengan koma):
```

DNS alternatif yang dimasukkan ke SAN. Pisahkan dengan koma jika lebih dari satu.

Contoh: `api.myapp.local,admin.myapp.local`

Kosongkan (tekan Enter) jika tidak butuh DNS tambahan.

### 3. IP Address (Opsional)

```
Input IP (optional, default 127.0.0.1):
```

IP yang dimasukkan ke SAN. Default `127.0.0.1`. Berguna jika sertifikat dipakai untuk akses via IP langsung.

### 4. Penamaan File

```
Nama sertifikat berdasarkan domain (y/N):
```

Menentukan nama file output. Lihat bagian [Mode Penamaan File](#mode-penamaan-file) di bawah.

### 5. Pass Phrase CA Key

Script secara otomatis menggunakan pass phrase dari `password.txt` jika file tersebut ada dan tidak kosong. Jika tidak ada, script akan meminta input manual:

```
Masukan pass phrase CA key:
```

---

## Mode Penamaan File

### Mode Domain (`y`)

Nama file menggunakan bagian sebelum titik pertama dari domain.

Contoh domain `cuydev.local` → base `cuydev`:

| File | Keterangan |
|---|---|
| `cuydev-key.pem` | Private key |
| `cert.csr` | Certificate Signing Request |
| `extfile.cnf` | Konfigurasi SAN |
| `cuydev-pub.pem` | Sertifikat publik |
| `cuydev.pem` | Fullchain (cert + CA cert) |

### Mode Default (`N`)

| File | Keterangan |
|---|---|
| `cert-key.pem` | Private key |
| `cert.csr` | Certificate Signing Request |
| `extfile.cnf` | Konfigurasi SAN |
| `cert.pem` | Sertifikat publik |
| `fullchain.pem` | Fullchain (cert + CA cert) |

---

## SAN (Subject Alternative Name)

SAN default yang selalu disertakan:

```
DNS:<domain>
DNS:*.<domain>
IP:<ip>
```

Jika ada DNS tambahan, akan ditambahkan setelahnya:

```
DNS:<domain>,DNS:*.<domain>,IP:<ip>,DNS:<extra1>,DNS:<extra2>
```

Contoh untuk domain `cuydev.local` dengan DNS tambahan `api.cuydev.local` dan IP default:

```
subjectAltName=DNS:cuydev.local,DNS:*.cuydev.local,IP:127.0.0.1,DNS:api.cuydev.local
```

---

## Lokasi Output

Output disimpan di direktori **tempat script dijalankan** (`$PWD`):

```
$PWD/generated/<domain>/
```

Contoh jika dijalankan dari `/home/user/certs` dengan domain `myapp.local`:

```
/home/user/certs/generated/myapp.local/
```

---

## Detail Teknis

Algoritma dan format yang digunakan:

- Algoritma key: **RSA 4096-bit**
- Hash sertifikat: **SHA-256**
- Masa berlaku cert: **3650 hari** (~10 tahun)
- Format: **PEM**

Perintah yang dijalankan di balik layar:

```bash
# Generate private key
openssl genrsa -out cert-key.pem 4096

# Generate CSR
openssl req -new -sha256 -subj "/CN=<domain>" -key cert-key.pem -out cert.csr

# Generate extfile.cnf
echo "subjectAltName=DNS:<domain>,DNS:*.<domain>,IP:<ip>" > extfile.cnf

# Sign certificate with CA (pertama kali, buat serial baru)
openssl x509 -req -sha256 -days 3650 \
  -in cert.csr \
  -CA ca.pem \
  -CAkey ca-key.pem \
  -passin file:password.txt \
  -out cert.pem \
  -extfile extfile.cnf \
  -CAcreateserial

# Build fullchain
cat cert.pem ca.pem > fullchain.pem
```

### Tentang ca.srl (Serial File)

OpenSSL membutuhkan serial number unik untuk setiap sertifikat yang ditandatangani CA. File `ca.srl` menyimpan counter ini:

- Pertama kali menandatangani cert: flag `-CAcreateserial` digunakan, `ca.srl` dibuat otomatis.
- Cert berikutnya: `ca.srl` sudah ada, counter di-increment otomatis.

---

## Penggunaan Sertifikat di Web Server

### Nginx

```nginx
server {
    listen 443 ssl;
    server_name myapp.local;

    ssl_certificate     /path/to/generated/myapp.local/fullchain.pem;
    ssl_certificate_key /path/to/generated/myapp.local/cert-key.pem;
}
```

### Apache

```apache
SSLCertificateFile    /path/to/generated/myapp.local/cert.pem
SSLCertificateKeyFile /path/to/generated/myapp.local/cert-key.pem
SSLCertificateChainFile /path/to/ca.pem
```

### Node.js / Express

```js
const https = require('https');
const fs = require('fs');

const options = {
  key: fs.readFileSync('/path/to/generated/myapp.local/cert-key.pem'),
  cert: fs.readFileSync('/path/to/generated/myapp.local/fullchain.pem'),
};

https.createServer(options, app).listen(443);
```

---

## Langkah Selanjutnya

Jika browser masih menampilkan peringatan setelah sertifikat dibuat, pastikan Root CA sudah diinstall ke sistem. Lihat: [install-ca](install-ca)
