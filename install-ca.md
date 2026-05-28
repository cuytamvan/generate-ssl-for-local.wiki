# Install Root CA ke Sistem

Setelah Root CA (`ca.pem`) dibuat, CA tersebut harus diinstall ke sistem agar browser dan OS mempercayai sertifikat domain yang ditandatanganinya.

> Install Root CA hanya perlu dilakukan **sekali per perangkat**. Semua sertifikat domain yang dibuat dengan CA yang sama akan otomatis dipercaya.

---

## macOS

### Via Keychain Access (GUI)

1. Buka aplikasi **Keychain Access** (cari di Spotlight: `Keychain Access`).
2. Pilih keychain **System** di panel kiri.
3. Pilih menu **File > Import Items...** dan buka file `ca.pem`.
4. Cari sertifikat yang baru diimport (biasanya bernama sesuai Common Name, contoh: `Local Root CA`).
5. Klik dua kali sertifikat → expand bagian **Trust**.
6. Ubah **"When using this certificate"** menjadi **Always Trust**.
7. Tutup dialog → masukkan password admin jika diminta.

### Via Terminal

```bash
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain ca.pem
```

> Setelah install, restart browser agar perubahan efektif.

---

## Windows

### Via MMC (Microsoft Management Console)

1. Tekan `Win + R`, ketik `mmc`, tekan Enter.
2. Pilih **File > Add/Remove Snap-in**.
3. Pilih **Certificates** → klik **Add**.
4. Pilih **Computer account** → **Local computer** → **Finish** → **OK**.
5. Expand **Trusted Root Certification Authorities > Certificates**.
6. Klik kanan → **All Tasks > Import**.
7. Ikuti wizard, pilih file `ca.pem`.
8. Pastikan disimpan ke **Trusted Root Certification Authorities**.

### Via PowerShell (Admin)

```powershell
Import-Certificate -FilePath "ca.pem" -CertStoreLocation Cert:\LocalMachine\Root
```

> Jalankan PowerShell sebagai Administrator.

---

## Linux

### Ubuntu / Debian

```bash
sudo cp ca.pem /usr/local/share/ca-certificates/local-root-ca.crt
sudo update-ca-certificates
```

### Fedora / RHEL / CentOS

```bash
sudo cp ca.pem /etc/pki/ca-trust/source/anchors/local-root-ca.crt
sudo update-ca-trust
```

### Arch Linux

```bash
sudo cp ca.pem /etc/ca-certificates/trust-source/anchors/local-root-ca.crt
sudo trust extract-compat
```

---

## Browser

Beberapa browser menggunakan trust store sendiri (tidak otomatis ikut sistem).

### Firefox

Firefox menggunakan certificate store sendiri:

1. Buka **Settings > Privacy & Security**.
2. Scroll ke bagian **Certificates** → klik **View Certificates**.
3. Tab **Authorities** → klik **Import**.
4. Pilih file `ca.pem`.
5. Centang **"Trust this CA to identify websites"** → klik **OK**.

### Chrome / Edge

Chrome dan Edge pada umumnya menggunakan trust store OS. Setelah install ke sistem (macOS/Windows/Linux), restart browser sudah cukup.

Jika masih bermasalah di Linux, install ke NSS database:

```bash
# Install libnss3-tools jika belum ada
sudo apt install libnss3-tools

# Tambahkan CA ke Chrome
certutil -d sql:$HOME/.pki/nssdb -A -t "C,," -n "Local Root CA" -i ca.pem

# Tambahkan CA ke Chromium
certutil -d sql:$HOME/snap/chromium/current/.pki/nssdb -A -t "C,," -n "Local Root CA" -i ca.pem
```

---

## Verifikasi Instalasi

Setelah install, verifikasi apakah CA sudah dipercaya:

```bash
# macOS
security find-certificate -c "Local Root CA" /Library/Keychains/System.keychain

# Linux — cek apakah CA dikenali
openssl verify -CAfile ca.pem generated/myapp.local/cert.pem
# Output yang benar: generated/myapp.local/cert.pem: OK

# Verifikasi sertifikat domain
openssl s_client -connect myapp.local:443 -CAfile ca.pem
```

---

## Uninstall Root CA

### macOS

```bash
sudo security delete-certificate -c "Local Root CA" /Library/Keychains/System.keychain
```

### Windows (PowerShell Admin)

```powershell
Get-ChildItem Cert:\LocalMachine\Root | Where-Object { $_.Subject -like "*Local Root CA*" } | Remove-Item
```

### Linux (Ubuntu/Debian)

```bash
sudo rm /usr/local/share/ca-certificates/local-root-ca.crt
sudo update-ca-certificates --fresh
```
