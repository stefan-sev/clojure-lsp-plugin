# clojure-lsp

Clojure/ClojureScript language server for Claude Code, providing code intelligence, refactoring, and linting.

## Supported Extensions
`.clj`, `.cljs`, `.cljc`, `.edn`

## Installation

### Prerequisites
You must install clojure-lsp before using this plugin.

### macOS

#### Homebrew (Recommended)
```bash
brew install clojure-lsp/brew/clojure-lsp-native
```

If you have an older version installed:
```bash
brew remove clojure-lsp
brew install clojure-lsp/brew/clojure-lsp-native
```

#### MacPorts
```bash
sudo port install clojure-lsp
```

### Linux

#### Installation Script
```bash
curl -O https://raw.githubusercontent.com/clojure-lsp/clojure-lsp/master/install
chmod a+x install
sudo ./install
```

#### Arch Linux (AUR)
```bash
yay -S clojure-lsp-bin
# or
paru -S clojure-lsp-bin
```

### Manual Installation (macOS & Linux)

Download the latest native binary for your platform from the [releases page](https://github.com/clojure-lsp/clojure-lsp/releases):

1. Download `clojure-lsp-native-<os>-<arch>.zip` for your system
2. Unzip the archive
3. Move the `clojure-lsp` binary to a directory in your PATH (e.g., `/usr/local/bin`)
4. Make it executable: `chmod +x /usr/local/bin/clojure-lsp`

### Verify Installation

After installation, verify that clojure-lsp is available:

```bash
which clojure-lsp
clojure-lsp --version
```

## Features

- Code completion
- Go to definition
- Find references
- Diagnostics (linting)
- Code actions (refactoring)
- Hover documentation
- Symbol search
- And much more!

## More Information
- [clojure-lsp Documentation](https://clojure-lsp.io/)
- [Installation Guide](https://clojure-lsp.io/installation/)
- [GitHub Repository](https://github.com/clojure-lsp/clojure-lsp)
- [Configuration Options](https://clojure-lsp.io/settings/)
