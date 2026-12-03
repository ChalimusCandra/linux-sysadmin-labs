# 🐧 Linux SysAdmin & Troubleshooting Labs

Repository dokumentasi praktik dan *Incident Post-Mortem* pembelajaran **Linux System Administration**, **Networking**, **Security Hardening**, dan **Troubleshooting**.

> **Author:** [ChalimusCandra](https://github.com/ChalimusCandra)  
> **Fokus Karir:** Linux System Administrator · IT Infrastructure · IT Operations · NOC Engineer · SOC Analyst (Tier 1)

---

## 📂 Daftar Dokumentasi Lab

### 1. 🛠️ SadServers Troubleshooting Labs
Studi kasus perbaikan server Linux rusak (*break-fix*) beserta analisis gejala, investigasi, akar masalah (*root cause*), dan solusi. Lihat indeks lengkap di [sadservers/README.md](./sadservers/README.md).

| # | Skenario | Level | Topik Utama | Laporan |
|---|---|---|---|---|
| 01 | **Bergen** — *Port already in use* | Easy | `systemd`, `ss -tulpn`, Privileged Ports (`< 1024`), Nginx `proxy_pass` (`502`) | [01-bergen-port-conflict.md](./sadservers/01-bergen-port-conflict.md) |
| 02 | **Saint John** — *What is writing to this log file?* | Easy | `ps aux`, `tail -f`, `kill` (`SIGTERM` vs `SIGKILL`), `lsof`/`fuser`, `truncate` | [02-saint-john-rogue-process.md](./sadservers/02-saint-john-rogue-process.md) |
| 03 | **Cape Town** — *Borked Nginx* | Medium | `systemd`, `LimitNOFILE`, `nginx -t`, `journalctl -xeu nginx`, *Double Fault* | [03-cape-town-borked-nginx.md](./sadservers/03-cape-town-borked-nginx.md) |

---

### 2. 🌐 iximiuz Labs — Linux Networking & Infrastructure
Lab praktik *Linux Networking* dan *Container/Infrastructure* dari [labs.iximiuz.com](https://labs.iximiuz.com). Lihat indeks lengkap di [iximiuz_labs/README.md](./iximiuz_labs/README.md).

| # | Judul Lab | Author | Topik Utama | Laporan |
|---|---|---|---|---|
| 01 | **Configure Routes to Connect Two Private Networks** | Ivan Velichko | `ip a`, `ip route`, Default Gateway, Static Route, `net.ipv4.ip_forward=1`, Netplan | [01-configure-routes-two-private-networks.md](./iximiuz_labs/01-configure-routes-two-private-networks.md) |

---

### 3. 🛡️ Ubuntu Server Hardening & Home Lab *(Segera Menyusul)*
- *Akan ditambahkan:* Dokumentasi setup & hardening **Ubuntu Server 24.04 LTS** (Netplan, `systemd`, SSH Key `Ed25519`, `Fail2ban`, Firewall `UFW`, Kernel `sysctl`, dan audit `Lynis`).

---

## 🧰 Tools & Perintah yang Sering Digunakan
- **Service & Logs:** `systemctl`, `journalctl`, `/var/log/auth.log`, `/var/log/syslog`
- **Networking & Port Audit:** `ip a`, `ip route`, `ss -tulpn`, `curl`, `nc`, `dig`, `netplan`
- **Web & Reverse Proxy:** `nginx -t`, `proxy_pass`
- **Security:** OpenSSH (`Ed25519`), `ufw`, `fail2ban`, `lynis`
