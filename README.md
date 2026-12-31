<p align="center">
  <img src="img/app-logo.svg" alt="WinMac Dock" width="128">
</p>

<h1 align="center">
  <span>WinMac Menu</span>
</h1>

<p align="center">
  <span align="center">Windows application that shows a Windows context-like popup menu. It’s available in both Win32 and WinUI frameworks, adapts to your light/dark theme, allows to specify relative and absolute positioning, supports a dynamic Recent Items and Force Quit submenus, shell objects, folder submenus, power options menu, showing folder content in root menu, icons, sorting and many more!
  </span>
</p>

<p align="center">
  <a href="https://github.com/Asteski/WinMac-Menu/releases/download/v1.1.0/WinMac-Menu-1.1.0-x64-Setup.exe"><img alt="Download x64" src="https://img.shields.io/badge/Download-x64-0078D6?style=for-the-badge"></a>
  <a href="https://github.com/Asteski/WinMac-Menu/releases/download/v1.1.0/WinMac-Menu-1.1.0-arm64-Setup.exe"><img alt="Download ARM64" src="https://img.shields.io/badge/Download-ARM64-00A86B?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="Latest Release" src="https://img.shields.io/github/v/release/Asteski/WinMac-Menu">
  <img alt="Release Date" src="https://img.shields.io/github/release-date/Asteski/WinMac-Menu">
</p>
<p align="center">
  <img alt="Downloads (all releases)" src="https://img.shields.io/github/downloads/Asteski/WinMac-Menu/total">
  <img alt="Downloads (latest release)" src="https://img.shields.io/github/downloads/Asteski/WinMac-Menu/latest/total">
</p>

<h3 align="center">
  <span>Windows 11</span>
</h3>

<p align="center">
  <img alt="Windows 11" src="https://raw.githubusercontent.com/Asteski/WinMac-Menu/refs/heads/main/img/winmacmenu-demo-11.png">
</p>

<h3 align="center">
  <span>Windows 10</span>
</h3>

<p align="center">
  <img alt="Windows 10" src="https://raw.githubusercontent.com/Asteski/WinMac-Menu/refs/heads/main/img/winmacmenu-demo-10.png">
</p>

## Features

