# Setup WSL 2 — Ubuntu 26.04

Camada WSL do monorepo `workstation`. As versões e tarefas ficam no [`config.toml`](../config.toml) na raiz (único `config.toml` do projeto). O [`install.sh`](install.sh) instala o mise, aponta `~/.config/mise` para a raiz deste clone e roda `mise bootstrap`.

| Ferramenta | Origem | Versão |
| --- | --- | --- |
| Git | PPA [git-core](https://launchpad.net/~git-core/+archive/ubuntu/ppa) | estável atual do Ubuntu 26.04 (2.55 no momento) |
| Java | mise, Eclipse Temurin | 25 (LTS atual) |
| Go | mise | 1.27 |
| Node.js | mise | 24 (LTS) |
| Bun | mise | 1.4 |
| Python, uv, pnpm, Rust, Maven, Gradle, Spring Boot CLI | mise | ver [`config.toml`](../config.toml) |
| GitLab CLI (glab), ripgrep, fd, jq, bat, eza, delta, fzf, zoxide, gh, d2, tsuru | mise | latest |
| Starship, fastfetch | mise | latest |
| curl, unzip, build-essential, pkg-config | apt | latest |
| zsh, wget, zip, htop, tree, lsb-release | apt | latest |

O Git entra pelo apt, não pelo mise, para o `/usr/bin/git` já ser o atual mesmo fora de um shell com o mise ativo. No Ubuntu 26.04 amd64 o índice `amd64v3` desse PPA vem vazio; o script prende a fonte em `amd64`, senão o apt fica no Git do arquivo oficial.

## Uso

No Ubuntu 26.04, com sudo:

```bash
git clone <url-deste-repo> ~/workstation
~/workstation/wsl/install.sh
```

O script recusa continuar se `~/.config/mise` já existir e não for a raiz deste repositório. O bootstrap grava a ativação do mise em `~/.bashrc`, copia `zsh/.zshrc` e `zsh/.zprofile` para a home, copia `starship/starship.toml` para `~/.config/starship.toml` e troca o shell da conta para o zsh. Abra um terminal novo.

```bash
mise run wsl:check
```

Para aplicar de novo depois de um `git pull` (também recopia o zsh, o Starship e o `wsl.conf` dentro do WSL):

```bash
mise bootstrap --yes --update
```

`mise bootstrap packages upgrade` sobe os pacotes apt declarados. `mise upgrade` sobe as ferramentas do mise dentro do pedido de versão. Os módulos em [`linux/tasks/`](../linux/tasks) detectam o WSL e são ignorados ali.

## Versões

Os pedidos ficam no [`config.toml`](../config.toml) na raiz, compartilhado com o desktop Linux. O setup não instala Python pelo apt: o `uv` baixa o interpretador quando um projeto pedir (`.python-version` e `uv sync`), e o `config.toml` também declara `python = "3.14"` pelo mise para o desktop.

Um projeto pode pedir outro Go, Java, Node ou Bun com `mise.toml` ou com `.go-version` / `go.mod`, `.java-version`, `.nvmrc` / `.node-version` e `.bun-version`.

## WSL

Limites de RAM, CPU, rede e disco da VM ficam no Windows, em [`wsl/.wslconfig`](.wslconfig). O passo a passo está em [docs/wsl-performance.md](docs/wsl-performance.md).

Dentro do WSL, o bootstrap copia [`wsl/wsl.conf`](wsl.conf) para `/etc/wsl.conf`: systemd ligado, `appendWindowsPath=false` e hostname `dev-wsl`. Isso só passa a valer depois de `wsl.exe --shutdown` no PowerShell.

O zsh é o shell da conta. O [`zsh/.zshrc`](zsh/.zshrc) carrega o Zinit (autosuggestions, syntax highlighting, completions e fzf-tab), usa `compinit -u` (evita a pergunta sobre diretórios inseguros no WSL), ativa o mise, liga o fzf e o zoxide, troca `ls` por `eza` e `cat` por `bat`, e abre o prompt do Starship. Node e Bun não usam nvm: ficam no mise. O `zsh/.zprofile` lê o `~/.profile` no login, que também coloca `~/.local/bin` no `PATH`. O código fica em `~/dev`, no ext4 da distro.

O Git ganha, em `~/.gitconfig`, o pager `delta`, `core.autocrlf=false`, branch padrão `main`, `pull.rebase` e os aliases `st` e `lg`. Nome e e-mail ficam de fora: rode `git config --global user.name` e `user.email` na máquina. A chave SSH também é local (`ssh-keygen -t ed25519`); o `clip.exe` cola a pública no GitHub.

O `docker` da distro é o cliente que o Docker Desktop injeta. Com o Docker Desktop aberto no Windows: Settings → Resources → WSL Integration → ligue a distro Ubuntu → Apply & Restart. O alias `dc` é `docker compose`.

No Windows Terminal, o perfil padrão é a distro Ubuntu. O Starship usa ícones da [JetBrainsMono Nerd Font](https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.zip). No VS Code do Windows, a extensão WSL abre a pasta atual com `code .`. Como o `appendWindowsPath=false` tira o `PATH` do Windows, o `zsh/.zshrc` detecta automaticamente o usuário do Windows e acrescenta ao `PATH` só o `.../AppData/Local/Programs/Microsoft VS Code/bin`, no fim, para os binários Linux continuarem na frente. Para instalações em outro local, defina `WINDOWS_VSCODE_BIN` (ou `WINDOWS_USER`) no ambiente; não há nome de usuário hardcoded.

Se `git --version` mostrar o Git do Windows, o `PATH` do Windows está na frente de `/usr/bin`. O Git deste setup é o pacote Linux em `/usr/bin/git`.
