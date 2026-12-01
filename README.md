# Partner Intelligence & Discovery Engine

A Streamlit application for collecting and exploring publicly listed Microsoft and Zoho partners. It combines browser-based directory scraping with partner-profile and API lookups, then presents the records in a searchable table that can be downloaded as CSV.

## Project results

The project run documented for this work collected **241 partner profiles across 14 attributes**. That run reported **98.3% LinkedIn coverage** and **96.3% service-data coverage** across the collected profiles. These figures describe the recorded run; live directory content and enrichment availability can change, so new runs may produce different counts and coverage.

## Capabilities

- Select the Zoho directory, Microsoft directory, or both.
- Retrieve partner directory links and scrape partner listings.
- Collect fields such as company name, location, services, partner profile, website, LinkedIn page, contact email, and phone when publicly available.
- Enrich partner records from available profile pages and Microsoft partner data.
- Review result counts, including partners, websites, and LinkedIn pages.
- Search by company name and filter for missing website or LinkedIn data.
- Download directory links or the filtered partner table as CSV.

The scraper validates and normalizes selected values such as locations, email addresses, and URLs, then removes duplicate records. Its collection and enrichment work uses asynchronous Playwright tasks and thread-based concurrency for profile lookups. Because the source directories are third-party sites, page changes, unavailable records, and network conditions can affect results.

## Technology

| Area | Tools |
|---|---|
| Application | Python, Streamlit, Pandas |
| Browser automation | Playwright, including its asynchronous API |
| HTML and HTTP | Beautiful Soup, Requests |
| Enrichment | Public partner profile pages and directory APIs |

## How the data flows

```text
Microsoft / Zoho partner sources
              │
              ▼
     browser and HTTP collection
              │
              ▼
 profile lookups and data enrichment
              │
              ▼
 normalization and duplicate removal
              │
              ▼
   Streamlit search, filters, and CSV
```

The Microsoft flow paginates through partner listings and can enrich profile details using the partner directory API. The Zoho flow reads partner cards and looks up public profile details. The app uses Playwright for browser-rendered pages and Requests/Beautiful Soup for HTTP and HTML handling. Some Microsoft scraping steps open Chromium visibly.

## Run locally

### Requirements

- Python 3.10 or newer
- Internet access
- Chromium, installed through Playwright below

### Install

```bash
git clone https://github.com/Mihika1221/Web-Scraper1.git
cd Web-Scraper1
python -m venv .venv
```

Activate the virtual environment and install the dependencies:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m playwright install chromium
```

```bash
# macOS or Linux
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m playwright install chromium
```

### Start the app

```bash
streamlit run ui.py
```

Open the local URL printed by Streamlit, usually `http://localhost:8501`.

1. Choose **Zoho**, **Microsoft**, or **Both** in the sidebar.
2. In **Partner Directories**, select **Fetch Directories** to load and export directory links.
3. In **Partners**, select **Fetch Partners** to collect records. Use the enrichment option when desired.
4. Search or filter the displayed table, then download the visible rows as `partners.csv`.

A network connection is needed while collecting data. Directory availability, website layout changes, and browser installation can affect a run. Use collected information responsibly and follow the source websites' terms and access policies.

## Repository layout

```text
Web-Scraper1/
├── ui.py                 # Streamlit interface and CSV downloads
├── directory_finder.py   # Scraping, enrichment, cleanup, and source selection
├── config.py             # Request timeout, user agent, and project paths
├── requirements.txt      # Runtime dependencies
├── packages.txt          # Dependency list for hosted environments
├── Instructions.txt      # Additional setup notes
└── .devcontainer/        # Development container configuration
```
