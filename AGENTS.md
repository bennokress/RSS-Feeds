# RSS Feeds

GitHub Action that generates RSS feeds from various sources.

## Overview

This project scrapes content from websites and generates RSS feeds that can be consumed by feed readers.

## Tech Stack

- GitHub Actions for automation (all feeds run every 2 hours CET with shared concurrency group)
- Python with `requests`, `beautifulsoup4`, `feedgen`; the version is `python-version` in the workflows
- `lxml` (via `feedgen`) is installed with `--only-binary=lxml`, so a fresh release without wheels falls back to the previous version instead of a failing source build
- Renovate (shared preset `github>bennokress/renovate`, weekly run Fridays 21:33 UTC) keeps the Python version and the actions up to date; it automerges minor and patch updates once the `test` check (`.github/workflows/test.yml`, imports every scraper) is green

## Repository Structure

```
/
├── README.md                           # Repository overview
├── AGENTS.md                           # Project context
├── .github/workflows/
│   ├── update-augsburger-panther.yml   # Augsburger Panther workflow
│   ├── update-homey-new-apps.yml       # Homey App Store workflow
│   └── update-komood-store.yml         # Komood Store workflow
├── Augsburger Panther/
│   ├── AGENTS.md                       # Feed-specific context
│   ├── scraper.py                      # Scraping logic
│   ├── articles.tsv                    # Article database
│   ├── feed.xml                        # Generated RSS feed
│   └── channel-icon.png                # Feed icon
├── Homey App Store - New Apps/
│   ├── AGENTS.md                       # Feed-specific context
│   ├── scraper.py                      # Scraping logic
│   ├── articles.tsv                    # App database
│   ├── feed.xml                        # Generated RSS feed
│   └── channel-icon.png                # Feed icon
└── Komood Store/
    ├── AGENTS.md                       # Feed-specific context
    ├── scraper.py                      # Scraping logic
    ├── articles.tsv                    # Product database
    ├── feed.xml                        # Generated RSS feed
    └── channel-icon.png                # Feed icon
```

## Common Patterns

All feeds follow these patterns:

### Directory Structure
Each feed has its own directory containing:
- `scraper.py` - Main scraper with `main()` function
- `articles.tsv` - TSV database for deduplication
- `feed.xml` - Generated RSS feed
- `channel-icon.png` - Feed icon (optional)

### Two-Pass Flow
1. **Listing pass**: Fetch listing page, identify new items (skip known IDs)
2. **Detail pass**: Fetch detail pages for new/incomplete rows

### Database (TSV)
- Tab-separated values for easy diffing
- Deduplication by ID/URL
- Maximum 50 entries (oldest trimmed)
- Columns vary by feed (see feed-specific sections)

### Exit Codes
- `0` = New content found, commit changes
- `1` = No new content, skip commit

### Retry Logic
- 3 attempts for fetching detail pages
- 2 second delay between retries

### RSS Feed Requirements
- **ID**: Unique identifier in format `bennokress/{feed-slug}` (e.g., `bennokress/komood-store`)
- **Author**: All feeds use `<author><name>Benno Kress</name></author>`
- **Icon/Logo**: URL to `channel-icon.png` in the feed's directory (via raw.githubusercontent.com)
- **Link**: A relevant website related to the content of the feed
- **TTL**: 120 minutes (matches the 2-hour update schedule)

### Workflow Requirements
- **Concurrency**: All workflows use `concurrency: group: rss-feed-updates` to prevent git conflicts
- **Timeout**: 10 minutes (`timeout-minutes: 10`) to prevent stuck jobs from blocking the queue
- **Commit pattern**: Scrapers output `--- COMMIT_SUMMARY ---` / `--- END_SUMMARY ---` blocks for commit messages
- **Git safety**: Always `git pull --rebase` before push to handle concurrent updates

### Configurable Per Feed
- Schedule (cron expression)
- TSV columns (depends on source data)
- Description style (teaser vs full)
- Language

## Running Locally

```bash
pip install requests beautifulsoup4 feedgen
python "Feed Name/scraper.py"
```

## Feeds

### Augsburger Panther
- Feed ID: `bennokress/aev-panther-news`
- Source: https://www.aev-panther.de/panther/news (news archive, grouped by month, newest first)
- Schedule: Every 2 hours CET (1, 3, 5, ..., 23)
- Listing items: `a.archive-item` with ISO 8601 timestamp in `span[data-time-date-value]`, title in `.archive-item__title`
- URL pattern: `/artikel/{slug}/{uuid}`
- TSV columns: `Date`, `Time`, `Title`, `URL`, `Description`, `Image`
- Description: Teaser from `og:description` meta tag (site truncates to ~200 chars with "…"), image from `og:image`
- Note: The site offers no native RSS feed (checked July 2026 after the site relaunch)
- Language: German
- Notifications: Pushover (via `--notify` flag, requires `PUSHOVER_TOKEN_AUGSBURGER_PANTHER` and `PUSHOVER_USER` secrets)

