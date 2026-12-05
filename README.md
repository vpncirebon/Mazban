<p align="center">
  <img src="https://img.shields.io/badge/Marzban-v0.8.4-ec185d" alt="Marzban v0.8.4">
  <img src="https://img.shields.io/badge/Debian%20%2F%20Ubuntu-555" alt="Debian / Ubuntu">
  <img src="https://img.shields.io/badge/arch-x86__64-555" alt="x86_64">
  <a href="https://t.me/tfnuklir"><img src="https://img.shields.io/badge/group-t.me%2Ftfnuklir-26a5e4" alt="Telegram group"></a>
</p>

# Marzban Autoscript 

An installer for [Marzban](https://github.com/Gozargah/Marzban) (Xray) plus SSH/OpenVPN on a single VPS, with a CLI menu, subscription pages for Xray and SSH, and automatic SSL.

> **Disclaimer**
> For personal use and learning only. Do not use for illegal purposes.
> All credit for the panel goes to [Gozargah Marzban](https://github.com/Gozargah/Marzban).

---

## Features
- **Marzban `v0.8.4`** + official **Xray-core `v26.3.27`** (fresh database per VPS, unique secret)
- **Xray:** VLESS, VMess, Trojan, Shadowsocks over **WebSocket, HTTP Upgrade, gRPC, XHTTP**
- **SSH:** OpenSSH, **Dropbear 2019.78**, SSH WebSocket (`ws.py`), **SSH SSL/SNI** on port 443
- **OpenVPN** TCP/UDP + `.ovpn` file
- **Automatic Let's Encrypt SSL** (ECC), falls back to a temporary certificate if issuance fails
- **SSH subscription page** like Marzban's (`/sub/ssh/<token>`): a browser sees a page, an app gets plain text
- **Neon Cyber CLI menu**; the Marzban menu logs in automatically, no URL/user/password needed
- Backup & restore via Telegram bot
- WARP, bandwidth info (vnstat)

## Requirements

| | Minimum |
|---|---|
| CPU | 1 core |
| RAM | 1 GB |
| Architecture | x86_64 (AMD64) |
| OS | Debian 12 / 13, Ubuntu 22.04 / 24.04 (fresh install) |
| Access | root |

## Install

```bash
apt-get update && apt-get install -y curl
curl -fsSL -o install https://raw.githubusercontent.com/dudul19/marzban-autoscript/main/install
chmod +x install && ./install
```

## Update

`menu` › `06` Change Domain / `07` Renew Cert / `08` Backup — the menu also updates itself when a new version is published.

## Preview

<p align="center">
  <img src="images/dashboard.png" width="260" alt="Login dashboard">
  <img src="images/menu.png" width="260" alt="Main menu">
  <img src="images/cekservice.png" width="260" alt="Check Service">
</p>

Real output from a running VPS. IP and domain are masked.

## Support
- Developer: t.me/dudulrealnofek
- Group: t.me/tfnuklir

## Credits
- [Gozargah Marzban](https://github.com/Gozargah/Marzban)
- [XTLS Xray-core](https://github.com/XTLS/Xray-core)
