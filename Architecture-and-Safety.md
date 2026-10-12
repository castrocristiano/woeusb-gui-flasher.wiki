# Arquitetura e Segurança / Architecture & Safety

🌐 **Idioma / Language**: [Português (Brasil)](#-português-brasil) | [English](#-english)

---

## 🇧🇷 Português (Brasil)

O **WoeUSB-GUI** foi projetado com dois pilares fundamentais: **segurança inegociável contra perda de dados** e **execução em espaço de usuário compatível com Flatpak**.

### 1. Camadas de Segurança de Dispositivos (`disk_manager.py` & `models.py`)

Operações de formatação são destrutivas. Para impedir acidentes com discos internos ou unidades de backup, o sistema aplica 5 filtros em cascata:

1. **Descoberta via UDisks2 D-Bus (com fallback `lsblk`)**: Consulta o serviço `org.freedesktop.UDisks2` do host sem precisar de acesso bruto ao `/dev` ou execução como `root`.
2. **Isolamento de Discos do Sistema**: Qualquer dispositivo não removível, disco interno (SATA/NVMe), partição `swap` ou disco que contenha pontos de montagem críticos (`/`, `/boot`, `/boot/efi`, `/home`, `/var`, `/usr`) é categoricamente excluído.
3. **Capacidade Mínima (`>= 2 GB`)**: Dispositivos menores que 2 GB ou leitores de cartão vazios (`0 B`) são ignorados.
4. **Filtro de Discos Grandes (`> 64 GiB` / `68,7 GB`)**:
   - A caixa **"Ocultar discos grandes (> 64 GB)"** inicia **marcada por padrão**.
   - Oculta HDs e SSDs externos de grande porte (128 GB, 500 GB, 1 TB+) usados para backup, mantendo visíveis pendrives comerciais de até 64 GB.
   - Pode ser desmarcada a qualquer momento com atualização instantânea da lista.
5. **Prevenção de Colisão no Mesmo Disco Físico**:
   - Resolve symlinks (`Path.resolve()`) do arquivo `.iso` selecionado e identifica o dispositivo de bloco físico pai através de `/proc/self/mountinfo` e `os.stat().st_dev`.
   - Se a ISO estiver armazenada no mesmo disco físico que o destino selecionado (em qualquer partição dele), o botão **Iniciar** é bloqueado com um aviso explicativo.
   - A verificação é executada novamente no `BurnWorker` imediatamente antes de qualquer etapa de desmontagem ou formatação.

### 2. Pipeline de Gravação Assíncrono (`burn_engine.py`)

Toda a gravação ocorre na thread dedicada `BurnWorker(QThread)`, comunicando-se com a interface gráfica exclusivamente via *Qt Signals* para manter a janela fluida:

```mermaid
flowchart LR
    A["Validação Pré-Voo\n(Mesmo Disco & elegibilidade)"] --> B["Desmontagem e Formatação\n(UDisks2 / udisksctl)"]
    B --> C["Extração da ISO\n(7z em User-Space)"]
    C --> D{"install.wim > 4 GB\nem FAT32?"}
    D -- Sim --> E["Divisão WIM -> SWM\n(wimlib-imagex split)"]
    D -- Não --> F["Cópia Direta & Bootloader\n(/efi/boot/bootx64.efi)"]
    E --> F
    F --> G["Sincronização (sync)\n& Desmontagem Limpa"]
```

- **Sem `mount -o loop`**: Como containers Flatpak bloqueiam montagens de loop de kernel, o conteúdo da ISO é extraído diretamente em espaço de usuário com `7z`.
- **Divisão automática de `install.wim`**: O sistema de arquivos FAT32 possui limite de 4 GiB por arquivo, mas as ISOs modernas do Windows 10/11 contêm um `sources/install.wim` de 4,5 GB a 6 GB. O WoeUSB-GUI exclui o `install.wim` da extração inicial do `7z` e utiliza `wimlib-imagex split` para dividi-lo em partes `install.swm`, `install2.swm`, etc. (de até 3800 MiB cada) diretamente no pendrive.
- **Cancelamento Seguro**: Caso o usuário cancele a operação, o `BurnWorker` encerra os subprocessos filhos (`SIGTERM` / `SIGKILL`), sincroniza o sistema de arquivos e desmonta o pendrive de forma limpa.

### 3. Internacionalização (`003-internationalization`)

A arquitetura de internacionalização (especificada em `specs/003-internationalization/`) separa todas as mensagens de interface, diálogos, estágios de progresso e logs gerados pelo aplicativo em arquivos de texto puro (`locales/en.lang`, `locales/pt_BR.lang`):
- **Prioridade do Sistema**: Detecta automaticamente o idioma seguindo a ordem do sistema operacional (`LANGUAGE`, `LC_ALL`, `LC_MESSAGES`, `LANG` e `QLocale.system().uiLanguages()`).
- **Fallback Resiliente**: Usa inglês (`en.lang`) como idioma padrão e fallback individual por chave caso uma tradução não exista ou apresente linha malformada.

---

## 🇺🇸 English

**WoeUSB-GUI** is built around two core principles: **non-negotiable drive safety** and **rootless user-space execution inside Flatpak**.

### 1. Multi-Layered Drive Safety (`disk_manager.py` & `models.py`)

Formatting a block device is irreversible. To protect internal system drives and external backup media, five safety checks are enforced:

1. **UDisks2 D-Bus Discovery (with `lsblk` fallback)**: Queries the host `org.freedesktop.UDisks2` daemon without raw `/dev` access or root privileges.
2. **System Drive Isolation**: Any non-removable drive, internal disk (SATA/NVMe), `swap` device, or disk holding system mount points (`/`, `/boot`, `/boot/efi`, `/home`, `/var`, `/usr`) is unconditionally excluded.
3. **Minimum Capacity (`>= 2 GB`)**: Drives smaller than 2 GB or empty card readers (`0 B`) are ignored.
4. **Large-Drive Filter (`> 64 GiB` / `68.7 GB`)**:
   - The **"Hide large drives (> 64 GB)"** checkbox is **enabled by default**.
   - Hides external backup HDDs and SSDs (128 GB, 500 GB, 1 TB+) while keeping standard USB flash drives up to 64 GB visible.
   - Can be toggled off with a single click to immediately list larger removable drives.
5. **Same-Disk Physical Collision Check**:
   - Resolves symlinks (`Path.resolve()`) on the selected `.iso` file and determines its underlying parent physical block device via `/proc/self/mountinfo` and `os.stat().st_dev`.
   - If the ISO resides on any partition of the selected target physical disk, the **Start** button is disabled with a clear warning.
   - The check runs a second time inside `BurnWorker` right before any unmount or format operation.

### 2. Asynchronous Burn Pipeline (`burn_engine.py`)

All long-running operations run inside `BurnWorker(QThread)` and communicate with the GUI strictly via *Qt Signals*:

- **No `mount -o loop`**: Because Flatpak sandboxes prohibit kernel loop mounts, ISO archives are extracted in user space using `7z`.
- **Automatic `install.wim` Splitting**: FAT32 has a 4 GiB single-file limit, while modern Windows 10/11 ISOs ship a `sources/install.wim` exceeding 4 GB. WoeUSB-GUI skips `install.wim` during the initial `7z` pass and runs `wimlib-imagex split` to generate `install.swm`, `install2.swm`, etc. (`<= 3800 MiB` chunks), preserving full UEFI Secure Boot compatibility on FAT32.
- **Safe Cancellation**: Canceling terminates child processes (`SIGTERM` / `SIGKILL`), flushes buffers (`sync`), and cleanly unmounts the target partition.

### 3. Internationalization (`003-internationalization`)

Defined in `specs/003-internationalization/`, the i18n subsystem stores all user-facing UI labels, dialogs, progress stages, and app-generated log messages in human-editable plain-text catalog files (`locales/en.lang`, `locales/pt_BR.lang`):
- **System Language Priority**: Automatically selects the first supported language from the OS preference chain (`LANGUAGE`, `LC_ALL`, `LC_MESSAGES`, `LANG`, `QLocale.system().uiLanguages()`), matching regional variants to base languages.
- **English Fallback**: Uses English (`en.lang`) both globally and per message key if a translation is missing or malformed.
