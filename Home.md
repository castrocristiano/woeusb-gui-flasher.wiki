# WoeUSB-GUI (Windows Bootable USB Flasher)

Bem-vindo à Wiki oficial do **WoeUSB-GUI Flasher** (`org.woeusb.WoeUsbGui`)! / Welcome to the official **WoeUSB-GUI Flasher** Wiki!

🌐 **Idioma / Language**: [Português (Brasil)](#-português-brasil) | [English](#-english)

---

## 🇧🇷 Português (Brasil)

O **WoeUSB-GUI** é uma aplicação desktop para Linux construída com **Python 3.11+** e **PySide6 (Qt 6)** para criar pendrives USB inicializáveis de instalação do Windows (Windows 10, Windows 11, Windows 7/8) a partir de imagens ISO oficiais. Projetado para funcionar em qualquer distribuição Linux moderna (Arch Linux, BigLinux, Manjaro, Fedora, Ubuntu, Debian, openSUSE) através de empacotamento **Flatpak** sem exigir privilégios de `root` diretos ou `mount -o loop`.

![Janela principal do WoeUSB-GUI](https://raw.githubusercontent.com/castrocristiano/woeusb-gui-flasher/main/assets/screenshots/main-window.png)

### 📚 Navegação da Wiki

- 🚀 **[Instalação e Uso](Installation-and-Usage)** — Como compilar e rodar via Flatpak, executar a partir do código-fonte por distribuição, passo a passo de gravação e solução de problemas.
- 🛡️ **[Arquitetura e Segurança](Architecture-and-Safety)** — Como funcionam os filtros de proteção de discos, prevenção de colisão no mesmo disco físico, extração em espaço de usuário (`7z`), divisão automática de `install.wim` (`wimlib-imagex`) e internacionalização (i18n).
- 📦 **[Flatpak e Flathub](Flatpak-and-Flathub)** — Permissões do sandbox Flatpak, módulos empacotados, validação AppStream, conformidade com a Política de IA Generativa do Flathub e checklist de submissão.
- 🤝 **[Desenvolvimento e Contribuição](Development-and-Contributing)** — Configuração do ambiente com `venv`/`pip` (ou `uv`), testes headless (`pytest`), lint (`ruff`), SonarQube local, CI/CD e Spec-Driven Development (`specs/`).

### ✨ Destaques

- **Proteção contra perda de dados**: Lista apenas dispositivos USB removíveis (`>= 2 GB`), oculta discos do sistema (`/`, `/boot`, `/home`, `swap`), traz o filtro **"Ocultar discos grandes (> 64 GB)"** ativo por padrão e bloqueia a gravação se a ISO estiver no mesmo disco físico de destino.
- **Compatibilidade com UEFI Secure Boot**: Formata em FAT32 (ou NTFS) e divide automaticamente arquivos `install.wim` maiores que 4 GB em partes `.swm` usando `wimlib-imagex split`.
- **Execução segura em User-Space**: Utiliza `org.freedesktop.UDisks2` via D-Bus (com autenticação nativa Polkit) e `7z` em espaço de usuário.

---

## 🇺🇸 English

**WoeUSB-GUI** is a Linux desktop application built with **Python 3.11+** and **PySide6 (Qt 6)** for creating bootable Windows installation USB drives (Windows 10, Windows 11, Windows 7/8) from official ISO images. It targets all major Linux distributions (Arch Linux, BigLinux, Manjaro, Fedora, Ubuntu, Debian, openSUSE) and is packaged as an unprivileged **Flatpak** (`org.woeusb.WoeUsbGui`).

### 📚 Wiki Pages

- 🚀 **[Installation and Usage](Installation-and-Usage)** — Building & running the Flatpak locally, running from source per distro, step-by-step flashing guide, and troubleshooting.
- 🛡️ **[Architecture and Safety](Architecture-and-Safety)** — Deep dive into drive safety filters, same-disk physical collision prevention, user-space extraction (`7z`), automatic `install.wim` splitting (`wimlib-imagex`), and internationalization (i18n).
- 📦 **[Flatpak and Flathub](Flatpak-and-Flathub)** — Sandbox permissions, manifest modules, AppStream metadata validation, Flathub Generative AI Policy compliance, and submission checklist.
- 🤝 **[Development and Contributing](Development-and-Contributing)** — Setting up with `venv`/`pip` (or `uv`), headless testing (`pytest`), linting (`ruff`), local SonarQube, CI/CD workflows, and Spec-Driven Development (`specs/`).

### ✨ Key Highlights

- **Multi-layered Drive Safety**: Lists only removable USB drives (`>= 2 GB`), hides system disks (`/`, `/boot`, `/home`, `swap`), enables **"Hide large drives (> 64 GB)"** by default to protect external backup HDDs/SSDs, and prevents flashing when the source ISO resides on the same physical disk as the target.
- **UEFI Secure Boot Ready**: Formats as FAT32 (or NTFS) and automatically splits `install.wim` files larger than 4 GB into `.swm` parts via `wimlib-imagex split`.
- **Rootless User-Space Pipeline**: Communicates with host `org.freedesktop.UDisks2` over D-Bus (Polkit-authenticated) and extracts ISO archives in user space with `7z`.
