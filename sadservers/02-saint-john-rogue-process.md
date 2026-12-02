# Incident Post-Mortem: SadServers — Saint John (*What is writing to this log file?*)

| Atribut | Detail |
|---|---|
| **Platform** | [SadServers](https://sadservers.com) |
| **Skenario** | **Saint John** — *What is writing to this log file?* |
| **Tingkat Kesulitan** | Easy |
| **Topik Teknis** | `ps aux`, `tail -f`, `kill` (`SIGTERM` vs `SIGKILL`), `lsof` / `fuser`, *Open File Descriptor* (`truncate`) |

---

## 1. Ringkasan Insiden (Incident Summary)

Pada skenario **Saint John**, terdapat file log `/var/log/bad.log` yang terus-menerus ditulis oleh suatu proses yang berjalan di latar belakang. Program tersebut sudah tidak diperlukan lagi dan harus dihentikan agar ukuran file `/var/log/bad.log` berhenti bertambah.

**Kriteria Keberhasilan:**
1. Mengidentifikasi proses yang menulis ke `/var/log/bad.log`.
2. Menghentikan proses tersebut sehingga ukuran `/var/log/bad.log` tidak lagi berubah (*stops growing*).

---

## 2. Investigasi Awal (Investigation)

### A. Cek Isi Direktori Home (`/home/admin/`)
Langkah pertama adalah memeriksa isi direktori home untuk melihat apakah ada script atau executable mencurigakan:

```bash
ls -l
```

![Output ls -l menunjukkan file executable badlog.py di /home/admin](./images/saint-john/verifikasi-awal.png)

**Temuan:**
- Terdapat direktori `agent/` dan sebuah file script Python yang bersifat *executable* (`-rwxr-xr-x`): `badlog.py` berukuran `298` byte.

### B. Cek Aktivitas Penulisan Log Secara Real-Time
Pantau isi `/var/log/bad.log` secara *real-time* menggunakan `tail -f` untuk memastikan apakah file log tersebut masih aktif bertambah:

```bash
sudo tail -f /var/log/bad.log
```

![Output sudo tail -f /var/log/bad.log menunjukkan baris token baru terus bertambah](./images/saint-john/cek-log.png)

**Temuan:**
- File `/var/log/bad.log` memang masih aktif ditulis terus-menerus (baris baru berupa timestamp dan `token: <angka>` muncul setiap sekitar `0.3` detik).

### C. Identifikasi Proses dan PID yang Berjalan
Periksa daftar seluruh proses yang aktif di sistem menggunakan `ps aux` untuk mencari proses yang menjalankan `badlog.py` beserta nomor **PID**-nya:

```bash
ps aux
```

![Output ps aux menemukan PID 593 menjalankan /usr/bin/python3 /home/admin/badlog.py](./images/saint-john/cek-proses-keseluruhan.png)

**Temuan:**
- Ditemukan proses milik user `admin` dengan **PID `593`** yang menjalankan perintah `/usr/bin/python3 /home/admin/badlog.py` (status `S`, dimulai pukul `06:19`).

---

## 3. Akar Masalah (Root Cause)

Terdapat proses Python *rogue* (`/usr/bin/python3 /home/admin/badlog.py`, PID `593`) yang berjalan di latar belakang dan terus menulis entri log acak ke `/var/log/bad.log` tanpa henti.

---

## 4. Solusi & Verifikasi (Resolution & Verification)

### Langkah 1: Hentikan Proses dengan `kill` (`SIGTERM`)
Kirim sinyal `SIGTERM` (default dari perintah `kill`) ke PID `593` agar proses berhenti secara bersih (*graceful shutdown*):

```bash
kill 593
```

### Langkah 2: Verifikasi Log Sudah Berhenti Menulis
Jalankan kembali `sudo tail -f /var/log/bad.log` dan amati selama beberapa saat untuk memastikan tidak ada lagi baris log baru yang masuk:

```bash
sudo tail -f /var/log/bad.log
```

![Perintah kill 593 dan verifikasi sudo tail -f /var/log/bad.log berhenti bertambah](./images/saint-john/hentikan-proses-dan-verifikasi.png)

**Hasil Pengamatan:**
- Baris terakhir berhenti pada timestamp `2026-12-02 06:23:22.663000 token: 1376733639` dan tidak ada entri baru lagi yang ditulis.

### Langkah 3: Verifikasi Akhir di SadServers
Pengujian melalui tombol **Check My Solution** di SadServers mengonfirmasi skenario berhasil diselesaikan (`Solution is correct`, `3 minutes and 55 seconds`, `0 clues`):

![Konfirmasi solusi benar pada SadServers untuk skenario Saint John](./images/saint-john/hasil-akhir.png)

---

## 5. Troubleshoot & Catatan Bonus Dunia Nyata

### A. Jika Nama Script Tidak Kelihatan di `ls -l` (atau File Script Sudah Dihapus)
Di lingkungan produksi, proses yang menulis ke suatu log sering kali tidak berada di direktori home, berjalan dengan nama proses yang berbeda, atau bahkan file script/binary-nya sudah dihapus dari disk sementara prosesnya masih hidup di memori. Jika mengandalkan `ls -l` atau `ps aux` tidak langsung menemukan pelakunya, lacak langsung proses mana yang sedang membuka file `/var/log/bad.log` menggunakan **`lsof`** atau **`fuser`**:

```bash
# Menampilkan PID, user, file descriptor (FD), dan command yang membuka file
sudo lsof /var/log/bad.log

# Alternatif untuk melihat PID dan user pemilik proses yang mengakses file
sudo fuser -v /var/log/bad.log
```

Dengan cara ini, kernel langsung menunjukkan PID proses yang memegang *file descriptor* ke `/var/log/bad.log` meskipun nama script-nya tersembunyi atau tidak ada di `/home/admin/`.

### B. Kenapa Tidak Boleh Langsung `rm /var/log/bad.log`
Menghapus file log dengan `rm /var/log/bad.log` saat proses penulisnya masih berjalan adalah kesalahan klasik yang berbahaya di Linux:

1. **Ruang disk tidak langsung bebas:** Perintah `rm` hanya menghapus nama/tautan file (*directory entry*) dari direktori `/var/log/`, bukan membebaskan blok disk (*inode*) selama masih ada proses yang memegang *open file descriptor* ke file tersebut.
2. **Disk penuh diam-diam (*deleted open file descriptor*):** Proses `badlog.py` akan terus menulis ke *inode* yang sudah tidak bernama itu hingga kapasitas disk habis, sementara `ls -lh /var/log/` tidak lagi menampilkan file-nya (`lsof +L1` akan menandainya sebagai `(deleted)`).
3. **Solusi darurat untuk mengosongkan log aktif:** Jika disk hampir penuh dan proses belum bisa dimatikan saat itu juga, kosongkan isi file tanpa memutus *inode*-nya menggunakan `truncate`:

```bash
sudo truncate -s 0 /var/log/bad.log
```

Namun dalam skenario seperti ini, menghentikan proses penulisnya tetap menjadi solusi utama agar masalah tidak terulang.

### C. Perbedaan `kill <PID>` (`SIGTERM`) vs `kill -9 <PID>` (`SIGKILL`)
Saat menghentikan proses di Linux, sysadmin selalu memprioritaskan **`SIGTERM`** terlebih dahulu sebelum **`SIGKILL`**:

| Sinyal | Perintah | Mekanisme | Kapan Digunakan |
|---|---|---|---|
| **`SIGTERM` (15)** | `kill <PID>` | Meminta proses berhenti secara baik-baik (*graceful shutdown*). Proses bisa menangkap sinyal ini untuk menutup koneksi, menyimpan buffer ke disk (*flush*), dan menghapus file sementara/lock. | **Pilihan pertama (default)** untuk menghentikan proses dengan aman. |
| **`SIGKILL` (9)** | `kill -9 <PID>` | Ditangani langsung oleh kernel Linux untuk mematikan proses seketika; sinyal ini **tidak bisa ditangkap atau diabaikan** oleh aplikasi. | **Pilihan terakhir** hanya jika proses *hang* berat dan tidak merespons `SIGTERM`, karena berisiko menyebabkan data korup atau meninggalkan file *lock*/*state* yang kotor. |

---

## 6. Pelajaran Penting (Key Takeaways)

1. **Verifikasi gejala sebelum dan sesudah tindakan:** Gunakan `tail -f` untuk memastikan file log benar-benar aktif bertambah sebelum bertindak, dan ulangi setelah proses dihentikan untuk membuktikan perbaikan berhasil.
2. **Gunakan alat pelacak *file descriptor* saat perlu:** Bila pelaku tidak terlihat di direktori kerja atau `ps aux`, `sudo lsof <path_file>` dan `sudo fuser -v <path_file>` adalah cara paling akurat menemukan PID penulis file.
3. **Jangan asal `rm` file log yang sedang ditulis:** Proses tetap menulis ke *inode* yang terhapus dan dapat membuat disk penuh tanpa terlihat; gunakan `truncate -s 0` jika perlu mengosongkan log aktif sementara.
4. **Utamakan `SIGTERM` (`kill <PID>`):** Biasakan menghentikan proses secara *graceful* terlebih dahulu sebelum menggunakan `kill -9` (`SIGKILL`).
