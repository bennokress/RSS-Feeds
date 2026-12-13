# Augsburger Panther Feed

## Pushover Notifications

The scraper supports a `--notify` flag that sends new articles as Pushover notifications immediately when found. This enables instant notifications about team news rather than waiting for a feed reader to poll.

**Required secrets:**
- `PUSHOVER_TOKEN_AUGSBURGER_PANTHER` - Pushover application API token
- `PUSHOVER_USER` - Pushover user key

**Notification format:**
- **Title**: "Augsburger Panther"
- **Message**: Article title
- **URL**: Link to the full article
- **URL title**: Article title
- **Timestamp**: Article publication time (Unix timestamp)
- **Attachment**: Article image (downloaded and attached directly)

If the Pushover secrets are not set, the scraper prints a warning and continues without sending notifications. If the `--notify` flag is omitted, notifications are skipped entirely.
