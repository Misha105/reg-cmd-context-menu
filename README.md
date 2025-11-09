# CMD Context Menu for Windows 10/11

Adds "Run CMD here" and "Run CMD here as Admin" options to Windows right-click context menu.

## Features
- 🚀 Run CMD in current directory
- ⚡ Run CMD as Administrator  
- 🎯 Works in any folder and desktop
- 🔧 Simple one-click installation

## Installation
1. Download latest release from [Releases](#) section
2. Right-click `reg-cmd.reg` and select "Merge"
3. Confirm the security prompt

## Usage
Right-click on any folder background or desktop to access:
- **Run CMD here** - Opens Command Prompt in current directory
- **Run CMD here as Admin** - Opens elevated Command Prompt (requires UAC confirmation)

## Uninstall
Run `uninstall.reg` to remove context menu entries.

## Manual Installation
```registry
Windows Registry Editor Version 5.00

[HKEY_CLASSES_ROOT\Directory\Background\shell\OpenCmdHere]
@="Run CMD here"
"Icon"="cmd.exe"
"Position"="Bottom"

[HKEY_CLASSES_ROOT\Directory\Background\shell\OpenCmdHere\command]
@="cmd.exe /s /k pushd \"%V\""

[HKEY_CLASSES_ROOT\Directory\Background\shell\OpenCmdHereAdmin]
@="Run CMD here as Admin"
"Icon"="cmd.exe"
"Position"="Bottom"

[HKEY_CLASSES_ROOT\Directory\Background\shell\OpenCmdHereAdmin\command]
@="powershell -Command \"Start-Process cmd -ArgumentList '/s,/k,pushd,%V' -Verb RunAs\""
