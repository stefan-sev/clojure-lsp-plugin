# Clojure LSP Plugin for Claude Code

A Claude Code marketplace plugin that integrates clojure-lsp for enhanced Clojure and ClojureScript development.

## Overview

This plugin provides Language Server Protocol (LSP) support for Clojure development in Claude Code, offering:

- Intelligent code completion
- Go to definition and find references
- Real-time diagnostics and linting
- Code actions and refactoring
- Hover documentation
- Symbol search across your project

## Installation

### 1. Install clojure-lsp

**This plugin requires clojure-lsp to be installed on your system first.**

#### macOS (Homebrew - Recommended)
```bash
brew install clojure-lsp/brew/clojure-lsp-native
```

#### Linux (Installation Script)
```bash
curl -O https://raw.githubusercontent.com/clojure-lsp/clojure-lsp/master/install
chmod a+x install
sudo ./install
```

For other installation methods, see the [full installation guide](./plugins/clojure-lsp/README.md).

### 2. Install the Plugin

In Claude Code, run:

```
/plugin marketplace add stefan-sev/clojure-lsp-plugin
```

Then install the plugin:

```
/plugin install clojure-lsp@clojure-lsp-plugin
```

Or browse and install via the plugin discovery interface:
```
/plugin
```
Then navigate to **Discover** and search for "clojure-lsp".

## Supported File Types

- `.clj` - Clojure
- `.cljs` - ClojureScript
- `.cljc` - Clojure/ClojureScript (cross-platform)
- `.edn` - Extensible Data Notation

## Verification

After installation, open any Clojure file in Claude Code. You should see LSP features like:
- Hover over symbols for documentation
- Go to definition with proper navigation
- Code completion suggestions
- Inline diagnostics for errors

## Troubleshooting

### Plugin installed but not working

1. Verify clojure-lsp is in your PATH:
   ```bash
   which clojure-lsp
   clojure-lsp --version
   ```

2. Check Claude Code logs for LSP errors

3. Ensure your Clojure project has proper configuration (project.clj, deps.edn, etc.)

### Installation issues

See the [clojure-lsp installation guide](https://clojure-lsp.io/installation/) for platform-specific troubleshooting.

## Contributing

Issues and pull requests are welcome! Please check the [issues page](https://github.com/stefan-sev/clojure-lsp-plugin/issues) before submitting.

## License

MIT License - see [LICENSE](./LICENSE) file for details.

## Resources

- [clojure-lsp Documentation](https://clojure-lsp.io/)
- [Claude Code Plugin Documentation](https://code.claude.com/docs/en/plugins)
- [Language Server Protocol](https://microsoft.github.io/language-server-protocol/)

## Credits

This plugin integrates [clojure-lsp](https://github.com/clojure-lsp/clojure-lsp), developed and maintained by the Clojure LSP team.
