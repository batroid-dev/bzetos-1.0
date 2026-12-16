# BzetOS 1.0 (Hallucination)

**BzetOS 1.0 "Hallucination"** — a modern, AI-assisted desktop operating system for amd64, built on Debian 13 (Trixie) and KDE Plasma 6.

- **Version:** 1.0 · **Codename:** Hallucination · **Architecture:** amd64
- **Boot:** Hybrid ISO — UEFI (GPT) + Legacy BIOS (MBR), USB and DVD
- **Developer:** Yusuf Baturalp Sönmez
- **Website:** https://batroid.com.tr/os
- **Updates (OTA):** https://github.com/batroid-dev/bzetos-updates

---

## Highlights

- **Own installer & first-run experience:** A native setup wizard (19 languages, RTL support) with UEFI/BIOS installation, dual-boot friendly EFI handling and PIN sign-in.
- **Universal app support:** Opens and installs `.deb`, `.apk`, `.exe`, `.dmg`, `.AppImage`, `.rpm`, `.flatpak` and `.snap` from a single place — Android, Windows, Linux (Arch) and macOS app layers are prepared on demand.
- **BzetOS Suite:** Pulse (dynamic island), Snap, View, Clip, Quick Center, Magic Lens and Task Manager.
- **AI-assisted apps:** Applicot, Widget Studio, Ses Notu (online + offline speech-to-text), Ders Asistanı, ClipMind, Focus, Runner, Books and Connect.
- **Modern desktop:** Floating glass bottom panel, custom SDDM, Plymouth and GRUB themes, Inter / Noto Sans typography.
- **Performance:** Automatic zram tuning by RAM size, snapshots and safe OTA updates.

## Downloads

The ISO is published in [Releases](https://github.com/batroid-dev/bzetos-1.0/releases) split into parts (GitHub's 2 GB per-file limit). Join and verify:

```bash
cat BzetOS-1.0-Hallucination-amd64.iso.part* > BzetOS-1.0-Hallucination-amd64.iso
sha256sum -c BzetOS-1.0-Hallucination-amd64.iso.sha256
```

Windows (PowerShell / CMD):

```bat
copy /b BzetOS-1.0-Hallucination-amd64.iso.part0+BzetOS-1.0-Hallucination-amd64.iso.part1 BzetOS-1.0-Hallucination-amd64.iso
```

Write it to a USB stick (8 GB+) with Rufus (DD mode), balenaEtcher or `dd`.

## System Requirements

| | Minimum | Recommended |
| :--- | :--- | :--- |
| CPU | 64-bit (amd64), 2 cores | 4+ cores |
| RAM | 4 GB | 8 GB+ |
| Disk | 30 GB | 64 GB+ SSD |
| Firmware | UEFI or Legacy BIOS | UEFI |

## System Architecture

| Component | Technology / Stack |
| :--- | :--- |
| **Base Distribution** | Debian 13 Trixie (`.deb` / `apt`) |
| **Kernel** | Linux 6.12 LTS |
| **Desktop Environment** | KDE Plasma 6 |
| **System Apps** | Python 3, PyQt6 |
| **Networking** | NetworkManager |
| **Boot** | GRUB2 (UEFI + BIOS), ISOLINUX, Plymouth |

## License

GPL-3.0 — see [LICENSE](LICENSE).