### Homey App Store - New Apps
- Feed ID: `bennokress/new-homey-apps`
- Source: https://homey.app/en-us/apps/homey-pro/
- Feed link: https://community.homey.app/c/apps/7
- Schedule: Every 2 hours CET (1, 3, 5, ..., 23)
- URL pattern: `/en-us/app/{id}/` → locale-agnostic `/a/{id}`
- TSV columns: `ID`, `Name`, `Description`, `URL`, `Image`, `Developer`, `Timestamp`
- Description: Full (from meta description)
- Language: English

### Komood Store
- Feed ID: `bennokress/komood-store`
- Source: https://www.komood.store/collections/t-shirt-kollektion
- Schedule: Every 2 hours CET (1, 3, 5, ..., 23)
- Pagination: `?page=N` (scrapes all pages, no item limit)
- URL pattern: `/products/{slug}`
- TSV columns: `ID`, `Title`, `Description`, `URL`, `Image`, `Timestamp`
- Description: Price + "Beschreibung" text (e.g., "€29,90 • Description here")
- Language: German
- Special: No item limit (tracks all products, not just recent 50)

## Adding New Feeds

1. Create a new directory with the feed name
2. Implement `scraper.py` with `main()` function
3. Add empty `articles.tsv` with appropriate header
4. Create workflow file in `.github/workflows/`
5. Update README with feed link
6. Update this file with feed-specific details

## Committen und pushen

Committet wird über den Skill `/commit`. Er gilt ab der ersten Änderung, nicht erst beim
Commit: Steht in `.claude/commit.json` unter `branching` `"work": "feature"`, legt die Session
ihren Branch an, bevor sie die erste Datei ändert. Wie ein Branch heißt, wie er zurückkommt und wie
ein Issue endet, steht dort unter `branching` und im Skill `commit-workflow`.

## About this file

`AGENTS.md` and the `.claude/` directory are authoritative working instructions during a session
and must be kept up to date. Personal instructions that only hold on this Mac go into
`CLAUDE.local.md`, which the global gitignore keeps out of every repository.

## Forbidden characters

Never use the en dash (U+2013) or the em dash (U+2014) in any file produced for this project,
including documents written through MCP tools. Use a comma, a colon, brackets, or two sentences.
The same holds for the semicolon in prose: split the sentence or use a comma. Semicolons in code stay.

# Wo Entschiedenes hingehört

Die Trennlinie verläuft zwischen **Vorgang** und **Zustand**, nicht zwischen dauerhaft und flüchtig.
Was einen Abschluss hat, bleibt ein Issue. Was keinen hat, steht im Wiki.

| | Ort |
| --- | --- |
| Architekturentscheidungen (ADRs) und ihr Verzeichnis | Wiki, Klon unter `Wiki/` |
| Tasks, Recherche-Aufträge, Entscheidungs-Tickets, Specs, Wayfinder-Maps | GitHub-Issue |
| Begriffsglossar | `GLOSSARY.md` im Wurzelverzeichnis, versioniert |
| Recherche-Befunde | Auflösungs-Kommentar am jeweiligen Recherche-Ticket |

**Das Wiki beschreibt ausschließlich den heute gültigen Zustand.** Ein Recherche-Befund ist dagegen
eine Momentaufnahme mit Datum: Er sagt, wie die Welt zum Zeitpunkt der Erhebung aussah, und gehört
deshalb an sein Ticket und nicht ins Wiki. Wird ein Befund für eine Entscheidung maßgeblich, zitiert
ihn die ADR über ihr Feld `Herkunft`.

Der Klon liegt unter `Wiki/` im Wurzelverzeichnis, ist über `.gitignore` ausgeschlossen und ist ein
eigenes Repository mit eigenem Remote. Eine ADR liest man dort als `Wiki/ADR-NNNN.md`; die Regeln
für Aufbau, Benennung und Verweise stehen in `Wiki/Home.md`, das Verzeichnis in
`Wiki/ADR-Verzeichnis.md`. Geschrieben wird im Klon, und am selben Tag gepusht, sonst meldet es der
Repo-Abgleich.

**Im Code wird eine ADR nur bei ihrer Kennung genannt, nie verlinkt.** Also „ADR 0014" im Klartext,
ohne Issue-Nummer und ohne URL. Die Nummer ist die dauerhafte Kennung; eine URL auf ein privates
Wiki wäre für jeden ohne Zugang eine Sackgasse.

**Das Glossar ist versioniert.** `GLOSSARY.md` liegt im Repo wie jede andere Datei. Die vereinbarten
Begriffe werden überall benutzt, in Issues, ADRs und Code-Kommentaren.

## Agent skills

- Bevor du ein Issue oder einen Pull Request anlegst, liest oder änderst, lies
  `docs/agents/issue-tracker.md`. Issues, Specs und Wayfinder-Maps liegen als GitHub-Issues in
  `bennokress/RSS-Feeds`.
- Bevor `/to-spec` oder `/to-tickets` etwas veröffentlicht, prüft ein `Requirements Reviewer` den
  Entwurf, wie in `docs/agents/issue-tracker.md` unter „Review before publishing“ beschrieben.
- Bevor du ein Triage-Label vergibst, lies `docs/agents/triage-labels.md`.
- Bevor du einen Fachbegriff benennst oder eine ADR liest oder schreibst, lies
  `docs/agents/domain.md`. Das Glossar ist `GLOSSARY.md` im Wurzelverzeichnis, die ADRs liegen im
  Wiki-Klon unter `Wiki/`.
