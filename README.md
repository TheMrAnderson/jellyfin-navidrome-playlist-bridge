# Jellyfin ↔ Navidrome Playlist Bridge

> **Status:** design + parking-lot README
> **Goal:** allow Finamp/Jellyfin to be used for *mobile playlist editing* while Navidrome remains the *source of truth* via `.m3u` files.

This document captures the **intended architecture, flow, and constraints** so the project can be paused and resumed without losing context.

---

## High-level philosophy

- **Navidrome owns playlists** (filesystem `.m3u` files)
- **Jellyfin is a mutable cache** and mobile interaction layer
- Consistency is **eventual**, not real-time
- Order does **not** matter
- Full reconciliation beats partial updates
- Nightly destructive rebuilds are acceptable

This avoids race conditions, brittle bidirectional sync, and client-side foot-guns.

---

## Core flow (nightly cron)

### 1. Fetch playlists from Jellyfin

- Use Jellyfin REST API
- Authenticate via API key
- Retrieve all playlists

Relevant endpoints:

- `GET /Playlists`

---

### 2. Select playlists based on configuration

- All playlists are fetched
- A **YAML config file** defines which playlists are *managed*
- Non-managed playlists are ignored entirely

Reasons:

- Humans forget naming conventions
- Avoid magic prefixes like `[ND-INBOX]`
- Explicit config = fewer surprises

---

### 3. For each selected playlist

#### 3a. Fetch all tracks

- Query playlist items via API
- Pagination-safe

Endpoint:

- `GET /Playlists/{playlistId}/Items`

---

#### 3b. Resolve each track to filesystem path

For each item:

- Read `MediaSources[].Path`
- Ignore non-file-backed items
- Ignore duplicates

Assumption:

- Music library is file-based (not streams)

---

#### 3c. Normalize paths

Normalization rules are configurable.

Examples:

- `/media/music/Artist/Album/track.flac`
- `../Music/Artist/Album/track.flac`

Normalization ensures:

- Jellyfin paths
- Navidrome paths
- `.m3u` contents

all reference the *same files*.

---

#### 3d. Append missing entries to `.m3u`

- Load existing `.m3u` file
- Treat file as authoritative set
- Append **only missing tracks**
- Do not remove or reorder entries

Rationale:

- Idempotent
- Easy to reason about
- Safe to re-run

---

### 4. Navidrome picks up updated playlist files

- Navidrome monitors playlist directory
- No API calls required
- Playlists update naturally

---

### 5. Blitz Jellyfin playlists (music only)

- Delete **only managed playlists**
- Leave non-managed playlists untouched

Endpoint:

- `DELETE /Playlists/{playlistId}`

This intentionally creates a short window with no playlists.

---

### 6. Rebuild Jellyfin *music* library

- Trigger library refresh via API
- Target **music library only**

Endpoints:

- `POST /Library/Refresh`
- Library ID resolved during startup

This causes Jellyfin to:

- Re-import `.m3u` playlists
- Rebuild internal playlist objects

---

### 7. Optional cleanup

If path mismatches occur:

- Enumerate all Jellyfin playlists
- Delete any playlist with `0` tracks

This prevents ghost playlists caused by bad paths.

---

## Configuration (YAML)

Example:

```yaml
jellyfin:
  url: http://jellyfin:8096
  api_key: JELLYFIN_API_KEY
  user_id: JELLYFIN_USER_ID
  music_library_id: MUSIC_LIBRARY_ID

navidrome:
  playlists_path: /playlists
  music_root: /music

playlists:
  managed:
    - name: Road Trip
      file: road_trip.m3u
    - name: Chill
      file: chill.m3u

path_mapping:
  jellyfin_prefix: /media/music
  navidrome_prefix: /music

schedule:
  cron: "0 22 * * *"   # nightly at 22:00
```

## Mental model

> Jellyfin is a whiteboard.
> Navidrome is the notebook.
> Every night, we erase the whiteboard and rewrite it from the notebook — after copying over anything new someone scribbled during the day.
