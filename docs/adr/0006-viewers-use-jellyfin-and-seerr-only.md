---
status: accepted
---

# Viewers' apps talk only to Jellyfin and Seerr

A Viewer's app connects only to Jellyfin (library, playback, progress, Viewers) and Seerr (Title States beyond the library, Requests, the Seerr Watchlist). Each Viewer signs in to Seerr with their own Jellyfin account, so every Request is recorded against the right person. Seerr already reads download progress from Radarr and Sonarr, so Viewers get Arriving notes without seeing those services. Radarr and Sonarr are contacted directly only from the Admin Area's Downloads (Try another copy, Remove, coming up this week, free space) and Services.

## Considered Options

- **Show Radarr and Sonarr to everyone, as the Activity screen did.** Rejected: Viewers would see download details they don't need, and the Admin's controls would show up outside the Admin Area.
- **Jellyfin only, with no requesting.** Rejected: requesting from the TV is a core reason the app exists.

## Consequences

- The Activity screen and the "Show queue on Home" Row go away. Their contents move to the Admin Area's Downloads.
- If Seerr is down or not set up, the app still plays the library. Search shows only Available Titles, and Request buttons say "Requests are unavailable right now".
- Any Arriving detail a Viewer sees is only as fresh and detailed as Seerr's.
- Radarr and Sonarr are set up by copying their address and API key from Seerr's settings, falling back to Phone Link (ADR 0008).
