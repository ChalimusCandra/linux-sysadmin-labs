# Incident Post-Mortem: SadServers — Cape Town (*Borked Nginx*)

| Atribut | Detail |
|---|---|
| **Platform** | [SadServers](https://sadservers.com) |
| **Skenario** | **Cape Town** — *Borked Nginx* |
| **Tingkat Kesulitan** | Medium |
| **Topik Teknis** | `systemd`, `LimitNOFILE`, `nginx -t`, `journalctl -xeu nginx`, Double Fault Troubleshooting |

---

## 1. Ringkasan Insiden (Incident Summary)

Pada skenario **Cape Town**, web server **Nginx** gagal menyala sehingga trafik HTTP di port `80` tidak dapat diakses (`Connection refused`). Masalah ini ternyata disebabkan oleh **double fault** (dua kesalahan berlapis): konfigurasi limit file descriptor pada unit service `systemd` Nginx dan kesalahan sintaks pada file konfigurasi Nginx.

**Kriteria Keberhasilan:**
1. Service `nginx` kembali berjalan normal (`active (running)`).
2. Permintaan HTTP ke `localhost` / `127.0.0.1` pada port `80` merespons dengan status `200 OK`.

---

## 2. Investigasi Awal (Investigation)

### A. Pemeriksaan Lingkungan Awal & Resolusi Lokal (`/etc/hosts`)
Langkah pertama adalah memeriksa isi direktori awal dan menguji akses HTTP ke port `80` dengan `curl -I 127.0.0.1:80`. Hasil `curl` mengembalikan `Connection refused` (detail screenshot error lihat pada bagian [Troubleshoot / Kesalahan Umum](#5-troubleshoot--kesalahan-umum)).

```bash
ls -l
curl -I 127.0.0.1:80
```

![Pemeriksaan direktori awal dengan ls -l](./images/cape-town/verifikasi%20file%20awal.png)

Untuk memastikan tidak ada masalah resolusi nama `localhost` atau loopback, isi `/etc/hosts` diperiksa:

```bash
sudo nano /etc/hosts
```

![Isi /etc/hosts menunjukkan konfigurasi localhost dan loopback normal](./images/cape-town/cek%20file%20etc_hosts.png)

**Temuan:**
- Konfigurasi `/etc/hosts` normal (`127.0.0.1 localhost` dan `::1 ip6-localhost ip6-loopback` tersedia), sehingga kegagalan koneksi bukan berasal dari resolusi host.

### B. Pemeriksaan Status Service & Unit File `systemd`
Pengecekan `sudo systemctl status nginx` menunjukkan service berstatus `failed` akibat `ExecStartPre=/usr/sbin/nginx -t` keluar dengan `status=1/FAILURE` dan pesan `nginx: [emerg] unexpected ";" in /etc/nginx/sites-enabled/default:1` (screenshot error ada pada bagian [Troubleshoot / Kesalahan Umum](#5-troubleshoot--kesalahan-umum)).

Selain itu, pemeriksaan pada unit file `/etc/systemd/system/nginx.service` menemukan parameter bermasalah **`LimitNOFILE=10`** yang membatasi jumlah *file descriptor* terlalu rendah untuk kebutuhan Nginx.

---

## 3. Akar Masalah (Root Cause)

Insiden disebabkan oleh **double fault** pada dua lapisan berbeda:
1. **Lapisan `systemd` (`/etc/systemd/system/nginx.service`):** Terdapat direktif `LimitNOFILE=10` yang membatasi jumlah *open file descriptors* menjadi hanya `10`.
2. **Lapisan Konfigurasi Nginx (`/etc/nginx/sites-enabled/default`):** Terdapat karakter `;` liar (*syntax error*) di baris `1`, sehingga pre-check `ExecStartPre=/usr/sbin/nginx -t` selalu gagal sebelum daemon Nginx sempat dijalankan.

---

## 4. Solusi & Verifikasi (Resolution & Verification)

### Langkah 1: Bersihkan Parameter `LimitNOFILE=10` pada Unit `systemd`
Buka `/etc/systemd/system/nginx.service`, hapus baris `LimitNOFILE=10`, lalu muat ulang konfigurasi `systemd`:

```bash
sudo nano /etc/systemd/system/nginx.service
sudo systemctl daemon-reload
```

*(Saat dicoba restart langsung pada tahap ini, Nginx masih gagal karena fault kedua pada sintaks konfigurasi Nginx—lihat hasil `sudo nginx -t` di bagian Troubleshoot.)*

### Langkah 2: Perbaiki Kesalahan Sintaks pada Konfigurasi Nginx
Berdasarkan output `sudo nginx -t` yang menunjuk ke `/etc/nginx/sites-enabled/default:1`, buka file tersebut dan hapus karakter `;` liar di baris pertama:

```bash
sudo nano /etc/nginx/sites-enabled/default
```

![Menghapus karakter titik koma liar pada baris pertama /etc/nginx/sites-enabled/default](./images/cape-town/hapus%20kesalahan%20syntax.png)

### Langkah 3: Validasi Sintaks, Restart, dan Cek Status Nginx
Jalankan `daemon-reload`, uji sintaks dengan `sudo nginx -t`, restart service, dan pastikan `nginx.service` berstatus `active (running)`:

```bash
sudo systemctl daemon-reload
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl status nginx
```

![Validasi nginx -t berhasil dan status nginx.service active running](./images/cape-town/cek%20perubahan.png)

### Langkah 4: Verifikasi HTTP Endpoint Port `80`
Uji kembali akses HTTP lokal menggunakan `curl -I 127.0.0.1:80`:

```bash
curl -I 127.0.0.1:80
```

![Verifikasi curl -I 127.0.0.1:80 menghasilkan HTTP/1.1 200 OK](./images/cape-town/verifikasi%20hasil.png)

**Hasil Pengamatan:**
- Respons mengembalikan `HTTP/1.1 200 OK` dari `Server: nginx/1.18.0`.

### Langkah 5: Verifikasi Akhir di SadServers
Pengujian melalui tombol **Check My Solution** di SadServers mengonfirmasi skenario berhasil diselesaikan (`Solution is correct`, `11 minutes and 31 seconds`, `0 clues`, `2 points`):

![Konfirmasi solusi benar pada SadServers untuk skenario Cape Town](./images/cape-town/hasil%20akhir.png)

---

## 5. Troubleshoot / Kesalahan Umum

### A. Error `Connection refused` Saat Menguji Port `80`
Pengujian awal dengan `curl -I 127.0.0.1:80` langsung ditolak dengan `curl: (7) Failed to connect to 127.0.0.1 port 80: Connection refused`:

![Error Connection refused saat menjalankan curl -I 127.0.0.1:80](./images/cape-town/test%20awal%20curl.png)

### B. Service `nginx` Berstatus `failed`
Pemeriksaan `sudo systemctl status nginx` memperlihatkan service mati (`Active: failed`) karena proses `ExecStartPre=/usr/sbin/nginx -t` gagal dengan `(code=exited, status=1/FAILURE)`:

![Status awal nginx.service failed akibat kegagalan nginx -t](./images/cape-town/cek%20status%20nginx%20awal.png)

### C. Konfigurasi `LimitNOFILE=10` pada `/etc/systemd/system/nginx.service`
Pada unit file `/etc/systemd/system/nginx.service`, ditemukan baris `LimitNOFILE=10` yang membatasi *file descriptor* proses Nginx jauh di bawah kebutuhan normal:

![Konfigurasi LimitNOFILE=10 di dalam /etc/systemd/system/nginx.service](./images/cape-town/perbaikan%20isi%20service%20nginx%20%28perbaikan%20pertama%29.png)

### D. Restart Masih Gagal Setelah Perbaikan Pertama & Error `nginx -t`
Setelah menghapus `LimitNOFILE=10` dan menjalankan `sudo systemctl daemon-reload`, perintah `sudo systemctl restart nginx` masih gagal karena masih ada error sintaks pada `/etc/nginx/sites-enabled/default:1` yang terdeteksi jelas oleh `sudo nginx -t`:

![Restart gagal setelah perbaikan pertama dan output error sudo nginx -t](./images/cape-town/tes%20perbaikan%20pertama.png)

---

## 6. Troubleshoot & Catatan Bonus Dunia Nyata

### A. Apa Itu `LimitNOFILE` di `systemd` & Hubungannya dengan `Too many open files`
Di Linux, hampir semua sumber daya I/O—termasuk **file konfigurasi, file log, aset statis, hingga setiap koneksi jaringan (socket)**—diperlakukan sebagai **file descriptor (FD)**.

- Direktif `LimitNOFILE` pada unit file `systemd` menentukan batas maksimum *file descriptor* yang boleh dibuka oleh sebuah service (setara dengan `ulimit -n`).
- Jika `LimitNOFILE` diset terlalu rendah (misalnya `10`) atau nilainya tidak valid, Nginx bisa kehabisan kuota FD sehingga gagal membuka file konfigurasi/log atau gagal menerima koneksi baru dengan error **`Too many open files` (`EMFILE`)**.
- **Best Practice *Drop-in Override* (`systemctl edit`):** Di lingkungan produksi, hindari menyunting atau menimpa langsung unit file bawaan paket jika hanya ingin mengubah parameter tertentu seperti `LimitNOFILE`. Gunakan *drop-in override*:
  ```bash
  sudo systemctl edit nginx
  ```
  Perintah tersebut akan membuat file terpisah di `/etc/systemd/system/nginx.service.d/override.conf`:
  ```ini
  [Service]
  LimitNOFILE=65535
  ```
  Dengan metode *drop-in*, perubahan tidak akan tertimpa saat paket Nginx diperbarui melalui `apt upgrade`.

### B. Alur Cepat Diagnosa *Double Fault* (`systemd` + Config Aplikasi)
Saat menangani service yang gagal menyala karena kombinasi masalah `systemd` dan konfigurasi aplikasi, ikuti urutan diagnosa berikut sebelum melakukan restart berulang:

1. **Kombinasi Wajib `journalctl` + Validator Aplikasi:**
   ```bash
   sudo journalctl -xeu nginx --no-pager -n 50
   sudo nginx -t
   ```
   - `journalctl -xeu nginx` mengungkap kegagalan di level `systemd` (misalnya `LimitNOFILE`, permission unit, atau `ExecStartPre` gagal).
   - `sudo nginx -t` langsung memvalidasi seluruh sintaks konfigurasi Nginx beserta nomor baris dan path file yang bermasalah tanpa harus mematikan/merestart daemon.
2. **Membedakan `Connection refused` vs `502 Bad Gateway`:**
   - **`Connection refused`:** Tidak ada proses yang *listening* pada port `80`—artinya **daemon Nginx sendiri mati / gagal start**. Fokuskan pengecekan pada `systemctl status nginx`, `journalctl -xeu nginx`, dan `nginx -t`.
   - **`502 Bad Gateway`:** **Daemon Nginx hidup dan menerima koneksi**, tetapi gagal menghubungi *upstream/backend* (seperti pada Lab 01 Bergen ketika `django.service` mati atau `proxy_pass` mengarah ke port yang salah).

---

## 7. Pelajaran Penting (Key Takeaways)

1. **Waspadai *Double Fault*:** Setelah memperbaiki satu akar masalah (misalnya `LimitNOFILE` di `systemd`), jangan berasumsi service langsung sehat—validasi kembali error berikutnya dengan `nginx -t` dan `journalctl -xeu nginx`.
2. **Gunakan `nginx -t` sebelum `restart`/`reload`:** Selalu verifikasi sintaks konfigurasi Nginx terlebih dahulu agar pesan error menunjuk tepat ke file dan baris penyebabnya.
3. **Pahami *File Descriptor* & *Drop-in Override*:** Gunakan `sudo systemctl edit <service>` untuk menyesuaikan `LimitNOFILE` secara aman tanpa merusak unit file bawaan.
4. **Bedakan Arti Error HTTP/TCP:** `Connection refused` berarti service target tidak *listening* (mati), sedangkan `502 Bad Gateway` berarti reverse proxy hidup namun backend-nya bermasalah.
