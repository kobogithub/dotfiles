# Brewfile — paquetes de Homebrew para macOS (fuente de verdad).
# Lo consume `brew bundle` desde install.sh. Instalacion/actualizacion manual:
#   brew bundle --file="$HOME/.dotfiles/Brewfile"
# Equivale a SYSTEM_PACKAGES en Arch. Se omiten los que vienen con el sistema
# o con node/python: base-devel, python-pip, python-virtualenv, npm,
# zip, unzip.

# --- Taps de terceros ---
# Homebrew pide confirmar los taps que no son oficiales. En una maquina nueva,
# antes del `brew bundle`, correr:
#   brew trust --formula FelixKratz/formulae/sketchybar
tap "FelixKratz/formulae"

# --- CLI (formulae) ---
brew "neovim"
brew "tmux"
brew "gh"             # github-cli
brew "zsh"
brew "lsd"
brew "starship"
brew "atuin"
brew "stow"
# kubectl queda opcional: hoy no hay cluster en uso y Docker Desktop ya deja uno
# en ~/.docker/bin. Descomentar cuando vuelva a hacer falta uno propio.
# brew "kubectl"
brew "k9s"
brew "docker-compose"
brew "python"
brew "node"           # nodejs (incluye npm)
brew "yarn"
brew "git"
brew "curl"
brew "wget"
brew "jq"
brew "fzf"            # usado por claude-sessions (ccs)
brew "tree"
brew "htop"

# --- Secretos ---
# zsh/.env llama a `pass show` en CADA arranque de shell para poblar las API
# keys de los MCP. Sin esto, una maquina nueva abre cada terminal con errores y
# las variables vacias. pinentry-mac es lo que hace que gpg pida el passphrase
# en una ventana de macOS en vez de fallar sin TTY.
brew "pass"
brew "pinentry-mac"
# 1Password convive con pass: las referencias estan en zsh/.env.op y se cargan
# a demanda con `ops <comando>`, no en cada shell.
cask "1password"           # app; op se desbloquea a traves de ella
cask "1password-cli"       # op
brew "ykman"               # administrar la YubiKey (PIN, firmware)
# El ssh de macOS no trae soporte FIDO2 completo; este hace falta para claves
# ed25519-sk en la YubiKey. Queda antes que /usr/bin en el PATH, asi que pasa a
# ser el ssh que usa git. Las opciones de Keychain (--apple-use-keychain) son
# solo de Apple: para eso, /usr/bin/ssh-add.
brew "openssh"

# --- CLI modernas (mejoras de experiencia) ---
brew "ripgrep"       # rg: grep rapidísimo
brew "zoxide"        # cd inteligente (init en .zshrc)
brew "lazygit"       # TUI de git
brew "fd"            # find moderno; potencia fzf/rg
brew "bat"           # cat con syntax highlight
brew "git-delta"     # diffs de git hermosos (pager en .gitconfig)
brew "yq"            # jq para YAML (k8s/dbt/compose)
brew "lazydocker"    # TUI de docker (en Arch: AUR, no en SYSTEM_PACKAGES)
brew "btop"          # monitor de sistema (mejor que htop)
brew "tealdeer"      # tldr: ejemplos de comandos
brew "dust"          # du visual
brew "duf"           # df visual

# --- Nubes y redes ---
brew "awscli"
brew "azure-cli"
brew "cloudflared"
brew "wireguard-tools"

# --- Dev y agentes ---
brew "uv"                  # instalador/resolver de Python, reemplazo de pip-tools
brew "supabase"            # CLI de Supabase (arrastra node)
brew "railway"             # CLI de Railway
brew "playwright-mcp"      # servidor MCP de Playwright (arrastra node)
# Arrastra el pyenv de Homebrew como dependencia: en macOS ese es EL pyenv, y
# ~/.pyenv queda solo como PYENV_ROOT (shims + versions). Por eso el
# post-install de install.sh chequea el comando `pyenv` y no ese directorio —
# si no, se instalaria un segundo pyenv por pyenv.run que ademas ganaria el
# PATH. En Arch no hay pyenv por pacman y el que vale es el de pyenv.run.
brew "pyenv-virtualenv"

# --- Dependencias de plugins de herdr ---
# bun: lo necesita el plugin collie (la UI del celular) para buildear su bridge.
# Ninguno de los dos se usa a mano; estan declarados para que una maquina nueva
# pueda instalar los plugins sin averiguar sus dependencias.
brew "bun"

# --- Terminal y multiplexor de agentes ---
# Los dos tienen paquete stow en DOTFILE_PACKAGES (ghostty/, herdr/): si no se
# declaran aca, una maquina nueva termina con la config de un programa que no
# esta instalado.
brew "herdr"               # workspace de terminal para agentes; config en herdr/

# --- Gestor de archivos en terminal (reemplazo de Finder) ---
brew "yazi"                # TUI de archivos; config en el paquete stow yazi/
brew "poppler"             # yazi: preview de PDF
brew "ffmpegthumbnailer"   # yazi: miniaturas de video
brew "sevenzip"            # yazi: preview/extraccion de comprimidos
brew "imagemagick"         # yazi: preview de HEIC/AVIF/SVG
brew "tdf"                 # visor de PDF en la terminal (yazi abre PDFs con esto)

# --- Fonts (casks) ---
cask "font-iosevka-nerd-font"   # usada por ghostty (Iosevka Nerd Font Mono)

# --- GUI (casks) ---
# El cask se llamaba "docker"; Homebrew lo renombro a "docker-desktop" y el
# nombre viejo hoy sigue andando solo como alias.
cask "docker-desktop"       # Docker Desktop
cask "ghostty"              # terminal; config en el paquete stow ghostty/
cask "gcloud-cli"           # ex google-cloud-sdk; hoy es cask, no formula
# El cask instala un .pkg y pide sudo, asi que en una maquina nueva este no se
# instala solo: hay que correr `brew install --cask tailscale-app` a mano.
cask "tailscale-app"        # tailnet; por ahi entra collie desde el celular
cask "aerospace"            # tiling window manager (config: ~/.aerospace.toml)

# --- Barra de estado (macOS) ---
brew "FelixKratz/formulae/sketchybar"   # barra custom, acompaña a aerospace
