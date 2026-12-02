# Incident Post-Mortem: SadServers — Bergen (*Port already in use*)

| Atribut | Detail |
|---|---|
| **Platform** | [SadServers](https://sadservers.com) |
| **Skenario** | **Bergen** — *Port already in use* |
| **Tingkat Kesulitan** | Easy |
| **Topik Teknis** | `systemd`, `ss -tulpn`, Privileged Ports (`< 1024`), Nginx Reverse Proxy (`502 Bad Gateway`) |

---

## 1. Ringkasan Insiden (Incident Summary)

Pada skenario **Bergen**, terdapat aplikasi binary `/home/admin/standalone` yang gagal berjalan karena port yang dibutuhkannya sedang dipakai oleh service lain.

**Batasan & Kriteria Keberhasilan:**
1. Dilarang memodifikasi binary `/home/admin/standalone`.
2. Aplikasi web yang sudah melayani trafik di port `80` (Nginx) tidak boleh rusak dan harus tetap merespons `hello SadServers`.
3. Menjalankan `/home/admin/standalone` harus mencetak `OK`.

---

## 2. Investigasi Awal (Investigation)

Langkah pertama yang dilakukan adalah memeriksa isi direktori `/home/admin/`, port yang sedang *listening* di server, serta konfigurasi unit `systemd` dan Nginx:

```bash
ls -l
sudo ss -tulpn
ls -la /etc/systemd/system/
sudo grep -rn "proxy_pass" /etc/nginx/
```

**Temuan:**
- Di `/home/admin/` terdapat `README.txt`, `agent/`, `django_app/`, dan binary `standalone`.
- Terdapat unit service `django.service` (`Django Hello SadServers`) di `/etc/systemd/system/django.service`.
- **Nginx** mendengarkan port `80` dan berperan sebagai **Reverse Proxy** (`proxy_pass`) menuju backend `django.service`.
- Port yang dipakai oleh `django.service` bentrok dengan port yang dibutuhkan oleh `/home/admin/standalone`.

---

## 3. Tantangan & Jebakan Saat Troubleshooting

### A. `django.service` Crash-Loop saat Dipindah ke Port `800`
Saat mencoba memindahkan port `django.service` ke port `800` pada `/etc/systemd/system/django.service`, service gagal menyala dan terjebak dalam status *activating (auto-restart)* dengan `status=1/FAILURE`:

```bash
sudo systemctl status django.service
```

![Status django.service gagal pada port 800](./images/01-django-crash-loop.jpg)

**Analisis:**
Di Linux, rentang port **`1–1023`** adalah **Privileged Ports** (*Well-Known Ports*) yang hanya boleh dibuka oleh user `root` (atau proses dengan capability `CAP_NET_BIND_SERVICE`). Karena `django.service` berjalan sebagai user non-root, kernel menolak membuka port `800` sehingga `python3 manage.py runserver 0.0.0.0:800` keluar dengan `(code=exited, status=1/FAILURE)`.

---

### B. Nginx Mengembalikan `502 Bad Gateway`
Ketika port bentrok dibebaskan sehingga `/home/admin/standalone` sudah bisa mencetak `OK`, pengujian ke endpoint utama port `80` justru menampilkan error `502 Bad Gateway` dari Nginx:

```bash
curl http://localhost:80
./standalone
```

![Nginx mengembalikan 502 Bad Gateway sementara standalone sudah OK](./images/02-nginx-502.jpg)

**Analisis:**
Status `502 Bad Gateway` menandakan bahwa **Nginx di port `80` tetap hidup**, namun gagal meneruskan request ke backend `django.service`—karena `django.service` belum berjalan di port baru atau baris `proxy_pass` di konfigurasi Nginx masih menunjuk ke port lama.

---

## 4. Akar Masalah (Root Cause)

1. Terjadi **port conflict** antara backend `django.service` dan binary `/home/admin/standalone`.
2. Percobaan memindahkan `django.service` ke port `800` gagal karena port `< 1024` memerlukan hak akses `root` (*privileged port*).
3. Konfigurasi `proxy_pass` pada Nginx belum disinkronkan dengan port baru milik `django.service`.

---

## 5. Solusi & Verifikasi (Resolution & Verification)

### Langkah 1: Pindahkan `django.service` ke Port Non-Privileged (`>= 1024`)
Edit `/etc/systemd/system/django.service` dan ubah port pada `ExecStart` ke port aman di atas `1024` yang tidak bentrok (contoh: `8001`):

```ini
ExecStart=/usr/bin/python3 manage.py runserver 0.0.0.0:8001
```

Muat ulang unit file `systemd`, restart service, dan pastikan statusnya `active (running)`:

```bash
sudo systemctl daemon-reload
sudo systemctl restart django.service
sudo systemctl status django.service
```

### Langkah 2: Sinkronkan Reverse Proxy Nginx
Edit file konfigurasi Nginx yang ditemukan lewat `sudo grep -rn "proxy_pass" /etc/nginx/` agar mengarah ke port baru backend (`8001`):

```nginx
proxy_pass http://127.0.0.1:8001;
```

Validasi sintaks konfigurasi sebelum reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Langkah 3: Verifikasi Akhir
Uji kedua komponen untuk memastikan tidak ada lagi bentrok port dan web utama berjalan normal:

```bash
./standalone
# Output: OK

curl http://localhost:80
# Output: hello SadServers
```

![Verifikasi standalone menghasilkan OK](./images/03-verifikasi-berhasil.jpg)

---

## 6. Pelajaran Penting (Key Takeaways)

1. **Audit port dengan `sudo ss -tulpn`:** Selalu petakan port *listening* dan PID pemiliknya sebelum mengubah konfigurasi service.
2. **Aturan *Privileged Ports* (`< 1024`):** Aplikasi yang berjalan sebagai user *non-root* harus menggunakan port `>= 1024`, lalu diekspos ke port `80`/`443` melalui Reverse Proxy seperti Nginx.
3. **Diagnosa `502 Bad Gateway`:** Error ini berarti Nginx hidup, namun koneksi ke *upstream/backend* gagal (backend mati, crash-loop, atau port `proxy_pass` tidak sinkron).
4. **Disiplin Reload Konfigurasi:** Selalu jalankan `sudo systemctl daemon-reload` setelah mengubah unit file `systemd`, dan `sudo nginx -t` sebelum `systemctl reload nginx`.
