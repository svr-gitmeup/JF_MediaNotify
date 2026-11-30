# JellyFin MediaNotifyer

MediaNotify is a Jellyfin 10.11 plugin for new-media email notifications and media requests.

## Features

- Sends scheduled digest emails when new movies, series, episodes, or music are added.
- Includes titles, years, descriptions, posters, and the Jellyfin logo in digest emails.
- Shows season and episode numbers in a clear table when series episodes are added.
- Adds YouTube trailer links when trailer metadata is available.
- Supports daily, weekly, and monthly digest schedules.
- Supports Hebrew and English email templates and user interface text.
- Provides a media request page at `/MediaRequests/web`.
- Allows administrators to review, approve, reject, and mark requests as available.
- Supports TMDB search, local library search, and free-text requests.
- Sends request notifications to each configured administrator email address.

## Requirements

- Jellyfin 10.11.x
- .NET 9 runtime (provided by Jellyfin)

## Jellyfin plugin repository

Add this URL in **Dashboard > Plugins > Repositories**:

```text
https://github.com/svr-gitmeup/JF_MediaNotify/releases/latest/download/manifest.json
```

## Release contents

Each release contains:

- `MediaNotify-<version>.zip` — the ready-to-install plugin package.
- `manifest.json` — Jellyfin update metadata.

This repository contains release files only; the plugin source code is not included.
