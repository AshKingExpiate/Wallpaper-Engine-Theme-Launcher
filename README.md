# Wallpaper-Engine-Theme-Launcher

**Author:** AshKingExpiate

**Domain:** Gaming utilities – a companion tool for managing Wallpaper Engine themes related to games and desktop customization.

---

## Overview

Wallpaper-Engine-Theme-Launcher is an open‑source helper that streamlines the process of launching, switching, and organizing Wallpaper Engine themes that are tied to specific games or personal setups. It is designed for Windows users who want a quick, automated way to apply the right background when they start a game or change their desktop mood.

---

## Features

- **Game‑aware theme switching** – Detects when a supported game starts and automatically applies the matching Wallpaper Engine theme.
- **One‑click manual launch** – Browse your collection and activate any theme instantly from a simple UI.
- **Profile management** – Save groups of themes (e.g., “RPG Pack”, “Racing Pack”) and load them with a single click.
- **Configuration via JSON** – Easy to edit theme‑to‑game mappings without rebuilding the program.
- **Lightweight and fast** – Runs in the background with minimal resource impact.
- **Open‑source** – Contributions, bug reports, and feature requests are welcome.

---

## Installation

1. Download the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.
3. Run `WallpaperEngineThemeLauncher.exe`.

> **Note:** The program requires Wallpaper Engine to be installed and running.

---

## Quick Start

1. **Create a mapping file** – Place a `themes.json` file in the same directory as the executable. Example:

   ```json
 {
       "games": {
           "csgo.exe": "Counter‑Strike Theme",
           "eldenring.exe": "Elden Ring Theme"
       },
       "profiles": {
           "RPG Pack": ["Elden Ring Theme", "Skyrim Theme"],
           "Racing Pack": ["Forza Theme", "Need for Speed Theme"]
       }
 }
   ```

2. **Launch the application** – The tray icon will appear.
3. **Start a game** – The corresponding theme is applied automatically.
4. **Manual control** – Right‑click the tray icon to open the menu, select a theme or a profile.

---

## Contributing

Contributions are encouraged!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a Pull Request describing the improvement.

Please follow the existing code style and include tests for new functionality when possible.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have suggestions, please open an **Issue** on GitHub.

---

### Get Started

<a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Get%20Started-Now-brightgreen?style=for-the-badge" alt="Get Started"></a>

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```