# Bastion‑SaveManager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-16a34a?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0284c7?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0f766e?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-4f46e5?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-9333ea?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

**Bastion‑SaveManager** is a robust, cross‑platform utility designed to simplify the handling of saved game files for *Bastion* and its related titles. The tool offers a clean command‑line interface (CLI) as well as a lightweight graphical user interface (GUI) for users who prefer point‑and‑click interactions. By abstracting the underlying file system intricacies, Bastion‑SaveManager enables players to back up, restore, migrate, and synchronize their save data across multiple devices with confidence and minimal effort.

---

## Overview

Many gamers cherish the progress they have made in *Bastion* and its expansions, yet the default save locations are often scattered across hidden directories, user profile folders, or platform‑specific locations (Steam, GOG, Epic Games, console emulators, etc.). This fragmentation makes manual backup cumbersome and error‑prone. Bastion‑SaveManager resolves these challenges by:

* Detecting the active save locations for all supported platforms automatically.
* Providing a unified storage schema that can be exported to common archive formats (ZIP, 7z) or copied to cloud services.
* Allowing selective restoration of individual save slots, characters, or DLC content.
* Supporting scheduled automatic backups and versioning to protect against accidental corruption or overwrites.
* Offering a clear, extensible configuration system that can be tailored to unique user environments (custom install paths, network drives, portable USB sticks, etc.).

The project is written in **Python 3.11+**, leveraging the `click` library for the CLI, `PySide6` for the optional GUI, and `watchdog` for real‑time file monitoring. All dependencies are pure‑Python or widely available open‑source packages, ensuring that the tool remains lightweight and easy to install on Windows, macOS, and Linux.

---

## Key Features

- **Automatic Save Discovery**
 - Scans default directories for Steam, GOG, Epic, and native installations.
 - Detects portable installations and custom paths via a simple discovery algorithm.
- **Unified Backup & Restore**
 - One‑click creation of compressed archives containing all relevant save files.
 - Selective restoration of individual save slots, characters, or DLCs.
- **Versioned Backups**
 - Each backup is timestamped and stored in a configurable history folder.
 - Optional retention policy to prune old backups automatically.
- **Scheduled & Real‑Time Monitoring**
 - Cron‑style scheduling for periodic backups (daily, weekly, custom intervals).
 - Real‑time file system monitoring to trigger instant backups upon save file modification.
- **Cross‑Platform Compatibility**
 - Native support for Windows, macOS, and Linux distributions.
 - Handles case‑sensitive and case‑insensitive file systems transparently.
- **Command‑Line Interface (CLI)**
 - Intuitive sub‑commands (`list`, `backup`, `restore`, `schedule`, `config`) with comprehensive help output.
 - Scriptable output in JSON for integration with external automation tools.
- **Graphical User Interface (GUI)**
 - Minimalistic, responsive UI built with Qt (via PySide6).
 - Drag‑and‑drop support for importing/exporting backup archives.
- **Extensible Configuration**
 - YAML‑based configuration file (`config.yaml`) with clear documentation.
 - Environment variable overrides for CI/CD pipelines or containerized deployments.
- **Safety Mechanisms**
 - Integrity verification via SHA‑256 checksums.
 - Dry‑run mode to preview actions without modifying files.
- **Internationalization Ready**
 - All user‑visible strings are externalized, enabling easy translation.
- **Open‑Source License**
 - Distributed under the MIT License, encouraging community contributions and forkability.

---

## Configuration

Bastion‑SaveManager stores its configuration in a single YAML file located at:

- **Windows:** `%APPDATA%\BastionSaveManager\config.yaml`
- **macOS:** `~/Library/Application Support/BastionSaveManager/config.yaml`
- **Linux:** `~/.config/BastionSaveManager/config.yaml`

If the file does not exist, the program will generate a default configuration on first run. Below is an annotated example of the configuration schema:

```yaml
# ------------------------------------------------------------------
# Global options
# ------------------------------------------------------------------
general:
 # Enable or disable the GUI on start-up (CLI only if false)
 gui_enabled: true

 # Log level: DEBUG, INFO, WARNING, ERROR, CRITICAL
 log_level: INFO

 # Directory where all backups are stored
 backup_root: "~/.bastion_backups"

 # Number of most recent backups to retain (0 = keep all)
 retention_limit: 30

# ------------------------------------------------------------------
# Platform‑specific save locations (auto‑detected by default)
# ------------------------------------------------------------------
platforms:
 steam:
    enabled: true
    # Override default detection path if your Steam library is non‑standard
    library_path: "D:/Games/SteamLibrary"
 gog:
    enabled: true
 epic:
    enabled: false   # Disabled by default; enable if you own the Epic version
 portable:
    enabled: true
    # List of custom directories to scan for portable installations
    custom_paths:
      - "E:/Games/BastionPortable"

# ------------------------------------------------------------------
# Scheduler configuration (uses `cron`‑like syntax)
# ------------------------------------------------------------------
scheduler:
 enabled: true
 # Example: daily backup at 02:30 AM
 cron: "30 2 * * *"

# ------------------------------------------------------------------
# Integrity verification
# ------------------------------------------------------------------
integrity:
 # When true, each backup archive includes a SHA‑256 checksum file
 generate_checksum: true
 # Verify checksum before restore; abort on mismatch
 verify_before_restore: true

# ------------------------------------------------------------------
# GUI preferences (only relevant if gui_enabled is true)
# ------------------------------------------------------------------
gui:
 theme: "dark" # Options: light, dark, system
 language: "en-US" # Locale identifier
 window:
    width: 1024
    height: 768
    maximized: false

# ------------------------------------------------------------------
# Advanced: environment variable overrides
# ------------------------------------------------------------------
# You can set any of the above values via environment variables prefixed
# with BSM_ (e.g., BSM_GENERAL_LOG_LEVEL=DEBUG). This is useful for CI.
```

### Editing the Configuration

1. **Manual Edit** – Open `config.yaml` in your preferred text editor and modify the desired fields. Ensure proper indentation (YAML is whitespace‑sensitive).
2. **CLI Helper** – Run `bastion-save-manager config edit`. The command launches your default editor with the configuration file pre‑loaded.
3. **Environment Overrides** – For temporary changes, export environment variables before invoking the tool, e.g.:

   ```bash
 export BSM_GENERAL_LOG_LEVEL=DEBUG
 bastion-save-manager backup
   ```

After any change, the tool automatically reloads the configuration on the next command execution. If you edit the file while the GUI is running, click **File → Reload Configuration** to apply changes without restarting.

---
