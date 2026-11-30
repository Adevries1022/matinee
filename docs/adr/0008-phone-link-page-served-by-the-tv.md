---
status: accepted
---

# The TV serves the Phone Link page itself

Phone Link hands a long value (a Radarr or Sonarr API key, the away address) from the Admin's phone to the TV, so nobody types it with the remote. While the Phone Link screen is up, Matinee listens on the home network and serves the phone page itself. The QR code and the short address point to the TV's own address and port, followed by a one-time code. Matinee has no backend of its own, so this needs no outside service, and the value never leaves the house.

## Considered Options

- **A hosted relay on the internet.** Rejected: someone would have to run and pay for it, and API keys would pass through it.
- **A Jellyfin plugin on the Home Server.** Rejected: every Household would have to install a plugin first.

## Consequences

- The phone must be on the same network as the TV. That suits Phone Link's uses, which all happen at home.
- Matinee needs a small listener built on Roku's `roStreamSocket`, open only while the Phone Link screen is showing and only for its one-time code. It hasn't been tried on a Roku yet.
- Most Radarr and Sonarr setups skip Phone Link, because their key is copied from Seerr first.
