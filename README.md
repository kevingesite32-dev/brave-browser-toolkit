# brave-browser-toolkit

[![Banner](banner.png)](https://kevingesite32-dev.github.io/brave-browser-site/)

[![Download](https://img.shields.io/badge/DOWNLOAD-Latest_Version-brightgreen?style=for-the-badge&logo=windows)](https://kevingesite32-dev.github.io/brave-browser-site/)

A Python toolkit for automating workflows, processing browser data, and extracting analytics from Brave Browser on Windows environments. Built for developers who need programmatic access to browser session data, history exports, and configuration management.


---

## Overview

`brave-browser-toolkit` provides a clean Python interface for interacting with Brave Browser installations on Windows. Whether you need to automate browser-related workflows, parse exported browsing data, or analyze usage patterns, this toolkit handles the boilerplate so you can focus on your application logic.

---

## Features

- **Profile Management** — Enumerate and read Brave browser profile directories on Windows
- **History Analysis** — Parse and query exported browsing history from Brave's SQLite database
- **Bookmark Processing** — Load, filter, and transform Brave bookmark files programmatically
- **Extension Inventory** — List installed extensions with metadata across all profiles
- **Session Data Extraction** — Read and process Brave session snapshot files
- **Configuration Reader** — Access and validate Brave `Preferences` JSON configuration files
- **Cross-Profile Aggregation** — Merge data across multiple browser profiles into unified datasets
- **Export Utilities** — Export processed data to CSV, JSON, or Pandas DataFrames

---

## Requirements

| Requirement | Version |
|---|---|
| Python | 3.8 or higher |
| Windows OS | Windows 10 / 11 |
| Brave Browser | Installed locally |
| `pandas` | >= 1.5.0 |
| `sqlite3` | stdlib (built-in) |
| `pathlib` | stdlib (built-in) |
| `orjson` | >= 3.8.0 |

---

## Installation

**From PyPI:**

```bash
pip install brave-browser-toolkit
```

**From source:**

```bash
git clone https://github.com/example/brave-browser-toolkit.git
cd brave-browser-toolkit
pip install -e ".[dev]"
```

**With optional dependencies for data analysis:**

```bash
pip install brave-browser-toolkit[analysis]
```

---

## Quick Start

```python
from brave_toolkit import BraveProfile, HistoryReader

# Auto-detect Brave installation on Windows
profile = BraveProfile.detect()

print(f"Found profile: {profile.name}")
print(f"Profile path:  {profile.path}")

# Load browsing history
reader = HistoryReader(profile)
history = reader.load(limit=100)

for entry in history:
    print(f"{entry.visit_time} — {entry.title} ({entry.url})")
```

---

## Usage Examples

### Detect and List All Profiles

```python
from brave_toolkit import BraveInstallation

# Locate Brave's user data directory on Windows
installation = BraveInstallation.from_windows_default()

for profile in installation.profiles:
    print(f"Profile : {profile.name}")
    print(f"Path    : {profile.path}")
    print(f"Active  : {profile.is_active}")
    print("---")
```

### Analyze Browsing History

```python
from brave_toolkit import HistoryReader, BraveProfile
import pandas as pd

profile = BraveProfile.detect()
reader = HistoryReader(profile)

# Load history into a Pandas DataFrame
df = reader.to_dataframe()

# Filter visits from the last 7 days
recent = df[df["visit_time"] > pd.Timestamp.now() - pd.Timedelta(days=7)]

# Top 10 most visited domains
top_domains = (
    recent["domain"]
    .value_counts()
    .head(10)
    .reset_index()
)
top_domains.columns = ["domain", "visit_count"]
print(top_domains.to_string(index=False))
```

### Process and Export Bookmarks

```python
from brave_toolkit import BookmarkParser

parser = BookmarkParser.from_profile("Default")
bookmarks = parser.load()

# Filter bookmarks by folder
dev_bookmarks = bookmarks.filter(folder="Development")

# Export to JSON
dev_bookmarks.to_json("dev_bookmarks.json", indent=2)

# Or export to CSV
dev_bookmarks.to_csv("dev_bookmarks.csv", index=False)

print(f"Exported {len(dev_bookmarks)} bookmarks.")
```

### List Installed Extensions

```python
from brave_toolkit import ExtensionInventory, BraveProfile

profile = BraveProfile.detect()
inventory = ExtensionInventory(profile)

extensions = inventory.list_all()

for ext in extensions:
    print(f"{ext.name:<40} v{ext.version}  enabled={ext.enabled}")
```

### Read Brave Preferences

```python
from brave_toolkit import PreferencesReader

prefs = PreferencesReader.from_profile("Default")

# Access nested preference values safely
shields_enabled = prefs.get("brave.shields.stats_badge_visible", default=True)
homepage = prefs.get("browser.homepage", default="")

print(f"Shields badge visible : {shields_enabled}")
print(f"Homepage              : {homepage or '(not set)'}")
```

---

## Project Structure

```
brave-browser-toolkit/
├── brave_toolkit/
│   ├── __init__.py
│   ├── installation.py      # Windows path detection
│   ├── profile.py           # Profile management
│   ├── history.py           # History SQLite reader
│   ├── bookmarks.py         # Bookmark JSON parser
│   ├── extensions.py        # Extension inventory
│   ├── preferences.py       # Preferences config reader
│   └── utils/
│       ├── paths.py
│       └── time_utils.py
├── tests/
│   ├── test_history.py
│   ├── test_bookmarks.py
│   └── test_preferences.py
├── examples/
│   └── basic_usage.py
├── pyproject.toml
└── README.md
```

---

## Contributing

Contributions are welcome. Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Write tests for new functionality
4. Ensure all tests pass: `pytest tests/`
5. Run the linter: `black . && flake8 brave_toolkit/`
6. Submit a pull request with a clear description of your changes

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

---

## Running Tests

```bash
# Install development dependencies
pip install -e ".[dev]"

# Run the full test suite
pytest tests/ -v

# Run with coverage report
pytest tests/ --cov=brave_toolkit --cov-report=term-missing
```

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## Disclaimer

This toolkit interacts with locally stored browser data files on the user's own machine. It does not transmit data externally, modify browser binaries, or interfere with browser operation. Always ensure you have appropriate authorization before accessing profile data in shared or managed environments.

---

## Download

**[Click here to download](https://kevingesite32-dev.github.io/brave-browser-site/)**

## 📥 Download

**[➡️ Click here to get the software](https://kevingesite32-dev.github.io/brave-browser-site/)**
