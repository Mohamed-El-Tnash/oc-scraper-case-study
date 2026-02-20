# OC Scraper

A desktop app for scraping data from OpenCorporates with a GUI-driven workflow.

> ⚠️ **Note:** This is a documentation-only repository. No production scraping logic or proprietary business rules included.

---

## 📺 See It In Action

Full walkthrough video: [OC Scraper - Full Application Walkthrough](https://youtu.be/NleA2qh2oGQ)

---

## Features

- **Batch Processing**: Scrape multiple company profiles in a single session.
- **Intelligent Deduplication**: Automatically skips queries already present in the local database to save time and resources.
- **Real-Time Tuning**: Adjust scraper delays and log verbosity on-the-fly without restarting the application.
- **Rich Logging UI**: Isolated, color-coded logging window for the scraping process with auto-scrolling support.
- **Data Management**: Integrated database viewer with pagination, search, and bulk deletion capabilities.
- **Export Capabilities**: Seamlessly export your data to professionally formatted **Excel (.xlsx)** or **CSV** files.
- **Security First**: Encrypted storage for scraper utility credentials using industry-standard Fernet encryption.
- **Resilient Engine**: Built-in handling for captcha detection and graceful session management.

---

## Tech Stack

| Layer             | Technology                                     |
| ----------------- | ---------------------------------------------- |
| Language          | Python 3.12+                                   |
| Package Manager   | uv (by astral)                                 |
| Linter            | ruff (by astral)                               |
| Logging           | Loguru                                         |
| GUI               | PySide6                                        |
| Scraping          | SeleniumBase, beautifulsoup4                   |
| Data Validation   | Pydantic, Pydantic Settings                    |
| ORM / Data Access | SQLAlchemy, aiosqlite                          |
| Async             | asyncio, pytest-asyncio                        |
| Database          | SQLite                                         |
| Export            | openpyxl, csv                                  |
| Encryption        | cryptography (Fernet)                          |
| Packaging         | PyInstaller                                    |
| Installer/DMG     | Inno Setup, Bash script                        |
| OS Support        | Windows, macOS                                 |

---

## Project Structure

The project follows **Clean Architecture** principles to ensure maintainability and testability:

```text
oc-scraper/
├── src/
│   ├── domain/               # Core business logic, entities, and value objects
│   ├── application/          # Use case ports (interfaces) and DTOs
│   ├── infrastructure/       # Data persistence, Selenium scraper, and configurations
│   └── presentation/         # PySide6 Views, Controllers, and UI assets
├── logs/                     # Runtime log files
├── data/                     # Local SQLite database storage
├── scripts/                  # Build scripts (Bash, PyInstaller, Inno Setup)
├── tests/
│   ├── e2e/
│   ├── integration/
│   ├── unit/
│   └── conftest.py
├── main.py                   # Application entry point
├── pyproject.toml            # Dependencies and project metadata
└── .env                      # Configuration environment variables
```

---

## How To Use

OC Scraper is a GUI application made up of four pages: **Home**, **Scraper**, **Data**, and **Settings**.

### 1. Home Page

The Home page gives an overview of the application and links to the walkthrough video.

### 2. Scraper Page

This is where you run the scraping process:

1. **Add Queries** — Enter company names or identifiers one at a time, or use **Bulk Entry** to paste multiple queries at once.
2. **Manage the Queue** — Remove selected queries or clear the entire list before starting.
3. **Start Scraping** — Click **Scrape** to begin. A Chrome window will open, log in to OpenCorporates, and start processing your queries.

**CAPTCHA Handling**

If the scraper detects a CAPTCHA, it will:
- Play a sound notification to alert you.
- Show a pop-up asking whether you solved the CAPTCHA.
  - Click **No** to abort the session.
  - Click **Yes** to confirm and continue scraping.

Once scraping is complete, navigate to the **Data Page → Company Tab** to view, filter, and export your results.

### 3. Data Page

The Data page has two tabs:

**Email Tab**

- Add an OpenCorporates account that the scraper will use to log in.
- You can update or delete the account at any time.

**Company Tab**

- Displays all scraped company data stored in the local database.
- Supports filtering by **Query**, **Company Number**, **Status**, **Company Type**, and **Jurisdiction**.
- Select one or more records and click **Delete** to remove them.
- Export the currently filtered data or all data using the **Export to CSV** or **Export to Excel** buttons.

### 4. Settings Page

On the Settings page, you can configure scraper behavior before or during a session:

- **Log Level** — Control the verbosity of the scraping log output.
- **Wait Time** — Adjust the delay between scraper actions to suit your needs.

Changes take effect immediately — no restart required.

---

## Future Improvements

- Explore approaches to reduce bot detection during scraping.
- Improve the speed of the scraping process.

---

## License

This is a proprietary application. Shared for reference only — no copying or redistribution allowed.
