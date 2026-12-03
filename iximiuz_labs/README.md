# 🌐 iximiuz Labs — Linux Networking & Infrastructure Notes

Kumpulan dokumentasi praktik *Linux Networking*, *Routing*, dan *Infrastructure* dari platform [labs.iximiuz.com](https://labs.iximiuz.com).

## 📋 Daftar Lab yang Sudah Diselesaikan

| No | Judul Lab | Author / Sumber | Topik Utama | File Laporan |
|---|---|---|---|---|
| 01 | **Configure Routes to Connect Two Private Networks** | Ivan Velichko (`labs.iximiuz.com`) | `ip a`, `ip route`, Default Gateway, Static Subnet Route, `net.ipv4.ip_forward=1`, Netplan | [01-configure-routes-two-private-networks.md](./01-configure-routes-two-private-networks.md) |

---

## 🧭 Alur Standar Troubleshooting Jaringan Linux
1. **Audit Interface & IP:** `ip a` untuk memeriksa interface aktif, IP address, dan subnet mask.
2. **Audit Tabel Routing:** `ip route` (atau `ip r`) untuk memeriksa rute lokal, *default gateway*, dan *static route*.
3. **Cek IP Forwarding (pada Node Router):** `cat /proc/sys/net/ipv4/ip_forward` untuk memastikan kernel mengizinkan penerusan paket lintas interface.
4. **Uji Konektivitas & Hop:** `ping`, `traceroute`, atau `ip route get <ip_tujuan>` untuk memastikan jalur paket pulang-pergi (*bidirectional*) berjalan normal.
