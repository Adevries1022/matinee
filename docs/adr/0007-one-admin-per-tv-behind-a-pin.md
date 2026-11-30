---
status: accepted
---

# One Admin per TV, behind an Admin PIN

Matinee used to unlock its whole-TV controls for anyone Jellyfin marks as an administrator, and showed Approve and Decline to anyone Seerr lets manage Requests. Now each TV has one Admin: the Jellyfin administrator who signs in during Setup on that TV. Their controls live only in the Admin Area (Approvals, Downloads, Services, Viewers on this TV), which opens with a 4-digit Admin PIN chosen at the end of Setup. Switching to the Admin from Who's Watching also needs the PIN. Five wrong PINs bring a 60-second PIN Pause, never a permanent lockout, and a forgotten PIN is reset with the Admin's Quick Connect approval.

A shared TV is used by children and guests, so a PIN keeps the Admin's controls out of reach even while the Admin is the Viewer signed in.

## Considered Options

- **Any Jellyfin administrator, as before.** Rejected: with several administrators, who owns this TV's Admin PIN and Services is unclear, and nothing protects those controls while an administrator is the Viewer signed in.

## Consequences

- Other Jellyfin administrators are ordinary Viewers on this TV. They manage things from their own TV or from Jellyfin's web page.
- Setup can only be finished by a Jellyfin administrator, because Seerr and the services need one.
- On a TV that had Matinee before this change, the first visit to the Admin Area asks the Admin to choose an Admin PIN.
- Handing a TV to a different Admin means running Setup again on it.
