# Stardew Valley Icon Theme

A Stardew Valley themed icon pack for VS Code!
Currently for common front-end web development file types.

![alt](/resources/Bar.png)
![alt](/resources/Overview.png)

## Installation

### From a VSIX file
1. Run the following to generate a VSIX file:
   ```
   vsce package
   ```
2. Install the generated file:
   ```
   code --install-extension stardew-valley-icon-theme-0.0.2.vsix
   ```
3. Open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`) and run `Preferences: File Icon Theme`
4. Select **Stardew Valley**

### From source (local folder)
1. Create a symlink to your VS Code extensions directory:
   ```
   ln -s /path/to/vscode-stardew-icon-theme ~/.vscode/extensions/stardew-valley-icon-theme
   ```
2. Reload VS Code (`Cmd+Shift+P` / `Ctrl+Shift+P` → `Developer: Reload Window`)
3. Open the Command Palette and run `Preferences: File Icon Theme`
4. Select **Stardew Valley**

## Resources

Forked from https://github.com/klyap/vscode-stardew-icon-theme

Icons from https://stardewvalleywiki.com/Stardew_Valley_Wiki
