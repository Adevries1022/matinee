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
- Matinee needs a small listener built on Roku's `roStreamSocket` (`PhoneLinkTask`), open only while the Phone Link screen is showing and only for its one-time code. A spike (2026-11-30, the TCL 55R655 on a wired network, tested from a PC with curl) showed a Roku TV accepts inbound connections to a sideloaded channel: the Task listened on 8888 on the first try, served the page repeatedly, and read the posted form. Still untested then: a phone's browser, an entry-level Roku on Wi-Fi, and whether 8888 is free again straight after closing (the Task falls back to 8889 and 8890).
- Roku doesn't document a firewall for channel ports, or whether a Channel Store channel may open a listening port. Check Roku's certification requirements before publishing.
- Guest Wi-Fi or "AP isolation" keeps the phone from reaching the TV, and browsers in an HTTPS-only mode refuse the plain `http://` page.
- There's no QR code: encoding one on the TV is a few hundred lines of BrightScript, and an online QR service would send the TV's address out of the house. The TV shows the address instead.
- Most Radarr and Sonarr setups skip Phone Link, because their key is copied from Seerr first.
