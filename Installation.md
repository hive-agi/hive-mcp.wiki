# Installation Guide

Complete setup guide for hive-mcp on Linux/macOS.

## The short way

```bash
curl -fsSL https://hive-mcp.com/install.sh | sh
```

That installs the `hive` CLI, writes the setup skills into `~/.claude/skills`,
and registers the setup helper with Claude Code. Then start Claude Code and say
what you want:

> help me set up the hive-mcp harness locally, I have a key

> help me set up a FOSS build of the hive-mcp harness

The skills carry the whole procedure, so the assistant drives the rest. Add
`--setup` to the one-liner to run `hive setup` unattended in the same pass, or
run the three commands yourself:

```bash
hive detect     # what is already here
hive setup      # clone, prerequisites, vector store, register with Claude Code
hive doctor     # every check
```

Every file the installer downloads is checked against a signed `SHA256SUMS`
before it is made executable. [[Verifying-The-Install]] says what that covers,
what it does not, and how to verify the script itself against a second origin
before running it.

Everything below is the same path done by hand, and the reference for when a
step fails.

## Prerequisites

Install these before proceeding:

| Requirement | Version | Installation |
|-------------|---------|--------------|
| **Claude Code CLI** | Latest | [claude.ai/download](https://claude.ai/download) |
| **Java** | 21 | `sudo apt install openjdk-21-jdk` (CI and the container image both run 21) |
| **Clojure CLI** | 1.12+ | [clojure.org/guides/install_clojure](https://clojure.org/guides/install_clojure) |
| **Docker** | 20+ | [docs.docker.com/get-docker](https://docs.docker.com/get-docker/) |
| **Git** | 2.0+ | `sudo apt install git` |

Optional, each degrading to a dormant feature rather than a failed boot:

| Optional | For |
|----------|-----|
| **Emacs** 28.1+ | the Emacs vessel, the swarm vterm UI, buffer integration |
| **tmux** + Python 3 + libtmux | the headless vessel |
| **Ollama** | local embeddings, so memory search is semantic |
| **Babashka** 1.3+ | bb-mcp, the lightweight proxy |

### Quick Install (Ubuntu/Debian)

```bash
# Java
sudo apt install openjdk-21-jdk

# Clojure CLI
curl -L -O https://github.com/clojure/brew-install/releases/latest/download/linux-install.sh
chmod +x linux-install.sh
sudo ./linux-install.sh

# Babashka
bash < <(curl -s https://raw.githubusercontent.com/babashka/babashka/master/install)

# Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# Log out and back in for group change
```

### Quick Install (macOS)

```bash
brew install openjdk@21 clojure/tools/clojure borkdude/brew/babashka
brew install --cask docker
```

## Step 1: Clone Repositories

### Option A: Automated Setup (Recommended)

```bash
curl -fsSL https://hive-mcp.com/install.sh | sh
hive setup
```

The CLI handles cloning, dependency download, and MCP registration. It is
idempotent: a step whose check already passes is skipped, and a failing step
rolls back what it did.

With a Go toolchain you can build it instead:

```bash
go install github.com/hive-agi/hive-mcp-cli/cmd/hive@latest
hive guide --install     # the setup skills, which the one-liner writes for you
```

### Option B: Manual Setup

```bash
# Choose your installation directory
cd ~/projects  # or wherever you prefer

# Clone hive-mcp (no submodules needed!)
git clone https://github.com/hive-agi/hive-mcp.git

# Clone bb-mcp (lightweight MCP proxy)
git clone https://github.com/hive-agi/bb-mcp.git
```

**Note:** All dependencies are fetched automatically via git deps - no submodules required.

## Step 2: Set Environment Variables

Add these to your shell config (`~/.bashrc` or `~/.zshrc`):

```bash
# Required: Paths to repositories (adjust to your clone locations)
export HIVE_MCP_DIR="$HOME/projects/hive-mcp"
export BB_MCP_DIR="$HOME/projects/bb-mcp"

# Optional: OpenRouter API key for LLM delegation
export OPENROUTER_API_KEY="sk-or-v1-..."

# Optional: Custom ports (defaults shown)
export BB_MCP_NREPL_PORT=7910
```

Reload your shell:
```bash
source ~/.bashrc  # or ~/.zshrc
```

**Important:** All commands in this wiki use `$HIVE_MCP_DIR` and `$BB_MCP_DIR`. Set these before proceeding.

## Step 3: Download Dependencies

```bash
cd $HIVE_MCP_DIR

# Download Clojure dependencies (may take 1-2 minutes first time)
clojure -P

# Verify it works
clojure -M:dev -e "(println :ok)"
# Should print: :ok
```

## Step 4: Configure Emacs

See [[Emacs-Configuration]] for detailed setup.

**Quick start for Doom Emacs:**

Add to `~/.doom.d/packages.el`:
```elisp
(package! claude-code-ide
  :recipe (:host github :repo "BuddhiLW/claude-code-ide.el"))
;; NOTE: Fork required for hive-mcp swarm integration.
;; Adds --system-prompt file support for preset injection.
(package! web-server)
```

> **Why a fork?** The swarm needs to inject custom system prompts when spawning lings.
> The fork adds a `system-prompt-file` parameter to `claude-code-ide--build-claude-command`
> that allows passing preset content via `--system-prompt $(cat file)`.
> See [fork](https://github.com/BuddhiLW/claude-code-ide.el) vs [upstream](https://github.com/manzaltu/claude-code-ide.el).

Then run:
```bash
doom sync
```

## Step 5: Start Infrastructure

See [[Infrastructure-Setup]] for details. Quick version:

```bash
cd $HIVE_MCP_DIR

# Start Chroma (vector database) and observability stack
docker compose up -d chroma

# Install Ollama and pull embedding model
curl -fsSL https://ollama.com/install.sh | sh
ollama pull nomic-embed-text:latest

# Verify
curl http://localhost:8000/api/v1/heartbeat
ollama list | grep nomic
```

## Step 6: Start Emacs Daemon

```bash
# Start Emacs in daemon mode
emacs --daemon

# Verify it's running
emacsclient -e '(emacs-version)'
# Should print your Emacs version
```

## Step 7: Register with Claude Code

```bash
# Register hive-mcp as "emacs" MCP server
claude mcp add emacs --scope user -- \
  $HIVE_MCP_DIR/start-bb-mcp.sh

# Verify registration
claude mcp list
# Should show: emacs (172 tools)
```

## Step 8: Verify Installation

```bash
# Start Claude Code
claude

# Test the connection
> Check if Emacs is available using emacs_status
```

Expected response:
```clojure
{:emacs-available true
 :server-running true
 :emacs-pid 12345
 :server-socket "/run/user/1000/emacs/server"}
```

## Next Steps

- [[Infrastructure-Setup]] - Configure Docker services, Ollama, OpenRouter
- [[Emacs-Configuration]] - Detailed Emacs module configuration
- [[Troubleshooting]] - Common issues and solutions

## Uninstallation

```bash
# Remove MCP registration
claude mcp remove emacs --scope user

# Stop Docker services
cd $HIVE_MCP_DIR
docker compose down -v

# Remove repositories (optional)
rm -rf $HIVE_MCP_DIR $BB_MCP_DIR
```
