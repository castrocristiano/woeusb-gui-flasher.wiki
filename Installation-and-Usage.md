# Instalação e Uso / Installation & Usage

🌐 **Idioma / Language**: [Português (Brasil)](#-português-brasil) | [English](#-english)

---

## 🇧🇷 Português (Brasil)

> [!NOTE]
> O **WoeUSB-GUI** ainda não está publicado no Flathub. Consulte a página **[Flatpak e Flathub](Flatpak-and-Flathub)** para ver o status da submissão e como compilar o pacote localmente.

### 1. Compilar e Executar via Flatpak (Recomendado)

O manifesto `org.woeusb.WoeUsbGui.yml` utiliza o runtime KDE 6.6 (`org.kde.Platform//6.6`) e empacota todas as ferramentas necessárias (`wimlib`, `p7zip`, `PySide6`).

```bash
# 1. Instalar o runtime e SDK do KDE 6.6
flatpak install flathub org.kde.Platform//6.6 org.kde.Sdk//6.6

# 2. Compilar e instalar na instalação do usuário
flatpak-builder --force-clean --user --install build-dir org.woeusb.WoeUsbGui.yml

# 3. Executar o aplicativo
flatpak run org.woeusb.WoeUsbGui
```

> [!TIP]
> Se a compilação falhar com `fuse: mount failed` (comum em containers Docker/Podman ou ambientes restritos), adicione a flag `--disable-rofiles-fuse` ao comando `flatpak-builder`.

### 2. Executar a partir do Código-Fonte (Desenvolvimento)

#### Dependências de Sistema por Distribuição

- **Arch Linux / BigLinux / Manjaro**:
  ```bash
  sudo pacman -S python p7zip wimlib dosfstools udisks2
  ```
- **Fedora**:
  ```bash
  sudo dnf install python3 p7zip p7zip-plugins wimlib-utils dosfstools udisks2
  ```
- **Ubuntu / Debian / Linux Mint / Pop!_OS**:
  ```bash
  sudo apt install python3 python3-venv python3-pip p7zip-full wimtools dosfstools udisks2
  ```

#### Clonando e Preparando o Ambiente Python

##### Opção A: `venv` padrão do Python + `pip`

```bash
git clone https://github.com/castrocristiano/woeusb-gui-flasher.git
cd woeusb-gui-flasher

# 1. Criar e ativar o ambiente virtual
python3 -m venv .venv
source .venv/bin/activate

# 2. Instalar o projeto em modo editável e as dependências de desenvolvimento
pip install -e . --group dev

# 3. Executar a aplicação
woeusb-gui               # ou: ./run.sh
```

##### Opção B: Usando `uv`

```bash
git clone https://github.com/castrocristiano/woeusb-gui-flasher.git
cd woeusb-gui-flasher
uv sync
uv run woeusb-gui        # ou: ./run.sh
```

### 3. Passo a Passo para Criar um Pendrive do Windows

1. **Selecionar a Imagem ISO**: Clique em **Procurar ISO** (ou arraste o arquivo `.iso`) e escolha uma imagem oficial do Windows 10/11. O aplicativo exibirá o nome e o tamanho validado da ISO.
2. **Escolher o Pendrive de Destino**:
   - Conecte um pendrive USB de pelo menos **8 GB** (mínimo técnico suportado pelo filtro: 2 GB).
   - Por segurança, a opção **"Ocultar discos grandes (> 64 GB)"** vem marcada por padrão para esconder HDs/SSDs externos de backup. Caso queira usar uma mídia maior que 64 GiB, desmarque essa caixa.
   - Clique em **Atualizar** se tiver acabado de conectar o dispositivo.
3. **Escolher o Sistema de Arquivos**:
   - **FAT32 (Padrão recomendado)**: Compatível nativamente com **UEFI Secure Boot**. Se a ISO possuir um arquivo `install.wim` maior que 4 GB, o WoeUSB-GUI o dividirá automaticamente em partes `.swm`.
   - **NTFS**: Alternativa para imagens sem restrição de 4 GB por arquivo.
4. **Iniciar a Gravação**:
   - Verifique os dados no diálogo de confirmação (fabricante, modelo, tamanho e caminho `/dev/sdX`) e confirme.
   - Autentique via **Polkit** quando solicitado pelo sistema para permitir a formatação via UDisks2.
   - Acompanhe a barra de progresso, a velocidade estimada e, se desejar, expanda o **Painel de Logs** para ver os detalhes em tempo real.

---

## 🇺🇸 English

> [!NOTE]
> **WoeUSB-GUI** is not yet published on Flathub. See **[Flatpak and Flathub](Flatpak-and-Flathub)** for the submission status and open items.

### 1. Build and Run the Flatpak Locally (Recommended)

The manifest `org.woeusb.WoeUsbGui.yml` targets the KDE 6.6 runtime (`org.kde.Platform//6.6`) and bundles `wimlib`, `p7zip`, and `PySide6`.

```bash
# 1. Install KDE 6.6 runtime and SDK
flatpak install flathub org.kde.Platform//6.6 org.kde.Sdk//6.6

# 2. Build and install into the user installation
flatpak-builder --force-clean --user --install build-dir org.woeusb.WoeUsbGui.yml

# 3. Run the application
flatpak run org.woeusb.WoeUsbGui
```

> [!TIP]
> If the build fails with `fuse: mount failed` (e.g. inside containers or restricted environments), pass `--disable-rofiles-fuse` to `flatpak-builder`.

### 2. Run from Source (Development)

#### System Dependencies by Distribution

- **Arch Linux / BigLinux / Manjaro**:
  ```bash
  sudo pacman -S python p7zip wimlib dosfstools udisks2
  ```
- **Fedora**:
  ```bash
  sudo dnf install python3 p7zip p7zip-plugins wimlib-utils dosfstools udisks2
  ```
- **Ubuntu / Debian / Linux Mint / Pop!_OS**:
  ```bash
  sudo apt install python3 python3-venv python3-pip p7zip-full wimtools dosfstools udisks2
  ```

#### Clone and Prepare the Python Environment

##### Option A: Standard Python `venv` + `pip`

```bash
git clone https://github.com/castrocristiano/woeusb-gui-flasher.git
cd woeusb-gui-flasher

# 1. Create and activate the virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 2. Install the project in editable mode along with development dependencies
pip install -e . --group dev

# 3. Run the application
woeusb-gui               # or: ./run.sh
```

##### Option B: Using `uv`

```bash
git clone https://github.com/castrocristiano/woeusb-gui-flasher.git
cd woeusb-gui-flasher
uv sync
uv run woeusb-gui        # or: ./run.sh
```

### 3. Step-by-Step Guide to Flashing a Windows USB

1. **Select the ISO Image**: Click **Browse ISO** and pick an official Windows 10/11 `.iso` file. Its filename and human-readable size will be displayed.
2. **Select the Target USB Drive**:
   - Plug in a USB flash drive (at least 8 GB recommended for Windows 10/11; 2 GB minimum enforced).
   - **"Hide large drives (> 64 GB)"** is checked by default so external backup HDDs/SSDs are not listed accidentally. Untick it if you intentionally want to flash a drive larger than 64 GiB.
   - Click **Refresh** after plugging in a new drive.
3. **Choose the Filesystem**:
   - **FAT32 (Recommended)**: Standard UEFI layout (`/efi/boot/bootx64.efi`) compatible with **UEFI Secure Boot**. Any `install.wim` larger than 4 GB is automatically split into `.swm` parts.
   - **NTFS**: Optional alternative when native NTFS boot support is desired.
4. **Start Flashing**:
   - Review the confirmation dialog showing vendor, model, capacity, and device path (`/dev/sdX`).
   - Authorize the Polkit prompt when UDisks2 formats the partition.
   - Monitor the progress bar, stage indicator, transfer speed, or open the expandable **Log Panel**.
