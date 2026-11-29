---
status: accepted
---

# Store the Watchlist as Jellyfin Favorites plus the Seerr Watchlist

**Amended (November 2026).** My List is now the Watchlist, and the Redesign lets it hold Titles in any Title State. Jellyfin can only favorite what is on the Home Server, so Titles that aren't yet are kept in the Viewer's own Seerr Watchlist (Seerr's `POST /watchlist` and `DELETE /watchlist/{tmdbId}`, read with `GET /user/{id}/watchlist`; present in the Household's Seerr 3.5.1). When one arrives, Matinee adds it to Favorites and removes it from the Seerr Watchlist. The original decision follows.

The Watchlist needs somewhere to live. It uses each Viewer's Jellyfin Favorites rather than a list of our own saved on the TV, so it follows the person to every device and needs no storage or syncing from Matinee. In exchange, "save for later" and "favorite" become the same thing.

## Considered Options

- **Seerr Watchlist only.** Rejected: the whole list would disappear while Seerr is down or not set up, and Favorites saved in other Jellyfin apps wouldn't show.
- **Only Available Titles, with Request standing in for saving the rest.** Rejected: it mixes asking for a Title with saving it.

## Consequences

- A Film or Show favorited in another Jellyfin app appears in the Watchlist, and removing it from the Watchlist removes the Favorite everywhere.
- Saving from an episode saves its Show, because the Watchlist holds only Films and Shows.
- Without Seerr, the Watchlist shows Available Titles only.
- Moving the Watchlist to separate storage later would mean guessing which existing Favorites were meant as saved for later.
