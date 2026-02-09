## Implementation notes (for later)

- Prefer Node.js for:
  - HTTP APIs
  - Path normalization
  - YAML parsing
  - Containerized cron jobs

- Jellyfin API endpoints needed:
  - List playlists
  - Fetch playlist items
  - Resolve media item → file path

- Expect path mismatches:
  - Case sensitivity
  - Unicode normalization
  - Container path vs host path

- Treat playlist files as **sets**, not ordered lists

- Deletions are intentionally unsupported
