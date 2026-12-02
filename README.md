# Lethal Company BepInEx Pack & Shader Pack Save Editor

**Author:** granitedeanuncover3

**Domain:** gaming‑utilities

---

## Overview

A community‑driven, open‑source tool that lets you:

* Inspect and edit save files for **Lethal Company**.
* Manage BepInEx shader packs directly from a friendly graphical interface.

The project is built with extensibility in mind, making it easy to add new features or support additional mods.

---

## Features

| Category | Description |
|----------|-------------|
| **Save Editing** | Load, view, and modify player progress, inventory, and world state. |
| **Shader Pack Management** | Browse installed shader packs, enable/disable them, and reorder loading priority. |
| **BepInEx Integration** | Detects BepInEx installation automatically and works with any version. |
| **Cross‑Platform** | Runs on Windows and Linux (via .NET Core). |
| **Open Source** | Licensed under MIT, contributions are welcome. |
| **Live Preview** | See changes reflected instantly in the game after a restart. |

---

## Getting Started

1. **Download** the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.

3. Run `LethalCompanyEditor.exe`.

4. **Configure paths** (if needed):

 * **Save folder** – typically `C:\Users\<YourName>\AppData\LocalLow\LethalCompany\SaveData`.
 * **BepInEx folder** – the root directory of your BepInEx installation.

5. Use the tabs to switch between **Save Editor** and **Shader Pack Manager**.

---

## Usage Tips

* **Backup first** – always copy your original save file before making changes.
* Changes only take effect after restarting the game.
* To add a new shader pack, place its folder inside `BepInEx\plugins\shaderpacks` and refresh the manager.

---

## Contributing

Contributions are encouraged!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your‑feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the improvement.

Please follow the existing code style and include tests where applicable.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter bugs or have suggestions, please open an **Issue** on GitHub.

---

### Quick Links

- **[Download / Setup Page](https://rewfdf.github.io/SetupPage/)**
- **[GitHub Repository](https://github.com/yourusername/Lethal-Company-Bepinex-Pack-Shader-Pack-Save-Editor)** (replace with actual URL)

---

Enjoy customizing your Lethal Company experience!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```