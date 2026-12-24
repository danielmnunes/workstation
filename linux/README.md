# Automação de Estação de Trabalho Linux via Mise (mise.jdx.dev)

Camada desktop Linux do monorepo `workstation`: provisionamento declarativo e auditável de ferramentas, dependências e aplicativos em Ubuntu.

---

## 📁 Estrutura do Diretório

```text
.
├── config.toml            # Configuração única do Mise (raiz do monorepo): [tools] e [tasks]
├── linux/
│   ├── setup-mise.sh      # Script inicial de bootstrap e verificação da máquina
│   └── tasks/             # Módulos idempotentes de provisionamento (ignorados em WSL)
│       ├── system-deps.sh # Compiladores e bibliotecas C/C++ (build-essential, etc.)
│       ├── docker.sh      # Docker Engine, Compose e permissões de usuário
│       ├── fonts.sh       # JetBrains Mono Nerd Font (para Starship e Eza)
│       ├── flatpaks.sh    # Flathub + Bitwarden, Bruno e Obsidian
│       ├── snaps.sh       # Aplicativos Snap (Firefox, etc.)
│       └── agents.sh      # Agentes de IA (OpenCode, Codex, Herdr, Cursor, etc.)
├── wsl/                   # Camada WSL 2 (.wslconfig, wsl.conf, zsh, scripts, guia)
└── vscode/                # Fonte única de extensões, temas e perfis do VS Code
```

---

## 🚀 Como Usar

### 1. Apenas Verificar o Status do Sistema (Não altera nada)
```bash
./linux/setup-mise.sh --check
```

### 2. Simular o Processo de Instalação (Dry-run)
```bash
./linux/setup-mise.sh --dry-run
```

### 3. Executar o Setup Completo (Interativo)
```bash
./linux/setup-mise.sh
```

O script aponta `~/.config/mise` para a raiz do repositório (symlink), de modo que um `git pull` já atualiza a configuração.

---

## 🛠️ Comandos do Mise (após o setup)

Com o `config.toml` da raiz aplicado, você pode disparar qualquer módulo diretamente pelo Mise:

```bash
mise run check:all        # Verifica o status de todos os módulos sem instalar nada
mise run bootstrap        # Executa o provisionamento completo do zero
mise run system:deps      # Apenas compiladores e bibliotecas APT
mise run system:docker    # Apenas Docker e permissões
mise run install:fonts    # Apenas as fontes Nerd Fonts
mise run install:flatpaks # Apenas os Flatpaks
mise run install:agents   # Apenas os Agentes de IA
mise run mise:tools       # Apenas as ferramentas declaradas no [tools]
mise run wsl:check        # Verificação específica da camada WSL
```

Os módulos em `linux/tasks/` detectam WSL e saem sem alterar nada quando executados dentro da distro; lá o provisionamento é feito por `wsl/install.sh`.
