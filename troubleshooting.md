# Troubleshooting

Daftar masalah umum dan cara mengatasinya.

---

## Browser Masih Menampilkan Peringatan SSL

**Gejala:** Browser menampilkan "Your connection is not private" atau "NET::ERR_CERT_AUTHORITY_INVALID" meskipun sertifikat sudah dibuat.

**Penyebab & Solusi:**

1. **Root CA belum diinstall ke sistem.**
   Ikuti panduan di [install-ca](install-ca).

2. **Browser belum direstart setelah install CA.**
   Tutup semua jendela browser dan buka kembali.

3. **Firefox menggunakan trust store sendiri.**
   Import `ca.pem` langsung di Firefox: Settings > Privacy & Security > Certificates > View Certificates > Authorities > Import.

4. **Sertifikat dibuat sebelum CA diinstall.**
   Ini tidak masalah — urutan tidak berpengaruh. Yang penting CA sudah terinstall saat browser mengakses domain.

---

## Error: `openssl tidak ditemukan di sistem`

**Gejala:**
```
Error: openssl tidak ditemukan di sistem.
```

**Solusi:**

```bash
# macOS (via Homebrew)
brew install openssl

# Ubuntu / Debian
sudo apt update && sudo apt install openssl

# Fedora / RHEL
sudo dnf install openssl

# Arch Linux
sudo pacman -S openssl
```

Verifikasi instalasi:
```bash
openssl version
```

---

## Error: `file CA cert tidak ditemukan`

**Gejala:**
```
Error: file CA cert tidak ditemukan: /path/to/ca.pem
```

**Penyebab:** `generate-cert.sh` dijalankan sebelum `generate-ca.sh`, atau dijalankan dari direktori berbeda.

**Solusi:**
- Jalankan `generate-ca.sh` terlebih dahulu.
- Pastikan script dijalankan dari direktori yang sama tempat `ca.pem` dan `ca-key.pem` berada.

---

## Error: `pass phrase wajib diisi`

**Gejala:**
```
Error: pass phrase wajib diisi.
```

**Solusi:** Pass phrase tidak boleh kosong. Masukkan pass phrase minimal 4 karakter saat diminta.

---

## Error: `konfirmasi pass phrase tidak sama`

**Gejala:**
```
Error: konfirmasi pass phrase tidak sama.
```

**Solusi:** Ketik ulang pass phrase dengan tepat sama. Perhatikan huruf kapital dan spasi.

---

## Error: `bad decrypt` atau `wrong password`

**Gejala:** Error saat menandatangani cert, biasanya mengandung kata `bad decrypt` atau `wrong password`.

**Penyebab:** Pass phrase yang dimasukkan (atau yang ada di `password.txt`) tidak cocok dengan `ca-key.pem`.

**Solusi:**

1. Periksa isi `password.txt`:
   ```bash
   cat password.txt
   ```

2. Jika pass phrase lupa, tidak ada cara memulihkannya. Buat ulang Root CA:
   ```bash
   ./generate-ca.sh
   ```
   > Semua sertifikat domain lama harus dibuat ulang setelah CA dibuat ulang.

---

## Error: `file password kosong`

**Gejala:**
```
Error: file password kosong: /path/to/password.txt
```

**Penyebab:** File `password.txt` ada tapi tidak berisi teks apapun.

**Solusi:**
- Hapus file `password.txt` (script akan meminta input manual), atau
- Isi file dengan pass phrase yang benar:
  ```bash
  echo "passphrase_anda" > password.txt
  chmod 600 password.txt
  ```

---

## Sertifikat Tidak Mencakup Subdomain

**Gejala:** Browser menampilkan peringatan untuk `api.myapp.local` padahal sertifikat dibuat untuk `myapp.local`.

**Penyebab:** SAN wildcard (`DNS:*.myapp.local`) hanya mencakup satu level subdomain. `sub.api.myapp.local` tidak dicakup oleh `*.myapp.local`.

**Solusi:**

- Untuk `api.myapp.local` → sudah tercakup oleh `DNS:*.myapp.local`. ✓
- Untuk `sub.api.myapp.local` → buat sertifikat baru untuk `api.myapp.local`, atau tambahkan `api.myapp.local` sebagai DNS tambahan saat membuat cert untuk `myapp.local`.

---

## Domain Tidak Bisa Diakses via HTTPS

**Gejala:** Browser tidak bisa koneksi sama sekali, bukan hanya peringatan sertifikat.

**Penyebab:** Ini bukan masalah sertifikat, tapi masalah DNS atau web server.

**Checklist:**

1. Apakah domain sudah diarahkan ke `127.0.0.1` di `/etc/hosts`?
   ```bash
   cat /etc/hosts | grep myapp.local
   # Harus ada: 127.0.0.1 myapp.local
   ```
   Jika belum, tambahkan:
   ```bash
   echo "127.0.0.1 myapp.local" | sudo tee -a /etc/hosts
   ```

2. Apakah web server sudah berjalan dan dikonfigurasi dengan sertifikat yang benar?

3. Apakah port 443 terbuka dan web server mendengarkan di port tersebut?
   ```bash
   curl -v https://myapp.local --cacert ca.pem
   ```

---

## Verifikasi Sertifikat Manual

Untuk mendiagnosis masalah sertifikat:

```bash
# Lihat detail sertifikat
openssl x509 -in generated/myapp.local/cert.pem -text -noout

# Verifikasi sertifikat terhadap CA
openssl verify -CAfile ca.pem generated/myapp.local/cert.pem

# Cek SAN yang ada di sertifikat
openssl x509 -in generated/myapp.local/cert.pem -text -noout | grep -A1 "Subject Alternative Name"

# Cek masa berlaku
openssl x509 -in generated/myapp.local/cert.pem -noout -dates
```

---

## Sertifikat Expired

**Gejala:** Browser melaporkan sertifikat sudah kedaluwarsa.

**Solusi:** Buat ulang sertifikat domain:

```bash
./generate-cert.sh
```

Masukkan domain yang sama. File output lama akan ditimpa.

> Sertifikat domain dibuat dengan masa berlaku 3650 hari (~10 tahun), jadi ini jarang terjadi untuk penggunaan lokal.
