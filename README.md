# Blasphemous‑Achievement‑Tracker

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-b45309?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0f766e?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-2563eb?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-7c3aed?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-db2777?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
</div>

**Blasphemous‑Achievement‑Tracker** is a lightweight, cross‑platform utility that allows you to monitor, log and analyze your progress in the cult classic action‑platformer *Blasphemous*. Whether you’re a casual player looking to keep an eye on your in‑game collectibles, or a completionist aiming to perfect every achievement, this tool gives you a clear, data‑driven overview of your journey through the Infernal Cathedral and beyond.

The project is intentionally minimalistic: it does not modify the game, nor does it inject any code into the executable. Instead, it reads the official save‑game files located in the standard directory for each platform and extracts the relevant information using a robust, platform‑agnostic parser. This guarantees that your data remains safe and that the tool can be used on Windows, macOS, and Linux without any special permissions.

> **Important:** The tracker is fully compliant with the publisher’s terms of service. It is designed only to read publicly available data from your own save files, and does not interact with the game’s online services or alter any in‑game state.

---

## Overview

Blasphemous‑Achievement‑Tracker turns the often opaque progress metrics of *Blasphemous* into a clear, actionable set of statistics. It aggregates data from every save slot, every world, and every difficulty level, providing you with a single, unified view of:

- **Collected items** (coins, souls, sigils, etc.) and their distribution across worlds.
- **Completed boss fights** and the corresponding difficulty tiers.
- **Achievements earned** (including hidden ones that are revealed only after certain conditions are met).
- **Time‑based metrics** such as the total time spent per world, average run duration, and best completion times.

The tool offers a command‑line interface (CLI) for quick checks, as well as an optional web dashboard that visualizes your progress in real time. The dashboard can be launched locally and accessed via a browser, making it easy to share your progress with friends or to keep a record on a personal website.

Key benefits include:

- **No external dependencies** beyond the standard runtime libraries and a few lightweight Python packages.
- **Cross‑platform support** (Windows 10/11, macOS 12+, Ubuntu 20.04+).
- **Automatic detection** of the game’s data folder, with fallback to manual specification.
- **Modular architecture** that allows for future extensions (e.g., support for DLC content or integration with third‑party services).
- **Open source** under the MIT license, encouraging community contributions and transparency.

---

## Key Features

- **Comprehensive Data Extraction** – Reads all relevant data from the official save files, including hidden achievements, secret collectibles, and custom difficulty settings.
- **Multi‑Slot Support** – Handles up to 12 save slots per platform, giving you a full view of all your playthroughs.
- **World‑Level Analytics** – Breaks down progress by world, showing which areas you’ve fully explored, which bosses remain, and how many items are still hidden.
- **Time‑Tracking** – Calculates total playtime, average run duration, and best completion times for each world and difficulty level.
- **Achievement Dashboard** – Interactive web UI that visualizes progress with charts, tables, and tooltips.
- **Export & Import** – Allows you to export your progress as JSON or CSV, and import it back for backup or migration.
- **Custom Filters** – CLI options let you filter by difficulty, world, or specific achievement categories.
- **Extensible Plugin System** – Future‑proof design that permits additional modules (e.g., a “DLC Tracker” or “Community Leaderboard” plugin) without touching core logic.

---

## Configuration

### 1. Environment Variables

The tracker reads the following environment variables to customize its behavior:

| Variable | Purpose | Default | Example |
|----------|---------|---------|---------|
| `BLASPHEMUS_HOME` | Path to the directory containing the game’s data folder (e.g., `C:\Users\<User>\AppData\Local\Blasphemous`) | Auto‑detect | `export BLASPHEMUS_HOME="/Users/jane/.config/blasphemous"` |
| `TRACKER_LOG_LEVEL` | Logging verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`) | `INFO` | `export TRACKER_LOG_LEVEL="DEBUG"` |
| `TRACKER_DASHBOARD_PORT` | Port for the local web dashboard | `8080` | `export TRACKER_DASHBOARD_PORT="8000"` |

> **Tip:** On Windows, you can set environment variables via the System Properties > Environment Variables dialog or using PowerShell:
> `setx BLASPHEMUS_HOME "C:\Users\John\AppData\Local\Blasphemous"`.

### 2. Configuration File

Optionally, a YAML configuration file can be placed in the same directory as the executable or in your home directory (`~/.blasphemous_tracker.yml`). The file supports the following keys:

```yaml
data_directory: "/path/to/blasphemous/data"
dashboard:
 enabled: true
 port: 8080
logging:
 level: "INFO"
 file: "/var/log/blasphemous_tracker.log"
```

If a configuration file is present, it takes precedence over environment variables for the keys that overlap.

---

## Usage

### 1. Installation

The tracker is distributed as a Python package. You can install it with `pip`:

```bash
pip install blasphemous-achievement-tracker
```

If you prefer a local installation for development, clone the repository and run:

```bash
git clone https://github.com/yourusername/Blasphemous-Achievement-Tracker.git
cd Blasphemous-Achievement-Tracker
pip install -e .
```

### 2. Running the CLI

The CLI provides several commands. The most common usage patterns are:

```bash
# Show a summary of all progress
blasphemous-tracker summary

# List achievements for a specific slot
blasphemous-tracker achievements --slot 3

# Export data for backup
blasphemous-tracker export --output backup.json

# Import previously exported data
blasphemous-tracker import --file backup.json
```

#### Command Reference

| Command | Description | Example |
|---------|-------------|---------|
| `summary` | Prints a concise overview of progress across all worlds and slots. | `blasphemous-tracker summary --world 5` |
| `achievements` | Lists all achievements, optionally filtered by slot, world, or difficulty. | `blasphemous-tracker achievements --difficulty hard` |
| `worlds` | Provides detailed statistics for each world, including collectibles and time metrics. | `blasphemous-tracker worlds` |
| `export` | Serializes the entire dataset into JSON or CSV. | `blasphemous-tracker export --format csv` |
| `import` | Loads a previously exported file, merging or replacing existing data. | `blasphemous-tracker import --replace` |
| `dashboard` | Starts the local web dashboard. | `blasphemous-tracker dashboard` |
| `config` | Displays the current configuration. | `blasphemous-tracker config` |

All commands support the `--help` flag for detailed usage information.

### 3. Launching the Web Dashboard

The dashboard provides a graphical representation of your progress. To start it:

```bash
blasphemous-tracker dashboard
```

By default, the server listens on port `8080`. Open a browser and navigate to `http://localhost:8080` to view the dashboard. The UI includes:

- **Progress Bars** for each world and difficulty.
- **Pie Charts** showing item distribution.
- **Interactive Tables** listing achievements with status indicators.
- **Export Buttons** that allow you to download the current dataset in JSON or CSV format.

You can stop the dashboard at any time by pressing `Ctrl+C` in the terminal.

---
