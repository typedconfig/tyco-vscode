# Tyco Language Support for VS Code

Syntax highlighting and language support for [Tyco](https://typedconfig.com) configuration files.

## Features

- **Syntax Highlighting** for all Tyco language features:
  - Type annotations (str, int, float, bool, datetime, etc.)
  - Struct definitions with primary keys
  - References (`@variable`, `Struct(key)`)
  - Template variables (`{var}`)
  - Arrays, nested structures
  - Comments
  - Number formats (hex, octal, binary, scientific)
  
- **Code Snippets** for common patterns:
  - Type annotations
  - Struct definitions
  - References and templates
  
- **Auto-completion** for:
  - Type names
  - Keywords
  - Common patterns

- **Bracket Matching** and **Auto-closing**

## Installation

### From VS Code Marketplace
1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X / Cmd+Shift+X)
3. Search for "Tyco Language Support"
4. Click Install

### Manual Installation
1. Clone this repository
2. Copy to your VS Code extensions folder:
   - **Windows**: `%USERPROFILE%\.vscode\extensions\`
   - **macOS**: `~/.vscode/extensions/`
   - **Linux**: `~/.vscode/extensions/`
3. Reload VS Code

### From Source
```bash
cd tyco-vscode
npm install
vsce package
code --install-extension tyco-language-0.1.0.vsix
```

## Usage

The extension automatically activates for `.tyco` files. Start typing and you'll get:

- Syntax highlighting for all Tyco elements
- IntelliSense with code snippets
- Proper indentation and formatting

### Example Snippets

Type these prefixes and press Tab:

- `tyco:struct` - Create a struct definition
- `tyco:type` - Add a type annotation
- `tyco:ref` - Add a reference
- `str`, `int`, `float`, `bool` - Quick type annotations

## Tyco Language

Tyco is a modern, type-safe configuration language. Example:

```tyco
# Global configuration
str environment: production
bool debug: false
int timeout: 30

# Define a struct
Server:
 *str name:           # Primary key
  str host:
  int port:
  bool ssl:
  - web1, localhost, 8080, true
  - web2, localhost, 8081, true

# References
Server main_server: Server(web1)
```

Learn more at [typedconfig.com](https://typedconfig.com)

## Development

### Building
```bash
npm install
npm run compile
```

### Testing
```bash
npm test
```

### Publishing
```bash
vsce package
vsce publish
```

## Contributing

Contributions welcome! Please submit issues and PRs to:
https://github.com/typedconfig/tyco-vscode

## License

MIT License - see LICENSE file for details

## Links

- [Tyco Documentation](https://typedconfig.com)
- [GitHub Organization](https://github.com/typedconfig)
- [Python Implementation](https://github.com/typedconfig/tyco-python)
- [JavaScript Implementation](https://github.com/typedconfig/tyco-javascript)
- [Rust Implementation](https://github.com/typedconfig/tyco-rust)
