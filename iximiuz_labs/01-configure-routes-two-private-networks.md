# Lab 01: Configure Routes to Connect Two Private Networks

| Atribut | Detail |
|---|---|
| **Platform** | [iximiuz Labs](https://labs.iximiuz.com) |
| **Judul Lab** | **Configure Routes to Connect Two Private Networks** |
| **Author** | Ivan Velichko |
| **Topik Teknis** | Linux Routing (`ip route`), Default Gateway, Static Subnet Route, `net.ipv4.ip_forward`, Netplan & `sysctl.d` |

---

## 1. Ringkasan Tujuan & Topologi Jaringan

Tujuan lab ini adalah menghubungkan dua jaringan privat yang terisolasi (**`net-1`** dan **`net-2`**) agar node **`leaf-01`** dan **`leaf-02`** dapat saling berkomunikasi dua arah melalui node perantara **`router`**.

### Diagram Topologi Jaringan

```text
+-----------------------------------+           +-----------------------------------------+           +-----------------------------------+
|          Perangkat 1              |           |                 Router                  |           |           Perangkat 2             |
|            (leaf-01)              |           |                (router)                 |           |            (leaf-02)              |
|                                   |           |                                         |           |                                   |
|  eth0: 192.168.178.10/24          |-----------| eth0: 192.168.178.2/24                  |           |                                   |
|  Subnet (net-1): 192.168.178.0/24 |           | eth1: 10.0.0.2/16       ----------------|-----------|- eth0: 10.0.0.20/16             |
+-----------------------------------+           | net.ipv4.ip_forward = 1                 |           |  Subnet (net-2): 10.0.0.0/16      |
                                                +-----------------------------------------+           +-----------------------------------+
```

**Kriteria Keberhasilan:**
1. `leaf-01` (`192.168.178.10`) dapat melakukan `ping` ke `leaf-02` (`10.0.0.20`).
2. `leaf-02` (`10.0.0.20`) dapat melakukan `ping` ke `leaf-01` (`192.168.178.10`).

---

## 2. Langkah-Langkah Penyelesaian

### Langkah 1: Cek IP Address dan Tabel Routing Awal pada Semua Node
Periksa konfigurasi interface (`ip a`) dan tabel routing (`ip r`) pada **Perangkat 1 (`leaf-01`)**, **Router (`router`)**, dan **Perangkat 2 (`leaf-02`)**:

**A. Pada Perangkat 1 (`leaf-01`):**
```bash
ip a
ip r
```

![Cek IP dan tabel routing awal pada leaf-01](./images/cek%20ip%20dan%20route%20table%20perangkat%201.png)

- `eth0` memiliki IP `192.168.178.10/24`.
- Tabel routing baru memiliki rute lokal `192.168.178.0/24 dev eth0` (belum ada gateway menuju `10.0.0.0/16`).

**B. Pada Router (`router`):**
```bash
ip a
```

![Cek IP dan interface pada router](./images/cek%20ip%20router.png)

- `eth0` terhubung ke `net-1` dengan IP `192.168.178.2/24`.
- `eth1` terhubung ke `net-2` dengan IP `10.0.0.2/16`.

**C. Pada Perangkat 2 (`leaf-02`):**
```bash
ip a
ip r
```

![Cek IP dan tabel routing awal pada leaf-02](./images/cek%20ip%20dan%20route%20table%20perangkat%202.png)

- `eth0` memiliki IP `10.0.0.20/16`.
- Tabel routing baru memiliki rute lokal `10.0.0.0/16 dev eth0` (belum ada gateway menuju `192.168.178.0/24`).

---

### Langkah 2: Tambahkan Default Gateway pada `leaf-01` dan `leaf-02`
Arahkan *default gateway* masing-masing leaf node ke IP interface `router` yang berada di subnet yang sama:

**A. Pada `leaf-01` (via `eth0` router `192.168.178.2`):**
```bash
sudo ip route add default via 192.168.178.2
ip r
```

![Menambahkan default gateway 192.168.178.2 pada leaf-01](./images/tambah%20default%20gateway%20perangkat%201.png)

**B. Pada `leaf-02` (via `eth1` router `10.0.0.2`):**
```bash
sudo ip route add default via 10.0.0.2
ip r
```

![Menambahkan default gateway 10.0.0.2 pada leaf-02](./images/tambah%20default%20gateway%20perangkat%202.png)

---

### Langkah 3: Tambahkan Static Subnet Route ke `net-2` di `leaf-01`
Tambahkan rute spesifik menuju subnet `10.0.0.0/16` melalui `192.168.178.2` pada `leaf-01`:

```bash
sudo ip route add 10.0.0.0/16 via 192.168.178.2
ip r
```

![Menambahkan static route 10.0.0.0/16 via 192.168.178.2 pada leaf-01](./images/tambah%20subnet%20perangkat%202%20di%20perangkat%201%20via%20router.png)

---

### Langkah 4: Tambahkan Static Subnet Route ke `net-1` di `leaf-02`
Tambahkan rute spesifik menuju subnet `192.168.178.0/24` melalui `10.0.0.2` pada `leaf-02`:

```bash
sudo ip route add 192.168.178.0/24 via 10.0.0.2
ip r
```

![Menambahkan static route 192.168.178.0/24 via 10.0.0.2 pada leaf-02](./images/tambah%20subnet%20perangkat%201%20di%20perangkat%202%20via%20router.png)

---

### Langkah 5: Aktifkan IP Forwarding pada Node `router`
Periksa status `ip_forward` pada kernel `router` (secara default bernilai `0`), lalu aktifkan menjadi `1` agar router dapat meneruskan paket dari `eth0` (`net-1`) ke `eth1` (`net-2`) dan sebaliknya:

```bash
cat /proc/sys/net/ipv4/ip_forward
sudo sysctl -w net.ipv4.ip_forward=1
```

![Mengaktifkan net.ipv4.ip_forward=1 pada router](./images/set%20router%20agar%20bisa%20forwarding.png)

---

### Langkah 6: Verifikasi Konektivitas Dua Arah (`ping`)
Uji konektivitas dari kedua arah untuk memastikan paket pergi dan paket balasan (*ICMP Echo Request* & *Echo Reply*) berhasil melewati router:

**A. Uji `ping` dari `leaf-01` ke `leaf-02` (`10.0.0.20`):**
```bash
ping 10.0.0.20
```

![Tes ping dari leaf-01 ke 10.0.0.20 berhasil dengan ttl=63](./images/coba%20ping%20ip%20perangkat%202%20di%20perangkat%201.png)

**B. Uji `ping` dari `leaf-02` ke `leaf-01` (`192.168.178.10`):**
```bash
ping 192.168.178.10
```

![Tes ping dari leaf-02 ke 192.168.178.10 berhasil dengan ttl=63](./images/coba%20ping%20ip%20perangkat%201%20di%20perangkat%202.png)

> **Catatan Observasi:** Nilai `ttl=63` pada kedua hasil `ping` (turun `1` dari nilai awal Linux `64`) membuktikan paket benar-benar melewati `1` hop router di antara kedua jaringan privat.

---

## 3. Troubleshoot & Catatan Teknis Penting

### A. Mengapa Router Linux Memblokir Paket Lintas-Subnet Secara Default?
Secara default, kernel Linux diset dengan `net.ipv4.ip_forward = 0` sebagai langkah keamanan (*secure by default*). Artinya, mesin Linux memperlakukan dirinya sebagai **end-host** (hanya menerima paket yang ditujukan ke IP miliknya sendiri dan membuang paket yang tujuannya berada di interface/subnet lain).

Tanpa mengaktifkan `net.ipv4.ip_forward=1` pada `router`, meskipun tabel routing di `leaf-01` dan `leaf-02` sudah benar, paket ICMP dari `192.168.178.10` menuju `10.0.0.20` akan berhenti (*dropped*) begitu tiba di `eth0` milik `router`.

### B. Perbedaan *Default Route* (`default via ...`) vs *Static Subnet Route* (`ip route add <subnet> via ...`)
1. **Default Route (`default via <gateway>` / `0.0.0.0/0`):**
   - Menjadi rute *fallback* (*catch-all*) untuk **semua** IP tujuan yang tidak cocok dengan rute lain yang lebih spesifik di tabel routing.
   - Dalam lab terisolasi di mana host hanya punya satu interface dan belum memiliki default gateway sama sekali, menambahkan `default via <ip_router>` saja sebenarnya sudah cukup agar trafik ke subnet lain dikirim ke `router`.
2. **Static Subnet Route (`ip route add <subnet> via <gateway>`):**
   - Menentukan jalur eksplisit hanya untuk subnet tertentu (mengikuti aturan *longest prefix match*).
   - **Wajib dipakai di dunia nyata** apabila host sudah memiliki *default gateway* sendiri menuju internet (misalnya melalui `eth0` ke gateway ISP/NAT), sementara komunikasi ke jaringan privat lain (`10.0.0.0/16` atau `192.168.178.0/24`) harus dilewatkan melalui interface/router internal yang berbeda. Jika tidak dibuat static route, trafik internal akan nyasar ke gateway internet dan gagal.

### C. Konfigurasi Sementara vs Permanen (Netplan & `/etc/sysctl.d/`)
Perintah `ip route add ...` dan `sysctl -w net.ipv4.ip_forward=1` hanya mengubah *runtime state* di memori kernel dan **akan hilang saat server di-reboot**. Pada server Ubuntu produksi, konfigurasi harus dibuat permanen:

1. **Persistensi Routing dengan Netplan (`/etc/netplan/*.yaml`):**
   Contoh pada `leaf-01` (untuk static route menuju `10.0.0.0/16`):
   ```yaml
   network:
     version: 2
     ethernets:
       eth0:
         addresses:
           - 192.168.178.10/24
         routes:
           - to: 10.0.0.0/16
             via: 192.168.178.2
   ```
   Terapkan dengan `sudo netplan try` lalu `sudo netplan apply`.

2. **Persistensi IP Forwarding di Router (`/etc/sysctl.d/`):**
   Buat file konfigurasi khusus, misalnya `/etc/sysctl.d/99-ip-forward.conf`:
   ```ini
   net.ipv4.ip_forward = 1
   ```
   Muat ulang pengaturan kernel tanpa reboot dengan `sudo sysctl --system`.

---

## 4. Pelajaran Penting (Key Takeaways)

1. **Routing selalu bersifat dua arah:** Paket bisa keluar dari `leaf-01` ke `leaf-02`, tetapi koneksi tetap gagal jika `leaf-02` tidak punya rute balik menuju subnet `leaf-01`.
2. **Cek `ip_forward` pada setiap node perantara:** Router Linux tidak meneruskan trafik antar-interface sebelum `net.ipv4.ip_forward=1` diaktifkan.
3. **Pahami *Longest Prefix Match*:** Gunakan *static subnet route* untuk trafik antar-jaringan privat agar tidak bentrok dengan *default route* ke internet.
4. **Bedakan *runtime test* dan *production config*:** Gunakan `ip route` / `sysctl -w` untuk uji cepat, lalu simpan permanen di `/etc/netplan/` dan `/etc/sysctl.d/`.
