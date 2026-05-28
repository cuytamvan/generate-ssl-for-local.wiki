# How It Works — Cara Kerja

Halaman ini menjelaskan konsep teknis di balik tool ini: apa itu CA, bagaimana sertifikat SSL bekerja, dan mengapa pendekatan ini aman untuk pengembangan lokal.

---

## Public Key Infrastructure (PKI)

PKI adalah sistem yang mengatur pembuatan, distribusi, dan verifikasi sertifikat digital. Komponen utamanya:

| Komponen | Peran |
|---|---|
| **CA (Certificate Authority)** | Entitas yang dipercaya untuk menandatangani sertifikat |
| **Private Key** | Kunci rahasia untuk menandatangani atau mendekripsi |
| **Public Key / Certificate** | Kunci publik yang dibagikan ke siapa saja |
| **CSR (Certificate Signing Request)** | Permintaan pembuatan sertifikat yang dikirim ke CA |

---

## Alur Pembuatan Sertifikat

```
┌─────────────────────────────────────────────────────┐
│                   generate-ca.sh                    │
│                                                     │
│  openssl genrsa → ca-key.pem (private, encrypted)  │
│  openssl req -x509 → ca.pem (self-signed cert)     │
└─────────────────────────────────────────────────────┘
                          │
                          │ ca-key.pem + ca.pem
                          ▼
┌─────────────────────────────────────────────────────┐
│                  generate-cert.sh                   │
│                                                     │
│  1. openssl genrsa → cert-key.pem (private)        │
│  2. openssl req -new → cert.csr (signing request)  │
│  3. Tulis extfile.cnf (SAN config)                 │
│  4. openssl x509 -req → cert.pem (signed by CA)   │
│  5. cat cert.pem + ca.pem → fullchain.pem          │
└─────────────────────────────────────────────────────┘
```

---

## Root CA (Certificate Authority)

Root CA adalah "jangkar kepercayaan" (trust anchor). Sertifikat ini:

- **Self-signed**: ditandatangani oleh dirinya sendiri.
- **Dipercaya secara eksplisit**: harus diinstall ke OS/browser secara manual.
- **Menandatangani sertifikat domain**: menggunakan private key CA untuk memvalidasi sertifikat lain.

Analoginya: Root CA seperti notaris. Browser percaya pada notaris (CA), sehingga dokumen (sertifikat domain) yang distempel notaris juga dipercaya.

---

## CSR (Certificate Signing Request)

CSR adalah file yang berisi:
- **Public key** dari sertifikat yang akan dibuat.
- **Informasi identitas** (Subject, Common Name).
- **Signature** menggunakan private key yang berpasangan.

CSR dikirimkan ke CA (dalam hal ini Root CA lokal kita), yang kemudian memverifikasi dan menandatangani untuk menghasilkan sertifikat final.

---

## SAN (Subject Alternative Name)

SAN adalah ekstensi sertifikat yang mencantumkan daftar domain dan IP yang dicakup sertifikat. Browser modern **mengabaikan Common Name** dan hanya mengakui SAN.

Contoh `extfile.cnf` yang dihasilkan:

```
subjectAltName=DNS:myapp.local,DNS:*.myapp.local,IP:127.0.0.1
```

| Entry | Artinya |
|---|---|
| `DNS:myapp.local` | Mencakup domain `myapp.local` |
| `DNS:*.myapp.local` | Wildcard — mencakup semua subdomain seperti `api.myapp.local` |
| `IP:127.0.0.1` | Mencakup akses via IP `127.0.0.1` |

---

## Chain of Trust

Saat browser mengakses `https://myapp.local`, ia melakukan:

```
Browser menerima sertifikat dari server
         │
         ▼
  Sertifikat ditandatangani oleh siapa?
         │
         ▼
  "Local Root CA" (dibaca dari fullchain.pem)
         │
         ▼
  Apakah "Local Root CA" ada di daftar trust store?
         │
    ┌────┴────┐
    │         │
   Ya        Tidak
    │         │
    ▼         ▼
 Percaya ✓  Peringatan ✗
```

Itulah mengapa Root CA **harus diinstall** ke sistem terlebih dahulu.

---

## Fullchain vs Cert

| File | Isi | Digunakan untuk |
|---|---|---|
| `cert.pem` / `<domain>-pub.pem` | Hanya sertifikat domain | Tidak direkomendasikan sendiri |
| `fullchain.pem` / `<domain>.pem` | Sertifikat domain + sertifikat CA | Konfigurasi server (Nginx, Apache) |

Fullchain diperlukan agar browser yang belum punya CA di trust store-nya tetap bisa membangun chain of trust dari sertifikat domain ke Root CA.

---

## Keamanan Pass Phrase

Private key CA (`ca-key.pem`) dienkripsi menggunakan AES-256 dengan pass phrase. Ini memastikan:

- File `ca-key.pem` tidak bisa digunakan tanpa pass phrase, bahkan jika file bocor.
- `password.txt` (jika disimpan) memiliki permission `600` — hanya bisa dibaca oleh owner.

> Untuk lingkungan produksi, jangan pernah menyimpan pass phrase di file. Gunakan HSM atau secret manager.

---

## Mengapa Tidak Menggunakan Sertifikat Self-Signed Langsung?

Sertifikat self-signed (tanpa CA terpisah) memiliki kelemahan:

- Harus diinstall satu per satu untuk setiap domain.
- Tidak mendukung wildcard dengan mudah.
- Lebih sulit dikelola jika ada banyak domain lokal.

Dengan pendekatan **CA lokal + domain cert**:
- Install CA sekali → semua domain yang ditandatangani CA tersebut langsung dipercaya.
- Wildcard (`*.domain.local`) didukung via SAN.
- Mudah membuat cert baru untuk domain berbeda tanpa setup ulang.
