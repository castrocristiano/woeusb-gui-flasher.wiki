# Flatpak e Flathub / Flatpak & Flathub

🌐 **Idioma / Language**: [Português (Brasil)](#-português-brasil) | [English](#-english)

---

## 🇧🇷 Português (Brasil)

Esta página resume a arquitetura de empacotamento Flatpak (`org.woeusb.WoeUsbGui`), as permissões do sandbox, a conformidade com a política de IA Generativa do Flathub e os itens abertos antes da submissão oficial (documentados em detalhes em [`docs/FLATHUB.md`](https://github.com/castrocristiano/woeusb-gui-flasher/blob/main/docs/FLATHUB.md)).

### 1. Identidade da Aplicação

| Campo | Valor |
| :--- | :--- |
| **Application ID** | `org.woeusb.WoeUsbGui` |
| **Tipo** | `desktop-application` |
| **Licença do Projeto** | `GPL-3.0-or-later` |
| **Licença dos Metadados** | `CC0-1.0` |
| **Runtime / SDK** | `org.kde.Platform` / `org.kde.Sdk` (`6.6`) |
| **Comando** | `woeusb-gui` |

### 2. Módulos Empacotados

| Módulo | Versão / Fonte | Finalidade |
| :--- | :--- | :--- |
| `wimlib` | `1.14.5` (tarball oficial, `--without-fuse --without-ntfs-3g`) | Fornece `wimlib-imagex split` para dividir `install.wim` > 4 GB |
| `p7zip` | `17.05` (tarball GitHub) | Fornece `7z` para extração da ISO em espaço de usuário |
| `python3-pyside6` | `shiboken6` + `PySide6_Essentials` `6.6.3` (wheels `x86_64`) | Bindings Qt 6 para Python |
| `woeusb-gui` | Pacote Python local | Instala o aplicativo, ícone SVG, `.desktop` e `.metainfo.xml` |

### 3. Permissões do Sandbox (`finish-args`)

| Permissão | Status | Justificativa |
| :--- | :--- | :--- |
| `--system-talk-name=org.freedesktop.UDisks2` | Obrigatória | Listar pendrives, formatar, montar e desmontar via UDisks2 do host sem root. |
| `--filesystem=/run/media:rw` | Obrigatória | Gravar os arquivos extraídos do Windows no ponto de montagem criado pelo UDisks2. |
| `--filesystem=host:ro` | Obrigatória | Ler a `.iso` e resolver em qual dispositivo de bloco físico ela reside (verificação de mesmo disco via `/proc/self/mountinfo` + `st_dev`). |
| `--socket=wayland` / `--socket=fallback-x11` | Obrigatória | Exibição nativa em Wayland com fallback para X11. |
| `--share=ipc` / `--device=dri` | Obrigatória | Memória compartilhada X11 e aceleração gráfica por GPU. |
| `--talk-name=org.freedesktop.Flatpak` | **Remover antes de submeter** | Presente no manifesto atual, mas **não utilizada pelo código**. Deve ser removida manualmente antes do PR ao Flathub. |

### 4. Conformidade com a Política de IA Generativa do Flathub

De acordo com os [requisitos e política de IA Generativa do Flathub](https://docs.flathub.org/docs/for-app-authors/requirements):

1. **Declaração obrigatória**: O uso de assistência de IA Generativa no código, testes e documentação é declarado de forma transparente no `README.md`, `CONTRIBUTING.md` e `docs/FLATHUB.md`.
2. **Manifesto Flatpak escrito por humano**: O Flathub proíbe manifestos gerados ou assistidos por IA. O manifesto enviado ao repositório `flathub/flathub` deve ser escrito e mantido manualmente pelo mantenedor humano.
3. **Zero automação/IA na submissão ao Flathub**: PRs, commits, descrições e respostas aos revisores no Flathub são feitos exclusivamente de forma manual pelo mantenedor.

### 5. Checklist de Pendências antes da Submissão ao Flathub

- [ ] Remover `--talk-name=org.freedesktop.Flatpak` manualmente do manifesto.
- [ ] Preparar justificativa detalhada para `--filesystem=host:ro` (verificação de colisão de disco físico).
- [ ] Substituir `type: dir` por fonte `git` (tag + commit) ou `archive` (tarball de release com `sha256`).
- [ ] Garantir que a captura de tela `assets/screenshots/main-window.png` esteja publicada na branch `main`.
- [ ] Definir arquiteturas (`x86_64` via `flathub.json` ou incluir wheels `aarch64`).
- [ ] Verificar ciclo de vida do runtime `org.kde.Platform` e propriedade do domínio do App ID (`org.woeusb.WoeUsbGui` vs `io.github.castrocristiano.WoeUsbGui`).
- [ ] Executar `flatpak-builder-lint` no manifesto e no diretório de build.

---

## 🇺🇸 English

This page summarizes the Flatpak packaging architecture (`org.woeusb.WoeUsbGui`), sandbox permissions, Flathub Generative AI policy compliance, and open items prior to submission (documented in detail in [`docs/FLATHUB.md`](https://github.com/castrocristiano/woeusb-gui-flasher/blob/main/docs/FLATHUB.md)).

### 1. Application Identity

| Field | Value |
| :--- | :--- |
| **Application ID** | `org.woeusb.WoeUsbGui` |
| **Component Type** | `desktop-application` |
| **Project License** | `GPL-3.0-or-later` |
| **Metadata License** | `CC0-1.0` |
| **Runtime / SDK** | `org.kde.Platform` / `org.kde.Sdk` (`6.6`) |
| **Command** | `woeusb-gui` |

### 2. Bundled Modules

| Module | Version / Source | Purpose |
| :--- | :--- | :--- |
| `wimlib` | `1.14.5` (official tarball, `--without-fuse --without-ntfs-3g`) | Provides `wimlib-imagex split` for `install.wim` > 4 GB |
| `p7zip` | `17.05` (GitHub release tarball) | Provides `7z` for user-space ISO extraction |
| `python3-pyside6` | `shiboken6` + `PySide6_Essentials` `6.6.3` (`x86_64` wheels) | Qt 6 Python bindings |
| `woeusb-gui` | Local Python package | Installs the app, SVG icon, `.desktop`, and `.metainfo.xml` |

### 3. Sandbox Permissions (`finish-args`)

| Permission | Status | Justification |
| :--- | :--- | :--- |
| `--system-talk-name=org.freedesktop.UDisks2` | Required | Enumerate removable drives and format/mount/unmount through host UDisks2 without root. |
| `--filesystem=/run/media:rw` | Required | Write extracted Windows files to the mount point created by UDisks2. |
| `--filesystem=host:ro` | Required | Read the `.iso` and resolve its underlying physical block device for the same-disk collision check (`/proc/self/mountinfo` + `st_dev`). |
| `--socket=wayland` / `--socket=fallback-x11` | Required | Native Wayland display with X11 fallback. |
| `--share=ipc` / `--device=dri` | Required | X11 shared memory and GPU-accelerated rendering. |
| `--talk-name=org.freedesktop.Flatpak` | **Remove before submission** | Currently in the manifest but **unused by the code**. Must be removed by hand before opening the Flathub PR. |

### 4. Flathub Generative AI Policy Compliance

In accordance with [Flathub's requirements and Generative AI policy](https://docs.flathub.org/docs/for-app-authors/requirements):

1. **Mandatory Disclosure**: AI assistance in application code, tests, and documentation is disclosed in `README.md`, `CONTRIBUTING.md`, and `docs/FLATHUB.md`.
2. **Hand-Written Flatpak Manifest**: Flathub does not accept AI-generated or AI-assisted manifests. The manifest submitted to `flathub/flathub` will be written and maintained by hand by the human maintainer.
3. **Human-Only Submission Process**: All Flathub PRs, commits, descriptions, and reviewer replies are authored manually by the maintainer without AI tools or bots.

### 5. Pre-Submission Checklist

- [ ] Remove `--talk-name=org.freedesktop.Flatpak` from the manifest by hand.
- [ ] Prepare the `--filesystem=host:ro` justification for the same-disk collision check.
- [ ] Replace `type: dir` with a pinned `git` tag/commit or release `archive` (`sha256`).
- [ ] Ensure `assets/screenshots/main-window.png` is published on `main`.
- [ ] Configure target architectures (`x86_64` via `flathub.json` or add `aarch64` wheels).
- [ ] Verify `org.kde.Platform` branch lifecycle and App ID domain ownership (`org.woeusb.WoeUsbGui` vs `io.github.castrocristiano.WoeUsbGui`).
- [ ] Run `flatpak-builder-lint` on both the manifest and build directory.
