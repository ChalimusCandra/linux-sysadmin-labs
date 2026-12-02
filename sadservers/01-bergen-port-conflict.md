# Incident Post-Mortem: SadServers — Bergen (*Port already in use*)

| Atribut | Detail |
|---|---|
| **Platform** | [SadServers](https://sadservers.com) |
| **Skenario** | **Bergen** — *Port already in use* |
| **Tingkat Kesulitan** | Easy |
| **Topik Teknis** | `systemd`, `ss -tulpn`, Privileged Ports (`< 1024`), Nginx Reverse Proxy (`502 Bad Gateway`) |

---

## 1. Ringkasan Insiden (Incident Summary)

Pada skenario **Bergen**, terdapat aplikasi binary `/home/admin/standalone` yang gagal berjalan karena port `8000` yang dibutuhkannya sedang dipakai oleh service lain.

**Batasan & Kriteria Keberhasilan:**
1. Dilarang memodifikasi binary `/home/admin/standalone`.
2. Aplikasi web yang sudah melayani trafik di port `80` (Nginx) tidak boleh rusak dan harus tetap merespons `hello SadServers`.
3. Menjalankan `/home/admin/standalone` harus mencetak `OK`.

---

## 2. Investigasi Awal (Investigation)

### A. Cek Isi Direktori, Gejala Error, dan Port *Listening*
Langkah pertama adalah memeriksa isi direktori `/home/admin/`, menjalankan `./standalone` untuk melihat error persisnya, lalu memetakan port yang sedang *listening* beserta PID proses pemiliknya:

```bash
ls -l
./standalone
sudo ss -tulpn
```

![Hasil ls -l, error address already in use pada ./standalone, dan output ss -tulpn](./images/port-conflict/verifikasi-awal.png)

**Temuan:**
- Di `/home/admin/` terdapat `README.txt`, `agent/`, `django_app/`, dan binary `standalone`.
- Menjalankan `./standalone` menghasilkan error: `listen tcp4 0.0.0.0:8000: bind: address already in use`.
- Output `sudo ss -tulpn` menunjukkan port `0.0.0.0:8000` sedang dipakai oleh proses `python3` (PID `925`), sedangkan port `80` (`0.0.0.0:80` dan `[::]:80`) dilayani oleh `nginx`.

### B. Identifikasi Service Pemilik Port `8000`
Periksa unit service `django.service` untuk memastikan service yang menjalankan proses `python3` pada port `8000`:

```bash
sudo systemctl status django.service
```

![Status awal django.service berjalan pada port 8000](./images/port-conflict/detail-django-service.png)

**Temuan:**
- Unit `/etc/systemd/system/django.service` (`Django Hello SadServers (dev runserver)`) aktif menjalankan `/usr/bin/python3 manage.py runserver 0.0.0.0:8000` (PID `755` dan `925`).

### C. Cek Konfigurasi Reverse Proxy Nginx
Cari konfigurasi `proxy_pass` di `/etc/nginx` untuk mengetahui bagaimana Nginx meneruskan trafik port `80` ke backend Django:

```bash
sudo grep -rn "proxy_pass" /etc/nginx
```

![Pencarian konfigurasi proxy_pass pada Nginx](./images/port-conflict/cari-file-proxy_pass.png)

**Temuan:**
- File `/etc/nginx/sites-available/bergen` (baris `7`) meneruskan request ke backend dengan direktif `proxy_pass http://127.0.0.1:8000;`.

---

## 3. Akar Masalah (Root Cause)

1. Terjadi **port conflict** pada port `8000` antara backend `django.service` (`python3 manage.py runserver 0.0.0.0:8000`) dan binary `/home/admin/standalone` yang membutuhkan port yang sama.
2. Konfigurasi Reverse Proxy Nginx di `/etc/nginx/sites-available/bergen` masih mengarah ke `http://127.0.0.1:8000`, sehingga pemindahan port `django.service` harus diikuti dengan sinkronisasi `proxy_pass` agar layanan web di port `80` tetap berjalan.

---

## 4. Solusi & Verifikasi (Resolution & Verification)

### Langkah 1: Pindahkan `django.service` ke Port Non-Privileged (`>= 1024`)
Edit `/etc/systemd/system/django.service` (misalnya menggunakan `sudo nano /etc/systemd/system/django.service`) dan ubah port pada `ExecStart` ke port aman di atas `1024` yang tidak bentrok, yaitu `8001`:

```ini
ExecStart=/usr/bin/python3 manage.py runserver 0.0.0.0:8001
```

![Perubahan port pada /etc/systemd/system/django.service menjadi 8001](./images/port-conflict/perubahan-port-django.png)

Muat ulang unit file `systemd`, restart service, dan pastikan statusnya `active (running)` di port `8001`:

```bash
sudo systemctl daemon-reload
sudo systemctl restart django.service
sudo systemctl status django.service
```

![Status django.service setelah daemon-reload dan restart pada port 8001](./images/port-conflict/restart-django.png)

### Langkah 2: Sinkronkan Reverse Proxy Nginx
Edit `/etc/nginx/sites-available/bergen` agar `proxy_pass` mengarah ke port baru backend (`8001`):

```nginx
proxy_pass http://127.0.0.1:8001;
```

![Perubahan proxy_pass pada /etc/nginx/sites-available/bergen ke port 8001](./images/port-conflict/ubah-proxy_pass-nginx.png)

Validasi sintaks konfigurasi sebelum me-reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Langkah 3: Verifikasi Akhir
Uji kedua komponen untuk memastikan tidak ada lagi bentrok port dan web utama berjalan normal:

```bash
./standalone
# Output: OK

curl localhost:80
# Output: hello SadServers
```

![Verifikasi akhir standalone menghasilkan OK dan curl localhost:80 menghasilkan hello SadServers](./images/port-conflict/verifikasi-hasil-akhir.png)

Pengujian melalui tombol **Check My Solution** di SadServers mengonfirmasi skenario berhasil diselesaikan:

![Konfirmasi solusi benar pada SadServers](./images/port-conflict/selesai.png)

---

## 5. Troubleshoot / Kesalahan Umum

### A. `django.service` Crash-Loop saat Dipindah ke Port `< 1024` (Contoh: Port `800`)
Saat mencoba memindahkan port `django.service` ke port `800` pada `/etc/systemd/system/django.service`, service gagal menyala dan terjebak dalam status *activating (auto-restart)* dengan `status=1/FAILURE`:

```bash
sudo systemctl status django.service
```

![Status django.service gagal pada port 800](./images/port-conflict/01-django-crash-loop.jpg)

**Analisis & Solusi:**
Di Linux, rentang port **`1–1023`** adalah **Privileged Ports** (*Well-Known Ports*) yang hanya boleh dibuka oleh user `root` (atau proses dengan capability `CAP_NET_BIND_SERVICE`). Karena `django.service` berjalan sebagai `User=admin` (non-root), kernel menolak membuka port `800` sehingga `python3 manage.py runserver 0.0.0.0:800` keluar dengan `(code=exited, status=1/FAILURE)`. Gunakan port non-privileged (`>= 1024`), misalnya `8001`.

---

### B. Nginx Mengembalikan `502 Bad Gateway`
Ketika port `8000` dibebaskan sehingga `/home/admin/standalone` sudah bisa mencetak `OK`, pengujian ke endpoint utama port `80` justru menampilkan error `502 Bad Gateway` dari Nginx:

```bash
curl http://localhost:80
./standalone
```

![Nginx mengembalikan 502 Bad Gateway sementara standalone sudah OK](./images/port-conflict/02-nginx-502.jpg)

**Analisis & Solusi:**
Status `502 Bad Gateway` menandakan bahwa **Nginx di port `80` tetap hidup**, namun gagal meneruskan request ke backend `django.service`—karena `django.service` belum aktif di port baru atau baris `proxy_pass` pada `/etc/nginx/sites-available/bergen` masih menunjuk ke port lama (`8000`). Pastikan `django.service` berstatus `active (running)` di port `8001`, perbarui `proxy_pass http://127.0.0.1:8001;`, lalu jalankan `sudo nginx -t && sudo systemctl reload nginx`.

---

## 6. Pelajaran Penting (Key Takeaways)

1. **Audit port dengan `sudo ss -tulpn`:** Selalu petakan port *listening* dan PID pemiliknya sebelum mengubah konfigurasi service.
2. **Aturan *Privileged Ports* (`< 1024`):** Aplikasi yang berjalan sebagai user *non-root* harus menggunakan port `>= 1024`, lalu diekspos ke port `80`/`443` melalui Reverse Proxy seperti Nginx.
3. **Diagnosa `502 Bad Gateway`:** Error ini berarti Nginx hidup, namun koneksi ke *upstream/backend* gagal (backend mati, crash-loop, atau port `proxy_pass` tidak sinkron).
4. **Disiplin Reload Konfigurasi:** Selalu jalankan `sudo systemctl daemon-reload` setelah mengubah unit file `systemd`, dan `sudo nginx -t` sebelum `systemctl reload nginx`.
