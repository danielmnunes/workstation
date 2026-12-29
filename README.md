# workstation

Monorepo único da estação de trabalho: **um `config.toml` do mise**, uma camada para Linux desktop, uma para WSL 2 e a fonte única das configurações do VS Code.

```text
.
├── config.toml     # Único config.toml: [tools], [tasks], [bootstrap.*], [dotfiles]
├── git/            # Hooks globais do Git (commit-msg para trailer Assisted-by)
├── linux/          # Desktop Ubuntu (bootstrap, módulos de provisionamento)
├── wsl/            # WSL 2 Ubuntu 26.04 (.wslconfig, wsl.conf, zsh, Starship, scripts, guia)
└── vscode/         # Fonte única de extensões, temas e perfis do VS Code
```

Não existem outros `config.toml` nem cópias divergentes de perfis do VS Code em repositórios ativos.

## Aplicar

### Linux desktop

```bash
git clone <url-deste-repo> ~/workstation
~/workstation/linux/setup-mise.sh
```

O script instala o mise se necessário, aponta `~/.config/mise` para a raiz do clone (symlink) e executa o bootstrap. Opções: `--check` (somente verificação), `--dry-run` (simulação), `--yes` (não interativo).

### WSL 2 (Ubuntu 26.04)

```bash
git clone <url-deste-repo> ~/workstation
~/workstation/wsl/install.sh
mise run wsl:check
```

O `install.sh` aponta `~/.config/mise` para a raiz do clone e roda `mise bootstrap`, que aplica os pacotes apt, os hooks do Git PPA e do shell (zsh/Starship/`wsl.conf`) e as ferramentas do `config.toml` único. O modelo `%UserProfile%\.wslconfig` e o guia de performance ficam em [`wsl/`](wsl/README.md). Os módulos de desktop em `linux/tasks/` detectam o WSL e não executam nada dentro da distro.

Nenhum nome de usuário do Windows fica hardcoded: o `zsh/.zshrc` detecta o binário do VS Code em `/mnt/c/Users/*` e aceita as variáveis `WINDOWS_USER` ou `WINDOWS_VSCODE_BIN` para instalações customizadas.

## Git hooks

O hook global [`git/hooks/commit-msg`](git/hooks/commit-msg) exige o trailer `Assisted-by: AGENT_NAME (MODEL_VERSION)` em commits (exceto merges ou quando há opt-out via `GIT_NO_ASSISTED_BY=1` / `# nokey assisted-by`), validado com `git interpret-trailers --parse`.

Ele é instalado automaticamente no bootstrap (desktop e WSL) e pode ser reaplicado isoladamente com:

```bash
mise run git:hooks
```

## VS Code

[`vscode/`](vscode/README.md) é a referência única para `settings.json`, `global-extensions.txt`, `settings-cursor.json` e os 5 perfis por linguagem em `vscode/profiles/`.

## Conferência

```bash
mise run check:all    # desktop ou WSL, conforme o ambiente
mise run wsl:check    # verificação específica do WSL
```
