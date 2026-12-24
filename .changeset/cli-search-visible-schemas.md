---
'@composio/cli': patch
---

`composio search --human` now loads schemas only for tools it displays. A missing tool beyond `--limit` or outside the requested toolkits no longer prevents the table from appearing. On Windows, JSON search results now use forward slashes in cached schema paths.