_[Discover the range of possible use cases.](https://github.com/Asteski/WinMac-Menu/wiki/Examples-of-use)_

- Win32 and WinUI3 menu renderer with configurable menu appearance
- Config-driven items with separators, folders as submenus, URIs, commands, power actions, and more
- Recent Items - dynamic submenu from *%AppData%\Microsoft\Windows\Recent Items* folder
- Recent Items grouping for folders and files
- Task Kill - dynamic submenu to forcibly end tasks
- This PC - dynamic submenu to list This PC content
- Home - dynamic submenu to show User Profile folder
- Light/Dark auto-adaptation - immersive dark hint on the invisible owner window
- Icons - per-item icons or glyphs, theme-aware overrides (light/dark), optional DefaultIcon + theme variants, and optional folder or files icon retrieval
- Placement controls (edges, center, or cursor, with offsets + ignore options), per‑monitor DPI aware
- Folder submenu behaviors: lazy population, max depth, name-only items, optional “Open <folder>” entry
- Inline folder expansion (inject a folder’s contents directly into the root menu) with optional clickable header
- Sorting of folder content by name, date, size and type
- Granular extension hiding (global + recent-only override)
- Settings GUI available for those, who do not want to modify INI file directly
- Enable activation of WinMac Menu using various Start button and Windows key triggers
- Win + X activation trigger
- Large-menu highlight frame styles: background, border, or both
- Optional file-type icons instead of thumbnails in generated submenus

## Installation

For detailed installation instructions and system requirements, visit the [installation docs](https://github.com/Asteski/WinMac-Menu/wiki/Installation).

But to get started quickly, choose one of the installation methods below:

<details>
<summary><strong>WinGet</strong></summary>
<br/>

Download WinMac Menu from [WinGet](https://github.com/microsoft/winget-cli#installing-the-client). Updating WinMac Menu via winget will respect the current WinMac Menu installation scope. To install WinMac Menu, run the following command from the command line / PowerShell:

- User scope installer (default)

```powershell
winget install Asteski.WinMacMenu -s winget
```

- Machine-wide scope installer

```powershell
winget install --scope machine Asteski.WinMacMenu -s winget
```
</details>

<details>
<summary><strong>Download an installer from GitHub</strong></summary>
<br/>

Go to the [WinMac Menu GitHub releases](https://github.com/Asteski/WinMac-Menu/releases), scroll down and select **Assets** to reveal the installation files, and choose the one that matches your architecture.

</details>

<details>
<summary><strong>Download a portable version from GitHub</strong></summary>
<br/>

Go to the [WinMac Menu GitHub releases](https://github.com/Asteski/WinMac-Menu/releases), scroll down and select **Assets** to reveal the archive .zip files, and choose the one that matches your architecture.

</details>

## Quick Start

Install the matching x64 or ARM64 package, or extract the complete portable ZIP.
Launch WinMacMenu.exe. A fresh configuration runs in the background and shows a tray icon; the menu does not open automatically on first launch.
Click the tray icon to show the menu. Right-click it and choose Settings to customize the app.
Select Apply to save while keeping Settings open, or Save & Close when finished.
The default controls also open the menu with a middle-click on the Start button. Windows-key and other Start-button triggers can be enabled in Settings.

**Custom config**

Create a shortcut of `WinMacMenu.exe`, and use `--config <path>` in shortcut's _target_ property to point at a custom INI (single instance per INI path applies).

Examples:

`C:\(...)\WinMac\Menu\WinMacMenu.exe --config custom.ini`

`C:\(...)\WinMac\Menu\WinMacMenu.exe --config "C:\Full\Path\custom.ini"`

Custom INI filenames displayed in the Settings window title. Multiple configuration can be run by the same executable at the same time.

## Sections
- *[General]* global behavior and style
- *[Placement]* positioning and monitor display rules
- *[Menu]* menu items Item1..ItemN
- *[Icons]* per-item icon mapping Icon1..IconN and optional DefaultIcon/DefaultIconLight/DefaultIconDark
- *[IconsLight]* theme-specific per-item icons for light theme (Icon1..IconN)
- *[IconsDark]* theme-specific per-item icons for dark theme (Icon1..IconN)
- *[Power]* include or disable specific power actions
- *[Sorting]* sort folder content
- *[Appearance]* enable and configure different frameworks
- *[Controls]* enable pre-defined triggers
- *[RecentItems]* item settings
- *[TaskKill]* item settings
- *[ThisPC]* item settings
- *[Home]* item settings
- *[Logging]*

You can find more details about each section in [Wiki](https://github.com/Asteski/WinMac-Menu/wiki) page.

## Security & Privacy
- No telemetry. The app does not collect personal data. Network access is only used when the user starts the update check.
- Registry usage: optional HKCU\Software\Microsoft\Windows\CurrentVersion\Run entry when you enable “Start on login” from the tray. It’s off by default and only changed when you toggle it. There is no service or scheduled task.
- Keyboard/mouse hooks: installed only while the popup menu is visible to allow outside‑click/escape dismissal; they are immediately removed when the menu closes.
- Recent cleanup: choosing “Clear Recent Items list” deletes shortcut (.lnk) files from your user Recent folder. It doesn’t touch actual documents or programs. There’s no confirmation.
- Filesystem: reads your config.ini and enumerates folders you explicitly reference in the menu.

## Notes
- WinMacMenu reads an INI. If missing, a default (config.ini) is created.
- Environment variables expand in labels, paths, params, and icon paths (e.g., %USERNAME%).
- Indices N in [Icons]/[IconsLight]/[IconsDark] map to ItemN in [Menu].
- Generated default INI contains no comments (to keep the file minimal). Comments are still supported by the parser if you add them manually: lines beginning with `;` or `#` are ignored.
- The Win32 renderer is built with standard Win32 APIs: user32, shell32, shlwapi, comctl32, uxtheme, dwmapi, powrprof, advapi32.
- The Win32 renderer uses legacy popup menus. The optional WinUI renderer provides a more modern Windows-style menu appearance.
- The root menu can use up to 50% of the monitor work area, while submenus can use up to 33%.
- You can also pin shortcuts to taskbar, or add to custom toolbar. Each shortcut can refer to different config.ini files with different ini file names.
- INI file used in current session will be highlighted in tooptip of tray icon, if file name is different than default (config.ini).
- You can reference either *.dll or *.exe file in [Icons] section as path or just a file name (if the file resides in directory defined in %PATH%)