# MiniOS Live (Fork de Contribuicao Open-Source)

<p align="center">
  <img src="docs/assets/banner_hero_1600x900.png" alt="MiniOS Live 6.0.5 Ultra com desktop Debian 13 Trixie, modulos SquashFS e menu de boot GRUB2" width="100%" />
</p>

Este repositorio e um **fork de contribuicao open-source** mantido por [Edvan Pinheiro](https://edvan.org) a partir do projeto oficial [minios-linux/minios-live](https://github.com/minios-linux/minios-live) (sistema modular de criacao de imagens ISO live do **MiniOS 6.0.5** baseado em Debian 13 Trixie, Ubuntu e Devuan com pacotes SquashFS `.sb` e gerenciador condicional CondinAPT).

- **Contribuicao direta ao projeto oficial:** [Issue #175](https://github.com/minios-linux/minios-live/issues/175) e [PR #176](https://github.com/minios-linux/minios-live/pull/176) na branch `feat/grub-modern-theme`, trazendo modernizacao visual leve em **9-slice HUD** para o tema **GRUB2** (`linux-live/bootfiles/boot/grub/minios-theme/`, **31 ativos PNG totalizando 3.030 bytes sob licenca GPL-2.0**, inspirados no projeto [GrubUi](https://github.com/Edvan-Pinheiro/GrubUi)).
- **Melhorias tecnicas da proposta:** correcao de diretivas duplicadas (`item_icon_space`) e selecao coringa `*_*.png` no `theme.txt`, fallback escuro `#050A14`, barra de rolagem dedicada, compatibilidade integral com GRUB 2.12 (BIOS/UEFI) e preservacao dos ganchos de traducao i18n em 9 idiomas.
- **Portfolio e projeto upstream:** [edvan.org/projetos/minios-live/](https://edvan.org/projetos/minios-live/) · [minios-linux/minios-live](https://github.com/minios-linux/minios-live)

### Capturas Reais do Sistema (ISO MiniOS 6.0.5 em QEMU KVM)

| Boot UEFI GRUB2 | Desktop MiniOS Ultra | Menu de Modulos XFCE | Terminal e Bundles `.sb` |
| :---: | :---: | :---: | :---: |
| ![GRUB2 UEFI](docs/prints/01_boot_grub.png) | ![Desktop XFCE MiniOS](docs/prints/02_desktop_xfce.png) | ![Menu Create Module](docs/prints/03_menu_contexto_modulo.png) | ![Terminal live Debian 13](docs/prints/04_terminal_sistema.png) |

<p align="left">
  <img src="docs/assets/icone_512.png" alt="Icone oficial do MiniOS Live" width="96" />
</p>

---

## Documentacao Oficial do Projeto Upstream (`minios-linux/minios-live`)

# ![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/minios-linux/minios-live/total?style=for-the-badge&logoSize=30&label=%20TOTAL%20DOWNLOADS&labelColor=white&color=orange)

<img width="1280" height="800" alt="MiniOS Standard" src="https://github.com/user-attachments/assets/e1026126-1a33-4a62-9122-f1ac4d23399d" />

MiniOS is a reliable and user-friendly portable system with a graphical interface. These scripts build a bootable MiniOS ISO image.

## 🌐 Resources

Learn more about using and building MiniOS:

### 🖥️ Official Website

The [official website](https://minios.dev) is your central hub for information about MiniOS.  Find details on the different editions available, their respective features, community forums for support, and direct download links for the ISO images.

### 📚 Official Wiki

The [official Wiki](https://github.com/minios-linux/minios-live/wiki) provides in-depth knowledge and practical guidance for working with MiniOS. Explore comprehensive guides covering installation procedures, system configuration, customization options, and how to extend functionality with modules.

### 🚀 Quick Start Guide

New to MiniOS? Start with our comprehensive [Quick Start Guide](https://github.com/minios-linux/minios-live/wiki/Quick-Start) that covers everything from choosing the right edition to setting up security and customizing your system. Perfect for beginners and experienced users alike.

**Note:**

* For information on building MiniOS and modifying modules, read the [Building MiniOS Guide](https://github.com/minios-linux/minios-live/wiki/Building-MiniOS).

## ✍️ Authors

MiniOS was created by:
- [crims0n](https://github.com/crim50n) - the original author and maintainer of MiniOS
- [.nemesis](https://github.com/zukhovich) - designer and developer of the MiniOS graphical interface
- [FershoUno](https://github.com/fershouno) - tester and contributor to the MiniOS project
- [sfs-pra](https://github.com/sfs-pra) - developer of the PuppyRus Linux and contributor to the MiniOS project
- [betcher](https://github.com/betcher) - developer of the ROSA Barium and contributor to the MiniOS project
- [gumanzoy](https://github.com/gumanzoy) - developer of the PocketHandyBox and contributor to the MiniOS project
- [xDoofy92](https://github.com/xDoofy92) - media support for the MiniOS project
