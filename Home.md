# Generate Local SSL Certificate — Wiki

Tool berbasis shell script untuk membuat sertifikat SSL lokal yang ditandatangani Root CA sendiri. Berguna untuk pengembangan lokal agar browser mengakui HTTPS tanpa peringatan.

## Halaman Wiki

| Halaman | Deskripsi |
|---|---|
| [generate-ca](generate-ca) | Panduan lengkap membuat Root CA lokal |
| [generate-cert](generate-cert) | Panduan lengkap membuat sertifikat domain |
| [install-ca](install-ca) | Cara install Root CA ke sistem dan browser |
| [how-it-works](how-it-works) | Penjelasan teknis PKI, CA, CSR, dan SAN |
| [troubleshooting](troubleshooting) | Masalah umum dan solusinya |

---

## Quick Start

### 1. Download script

```bash
curl -fsSL https://raw.githubusercontent.com/cuytamvan/generate-ssl-for-local/main/generate-ca.sh -o generate-ca.sh
curl -fsSL https://raw.githubusercontent.com/cuytamvan/generate-ssl-for-local/main/generate-cert.sh -o generate-cert.sh
chmod +x generate-ca.sh generate-cert.sh
```

### 2. Buat Root CA (sekali saja)

```bash
./generate-ca.sh
```

Output: `ca-key.pem`, `ca.pem`

### 3. Install Root CA ke sistem

Lihat panduan lengkap di halaman [install-ca](install-ca).

### 4. Buat sertifikat domain

```bash
./generate-cert.sh
```

Output di `generated/<domain>/`

---

## Struktur Proyek

```
.
├── generate-ca.sh       # Script membuat Root CA
├── generate-cert.sh     # Script membuat sertifikat domain
├── ca.pem               # Root CA certificate (hasil generate)
├── ca-key.pem           # Root CA private key (hasil generate)
├── ca.srl               # Serial tracker (auto-generated)
├── password.txt         # Pass phrase CA key (opsional, di-gitignore)
└── generated/
    └── <domain>/
        ├── cert.csr
        ├── extfile.cnf
        ├── <domain>-key.pem   # atau cert-key.pem
        ├── <domain>-pub.pem   # atau cert.pem
        └── <domain>.pem       # atau fullchain.pem
```

## Prasyarat

- `openssl` terpasang di sistem
- `bash` (kompatibel dengan macOS dan Linux)

## Lisensi

Proyek ini bersifat open source. Gunakan bebas untuk keperluan pengembangan lokal.
