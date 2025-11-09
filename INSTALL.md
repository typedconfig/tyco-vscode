# Tyco Language Support Extension

## Build and Install

To use this extension locally:

1. **Install dependencies**:
   ```bash
   cd tyco-vscode
   npm install -g @vscode/vsce
   ```

2. **Package the extension**:
   ```bash
   vsce package
   ```
   This creates a `.vsix` file.

3. **Install in VS Code**:
   ```bash
   code --install-extension tyco-language-0.1.0.vsix
   ```
   
   Or in VS Code:
   - Open Extensions view (Ctrl+Shift+X)
   - Click "..." menu
   - Select "Install from VSIX..."
   - Choose the `.vsix` file

4. **Reload VS Code**

Now `.tyco` files will have syntax highlighting!

## Testing

Open any `.tyco` file from the test suite to see syntax highlighting in action.

## Publishing to Marketplace

When ready to publish:

```bash
# Get a personal access token from https://dev.azure.com
vsce login typedconfig
vsce publish
```
