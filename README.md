# VSCode Stardew Icon Theme

A Stardew Valley themed product icon pack!
Currently for common front-end web development file types

<img width="165" alt="Screen Shot 2020-08-31 at 8 26 01 PM" src="https://user-images.githubusercontent.com/7905522/91792254-f5063500-ebc9-11ea-9baa-560540a92613.png">

### Autumn mode:

<img width="209" alt="Screen Shot 2020-10-02 at 6 08 57 PM" src="https://user-images.githubusercontent.com/7905522/94979891-6e9b8680-04da-11eb-8bd6-5ff0a63ad09f.png">

### Winter mode:

<img width="233" alt="Screen Shot 2020-10-27 at 9 45 19 PM" src="https://user-images.githubusercontent.com/7905522/97392155-5121c880-189e-11eb-86de-7c1886be767e.png">


### Download at https://marketplace.visualstudio.com/items?itemName=klyap.vscode-stardew-icon-theme
<img width="739" alt="Screen Shot 2020-10-02 at 4 14 12 PM" src="https://user-images.githubusercontent.com/7905522/94976903-52dcb400-04cb-11eb-8d84-04c2094ea725.png">

## Installation

### From the VS Code Marketplace
1. Open VS Code
2. Go to the Extensions view (`Cmd+Shift+X` / `Ctrl+Shift+X`)
3. Search for "Stardew Icon Theme"
4. Click **Install**
5. Open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`) and run `Preferences: File Icon Theme`
6. Select **Stardew Icon Theme**, **Stardew Icon Theme - Autumn**, or **Stardew Icon Theme - Winter**

### From a VSIX file
1. Run the following to generate a VSIX file:
   ```
   vsce package
   ```
2. Install the generated file:
   ```
   code --install-extension vscode-stardew-icon-theme-0.0.7.vsix
   ```
3. Open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`) and run `Preferences: File Icon Theme`
4. Select your preferred Stardew theme

### From source (local folder)
1. Create a symlink to your VS Code extensions directory:
   ```
   ln -s /path/to/vscode-stardew-icon-theme ~/.vscode/extensions/vscode-stardew-icon-theme
   ```
2. Reload VS Code (`Cmd+Shift+P` / `Ctrl+Shift+P` → `Developer: Reload Window`)
3. Open the Command Palette and run `Preferences: File Icon Theme`
4. Select your preferred Stardew theme

## Development

This extension uses image files directly from the `icons` folder in `icons.json`.

Open this repo in VSCode and hit F5 to test it out.

You will need to run to develop:
```yarn install```
```yarn install -g vsce```

### To publish a new version to the VS Code Extension Marketplace
Update the version number in package.json and run:
```vsce publish```

### To package for sharing with others
Run this command to generate a VSIX file:
 ```vsce package```
To load this VSIX extension into your VS Code IDE, replacing the file name with the generated one:
```code --install-extension vscode-stardew-icon-theme-0.0.3.vsix```

## Resources

Forked from https://github.com/klyap/vscode-stardew-icon-theme

Icons from https://stardewvalleywiki.com/Stardew_Valley_Wiki


