<div align="center">

![RedMitu banner](assets/banner.png)

# Tim (RedMitu)

**Low-level systems builder. I make operating systems, kernels, and small tools from scratch.**

[![GitHub](https://img.shields.io/badge/GitHub-redmitu-181717?style=for-the-badge&logo=github)](https://github.com/redmitu)
[![RubookOS](https://img.shields.io/badge/Main_Project-RubookOS-EE2D5F?style=for-the-badge)](https://github.com/redmitu/RubookOS)
[![Wiki](https://img.shields.io/badge/Docs-RubookOS_Wiki-57FF57?style=for-the-badge&logo=github)](https://github.com/redmitu/RubookOS/wiki)

<sub>Based in Lviv, Ukraine · One component at a time: boot it, test it, ship it.</sub>

</div>

---

## What I'm building

<a href="https://github.com/redmitu/RubookOS">
  <img src="https://raw.githubusercontent.com/redmitu/RubookOS/main/assets/logo.png" alt="RubookOS logo" width="170" align="right" />
</a>

### [RubookOS](https://github.com/redmitu/RubookOS)

An original operating system written from scratch in **C and x86 assembly**.  
No Linux. No BSD. No borrowed kernel — just GRUB, a custom kernel, and real hardware/VM boots.

**Current release: 0.1.5 (real, tested)**
- GRUB Multiboot2 boot with custom GDT / IDT / ISR + IRQ handling
- 8259A PIC, 100 Hz PIT timer, PS/2 keyboard, VGA text console, COM1 serial
- PC speaker driver with boot chime and `beep` / `tone <hz> <ms>` commands
- Built-in shell: `help`, `version`, `uptime`, `echo`, `clear`, `beep`, `tone`, `reboot`, `shutdown`
- Bootable ISO for QEMU and VMware, with GitHub Actions build + boot/shell tests

**Docs:** [Wiki](https://github.com/redmitu/RubookOS/wiki) · [Setup](https://github.com/redmitu/RubookOS/wiki/Setup) · [Roadmap](https://github.com/redmitu/RubookOS/wiki/Roadmap)

<br clear="right"/>

<div align="center">
  <a href="https://github.com/redmitu/RubookOS">
    <img src="https://raw.githubusercontent.com/redmitu/RubookOS/main/assets/screenshots/shell.png" alt="RubookOS 0.1.5 shell running in QEMU" width="760" />
  </a>
  <br/>
  <sub>Real QEMU VGA capture — RubookOS 0.1.5 shell session.</sub>
</div>

---

## Projects

| Project | What it is | Status |
|---|---|:---:|
| **[RubookOS](https://github.com/redmitu/RubookOS)** | From-scratch OS (i386 → x86_64), Ruby & Book themed | Active |
| **[redmitugram-android](https://github.com/redmitu/redmitugram-android)** | Telegram for Android fork with multi-server/self-hosted MTProto support | Active |
| **[hamtigram-desktop](https://github.com/redmitu/hamtigram-desktop)** | Open desktop client for HamtiGram (Windows/Linux) | Archived |
| **[linux-fogorow](https://github.com/redmitu/linux-fogorow)** | Custom Linux kernel tree experiment (fogorow) | Archived |
| **[android_device_samsung_m12](https://github.com/redmitu/android_device_samsung_m12)** | Samsung M12 device tree / TWRP experiments | Archived |
| **[VisionGas](https://github.com/redmitu/VisionGas)** | openSUSE-inspired creative desktop editor concept prototype | Archived |
| **[TileForge](https://github.com/redmitu/TileForge)** | "Metro" tile/app builder prototype | Archived |
| **[nordlydev.github.io](https://github.com/redmitu/nordlydev.github.io)** | Small website project | Archived |

<details>
<summary><b>More experiments</b></summary>

| Repo | Note | Status |
|---|---|:---:|
| [flow2api](https://github.com/redmitu/flow2api) | Fork / API experiment | Archived |
| [kattmio](https://github.com/redmitu/kattmio) | Personal info page | Archived |

</details>

> **Active** = currently being worked on. **Archived** = paused, prototype, or parked.

---

## Toolbox

```text
Languages    C · x86 Assembly · Python · Shell · Java/Kotlin (Android) · HTML/CSS/JS
OS dev       GRUB/Multiboot2 · GDT/IDT · PIC/PIT · PS/2 · VGA text · PC speaker · QEMU/GDB
Build/CI     Make · GCC/LD · GitHub Actions · ISO/GRUB toolchain
Platforms    Linux · VMware · QEMU · Android device trees / TWRP
```

---

## GitHub stats

<div align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=redmitu&show_icons=true&theme=transparent&hide_border=true&title_color=EE2D5F&icon_color=57FF57&text_color=c9d1d9&ring_color=EE2D5F" alt="RedMitu GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=redmitu&layout=compact&theme=transparent&hide_border=true&title_color=EE2D5F&text_color=c9d1d9&langs_count=8" alt="Top languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=redmitu&theme=transparent&hide_border=true&ring=EE2D5F&fire=EE2D5F&currStreakLabel=57FF57&sideLabels=c9d1d9&dates=8b949e" alt="GitHub streak" />
</div>

---

<div align="center">

**Main focus:** [RubookOS](https://github.com/redmitu/RubookOS) · [Wiki](https://github.com/redmitu/RubookOS/wiki) · [Issues](https://github.com/redmitu/RubookOS/issues)

<sub>Built from scratch. No fake milestones.</sub>

</div>
