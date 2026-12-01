# Mud-Runner-Video-Fix-Overlay

**Author:** hydraibisdesign

**Category:** Games – Trainers & Mods

---

## Overview

Mud‑Runner‑Video‑Fix‑Overlay is an open‑source companion for the off‑road simulation *Mud Runner*. It restores missing video elements that can appear during gameplay, delivering a smoother visual experience without altering the original game files.

---

## Features

- **Restores lost video layers** – Re‑adds background and foreground video components that may disappear in certain scenes.
- **Lightweight overlay** – Runs alongside the game with minimal impact on performance.
- **Configurable** – Adjust overlay opacity, position, and activation hotkeys to suit your play style.
- **Cross‑platform** – Works on Windows installations of Mud Runner.
- **Open source** – Fully transparent code, easy to audit and contribute to.

---

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive into the Mud Runner installation folder (where `MudRunner.exe` resides).

3. Run `MudRunnerVideoFixOverlay.exe` before launching the game, or enable the auto‑start option in the settings panel.

---

## Usage

- **Starting the overlay**
 Launch the executable; a small control panel will appear in the corner of the screen.

- **Hotkeys**
 - `F9` – Toggle overlay visibility.
 - `Ctrl + ↑/↓` – Increase / decrease opacity.

- **Configuration**
 Edit `config.ini` (generated on first run) to change default opacity, position, and hotkey bindings.

- **Stopping**
 Close the control panel window or press the toggle hotkey again.

---

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the improvements.

Please follow the existing code style and include tests where applicable.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have suggestions, please open an [issue](https://github.com/hydraibisdesign/Mud-Runner-Video-Fix-Overlay/issues) on GitHub.

Happy off‑road adventures!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```