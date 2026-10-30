# Desenvolvimento e Contribuição / Development & Contributing

🌐 **Idioma / Language**: [Português (Brasil)](#-português-brasil) | [English](#-english)

---

## 🇧🇷 Português (Brasil)

Contribuições com relatórios de bugs, melhorias de código, testes e traduções são muito bem-vindas!

### 1. Princípios de Desenvolvimento

- **Segurança em Primeiro Lugar**: Operações de disco nunca devem atingir discos internos ou do sistema. Qualquer alteração em `disk_manager.py` ou `models.py` deve preservar e testar todos os filtros de segurança (`>= 2 GB`, somente removíveis, pontos de montagem do sistema ocultos, filtro `> 64 GiB` ativo por padrão e verificação de colisão no mesmo disco físico).
- **Compatibilidade com Sandbox Flatpak**: Recursos devem funcionar sem `root` dentro do sandbox Flatpak.
- **Interface Responsiva**: Operações demoradas rodam no `BurnWorker` (`QThread`) e comunicam-se com a UI apenas por sinais do Qt.

### 2. Estrutura do Repositório e Especificações (SDD)

O projeto utiliza **Spec-Driven Development (SDD)**. Cada feature possui sua especificação formal, plano técnico, contratos e lista de tarefas dentro da pasta `specs/`:

| Especificação | Escopo |
| :--- | :--- |
| `specs/001-woeusb-gui/` | Aplicação principal PySide6, descoberta UDisks2, extração `7z`, divisão `wimlib-imagex` e empacotamento Flatpak. |
| `specs/002-device-safety-filters/` | Filtro de discos grandes (`> 64 GiB`) ativo por padrão e detecção preventiva de colisão no mesmo disco físico. |
| `specs/003-internationalization/` | Internacionalização baseada em arquivos de texto puro (`locales/*.lang`), detecção automática do idioma do sistema e fallback para inglês. |

### 3. Preparando o Ambiente Python, Testes, Lint e Validações

#### Com `venv` + `pip` (Padrão)

```bash
# Criar e ativar o ambiente virtual
python3 -m venv .venv
source .venv/bin/activate

# Instalar o pacote em modo editável e dependências de desenvolvimento
pip install -e . --group dev

# Lint e formatação com Ruff (mesma configuração do CI)
ruff check .
ruff format --check .

# Executar suíte de testes em modo headless com cobertura
QT_QPA_PLATFORM=offscreen pytest -v --cov=src --cov-report=xml:coverage.xml

# Validar arquivo Desktop e metadados AppStream
desktop-file-validate assets/org.woeusb.WoeUsbGui.desktop
appstreamcli validate --no-net --pedantic assets/org.woeusb.WoeUsbGui.metainfo.xml
```

#### Alternativa com `uv`

```bash
uv sync
uv run ruff check .
uv run ruff format --check .
QT_QPA_PLATFORM=offscreen uv run pytest -v --cov=src --cov-report=xml:coverage.xml
```

### 4. Análise Local com SonarQube (Opcional)

O repositório inclui um ambiente `docker-compose.yml` (compatível com Docker e Podman) para rodar o SonarQube e o `sonar-scanner` localmente:

```bash
# Subir servidor SonarQube
docker compose up -d sonarqube                       # ou: podman-compose up -d sonarqube

# Rodar scanner após gerar coverage.xml
docker compose --profile scan run --rm sonar-scanner

# Encerrar containers
docker compose down
```

### 5. Fluxo de Branches e CI/CD

O pipeline [`.github/workflows/ci.yml`](https://github.com/castrocristiano/woeusb-gui-flasher/blob/main/.github/workflows/ci.yml) executa em pushes para `feature/**`, `phase/**`, `develop`, `main` e em Pull Requests:
1. **Build & Test**: `uv sync`, `ruff check`, `ruff format --check` e `pytest` com cobertura.
2. **SonarQube**: Scan de qualidade e verificação do Quality Gate.
3. **Auto PR**: Na branch `develop`, abre/atualiza automaticamente o PR `develop → main`.
4. **Release**: Na branch `main`, cria uma GitHub Release a partir da versão definida no `pyproject.toml`.

> [!WARNING]
> **Política de IA Generativa**: Nunca utilize ferramentas de IA para editar o manifesto `org.woeusb.WoeUsbGui.yml` nem para interagir com o repositório do Flathub. Sempre declare no PR se houve assistência de IA e revise todo o código submetido.

---

## 🇺🇸 English

Bug reports, code improvements, tests, and translations are welcome!

### 1. Development Principles

- **Safety First**: Disk operations must never touch internal or system disks. Changes to `disk_manager.py` or `models.py` must keep all safety filters intact and covered by automated tests (`>= 2 GB`, removable only, system mounts hidden, `> 64 GiB` large-drive filter enabled by default, and same-disk collision check).
- **Sandbox Compatible**: Features must work inside the unprivileged Flatpak sandbox.
- **Responsive UI**: Long tasks run inside `BurnWorker` (`QThread`) and communicate with the UI strictly via Qt signals.

### 2. Spec-Driven Development (`specs/`)

New features follow **Spec-Driven Development (SDD)** under `specs/NNN-feature-name/`:

| Specification | Scope |
| :--- | :--- |
| `specs/001-woeusb-gui/` | Core PySide6 application, UDisks2 discovery, `7z` extraction, `wimlib-imagex` splitting, and Flatpak packaging. |
| `specs/002-device-safety-filters/` | Default-enabled large-drive filter (`> 64 GiB`) and same-disk physical collision detection. |
| `specs/003-internationalization/` | Plain-text translation catalogs (`locales/*.lang`), OS language priority resolution, and English fallback. |

### 3. Preparing the Python Environment, Tests, Linter, and Metadata Checks

#### Using Standard `venv` + `pip`

```bash
# Create and activate the virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install the package in editable mode along with dev dependencies
pip install -e . --group dev

# Lint and format check (same as CI)
ruff check .
ruff format --check .

# Headless test suite with coverage
QT_QPA_PLATFORM=offscreen pytest -v --cov=src --cov-report=xml:coverage.xml

# Desktop entry and AppStream validation
desktop-file-validate assets/org.woeusb.WoeUsbGui.desktop
appstreamcli validate --no-net --pedantic assets/org.woeusb.WoeUsbGui.metainfo.xml
```

#### Alternative Using `uv`

```bash
uv sync
uv run ruff check .
uv run ruff format --check .
QT_QPA_PLATFORM=offscreen uv run pytest -v --cov=src --cov-report=xml:coverage.xml
```

### 4. Local SonarQube Analysis (Optional)

A local SonarQube server and scanner are provided in `docker-compose.yml` (works with Docker or Podman):

```bash
docker compose up -d sonarqube                       # or: podman-compose up -d sonarqube
docker compose --profile scan run --rm sonar-scanner # run after generating coverage.xml
docker compose down
```

### 5. Branching Workflow & CI/CD

[`.github/workflows/ci.yml`](https://github.com/castrocristiano/woeusb-gui-flasher/blob/main/.github/workflows/ci.yml) runs on `feature/**`, `phase/**`, `develop`, `main`, and PRs:
1. **Build & Test**: `uv sync`, `ruff check`, `ruff format --check`, and `pytest` with coverage.
2. **SonarQube**: Static analysis and Quality Gate enforcement.
3. **Auto PR**: Pushes to `develop` automatically open/update a `develop → main` PR.
4. **Release**: Merges to `main` publish a GitHub Release tagged from `pyproject.toml`.

> [!WARNING]
> **Generative AI Policy**: Do not use AI tools to write or edit `org.woeusb.WoeUsbGui.yml`, and never use bots/AI to interact with `flathub/flathub`. Disclose any AI assistance in your PR description and review all submitted code.
