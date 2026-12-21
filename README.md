# claude-desktop-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`claude-desktop`** (Official Claude AI desktop app from Anthropic) dari [https://claude.com/download](https://claude.com/download).

Workflow GitHub Actions berjalan otomatis setiap 4 jam untuk mengecek versi stable terbaru upstream, memperbarui `PKGBUILD`, build `.pkg.tar.zst` di container `archlinux:base-devel`, dan menerbitkan ke tag tetap **`repo`**.

## Install

Tambahkan ke bagian bawah `/etc/pacman.conf`:

```ini
[claude-desktop-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/claude-desktop-repo/releases/download/repo
```

Lalu sinkronkan dan install:

```bash
sudo pacman -Syu claude-desktop
```
