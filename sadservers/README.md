# 🛠️ SadServers Troubleshooting Notes

Kumpulan dokumentasi *Incident Post-Mortem* dari skenario troubleshooting Linux di [SadServers](https://sadservers.com).

## 📋 Daftar Skenario yang Sudah Diselesaikan

| No | Skenario | Level | Fokus Masalah | File Laporan |
|---|---|---|---|---|
| 01 | **Bergen** (*Port already in use*) | Easy | Konflik port antara binary `/home/admin/standalone` dan `django.service`, error privileged port `< 1024`, serta sinkronisasi `proxy_pass` Nginx (`502 Bad Gateway`) | [01-bergen-port-conflict.md](./01-bergen-port-conflict.md) |
| 02 | **Saint John** (*What is writing to this log file?*) | Easy | Mengidentifikasi proses *rogue* (`badlog.py`) yang menulis ke `/var/log/bad.log`, menghentikan PID dengan `kill` (`SIGTERM`), serta investigasi via `lsof`/`fuser` dan manajemen *open file descriptor* (`truncate`) | [02-saint-john-rogue-process.md](./02-saint-john-rogue-process.md) |
| 03 | **Cape Town** (*Borked Nginx*) | Medium | Mengatasi *double fault* pada Nginx gagal start (`LimitNOFILE=10` di `/etc/systemd/system/nginx.service` dan error sintaks `;` di `/etc/nginx/sites-enabled/default:1`) hingga HTTP `200 OK` | [03-cape-town-borked-nginx.md](./03-cape-town-borked-nginx.md) |

---

## 🧭 Alur Standar Investigasi yang Digunakan
1. **Cek Gejala:** Jalankan aplikasi/endpoint yang bermasalah dan catat error persisnya.
2. **Audit Port & Proses:** `sudo ss -tulpn` untuk memetakan port *listening* dan PID pemiliknya.
3. **Cek Service & Log:** `sudo systemctl status <service>` dan `sudo journalctl -xeu <service>`.
4. **Validasi Konfigurasi Sebelum Reload:** `sudo nginx -t`, `sudo systemctl daemon-reload`.
5. **Verifikasi End-to-End:** Uji semua kriteria keberhasilan setelah perbaikan.
