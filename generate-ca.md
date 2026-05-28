# generate-ca.sh

Script untuk membuat Root CA (Certificate Authority) lokal yang akan digunakan menandatangani sertifikat domain.

> Root CA hanya perlu dibuat **sekali**. Setelah itu, gunakan [`generate-cert.sh`](generate-cert) untuk membuat sertifikat domain sebanyak yang dibutuhkan.

---

## Cara Menjalankan

```bash
./generate-ca.sh
```

Atau langsung dari GitHub tanpa download:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/cuytamvan/generate-ssl-for-local/main/generate-ca.sh)
```

---

## Alur Interaktif

Script akan meminta input berikut secara berurutan:

### 1. CA Common Name

```
Input CA Common Name (default: Local Root CA):
```

Nama yang akan muncul di sertifikat Root CA. Defaultnya `Local Root CA`, bisa diisi nama custom seperti `MyDev CA`.

### 2. Masa Berlaku CA

```
Masa berlaku CA dalam hari (default: 3650):
```

Satuan hari. Default `3650` ≈ 10 tahun. Harus berupa angka bulat positif.

### 3. Pass Phrase CA Key

```
Masukan pass phrase baru untuk CA key:
Ulangi pass phrase:
```

Pass phrase digunakan untuk mengenkripsi `ca-key.pem`. Wajib diisi. Konfirmasi harus sama dengan input pertama.

### 4. Simpan Pass Phrase ke `password.txt`

```
Simpan pass phrase ke password.txt (y/N):
```

Jika `y`, pass phrase disimpan ke file `password.txt` dengan permission `600`. File ini akan digunakan otomatis oleh `generate-cert.sh` sehingga tidak perlu input manual setiap kali membuat cert domain.

---

## Output

| File | Keterangan |
|---|---|
| `ca-key.pem` | Private key Root CA (terenkripsi AES-256 dengan pass phrase) |
| `ca.pem` | Sertifikat Root CA (self-signed, public) |
| `password.txt` | Pass phrase (opsional, jika memilih disimpan) |

---

## Catatan Penting

### Overwrite Proteksi

Jika `ca-key.pem` atau `ca.pem` sudah ada, script akan meminta konfirmasi sebelum menimpa:

```
File CA sudah ada. Overwrite (y/N):
```

Jawab `y` untuk melanjutkan, `N` atau Enter untuk membatalkan.

### Reset Serial Number

Jika CA dibuat ulang (overwrite), file `ca.srl` lama akan dihapus otomatis. Ini mencegah konflik serial number antara sertifikat lama dan baru.

> **Peringatan:** Jika CA dibuat ulang, semua sertifikat domain yang sudah dibuat sebelumnya **tidak lagi valid** dan harus dibuat ulang.

---

## Detail Teknis

Script menggunakan openssl dengan spesifikasi:

- Algoritma key: **RSA 4096-bit**
- Enkripsi key: **AES-256**
- Hash sertifikat: **SHA-256**
- Format: **PEM**

Perintah yang dijalankan di balik layar:

```bash
# Generate encrypted private key
openssl genrsa -aes256 -passout "pass:<passphrase>" -out ca-key.pem 4096

# Generate self-signed certificate
openssl req -x509 -new -sha256 -days <days> \
  -subj "/CN=<common_name>" \
  -key ca-key.pem \
  -passin "pass:<passphrase>" \
  -out ca.pem
```

---

## Langkah Selanjutnya

Setelah Root CA berhasil dibuat:

1. **Install Root CA ke sistem** — agar browser dan OS percaya pada cert yang ditandatangani CA ini. Lihat: [install-ca](install-ca)
2. **Buat sertifikat domain** — lihat: [generate-cert](generate-cert)
