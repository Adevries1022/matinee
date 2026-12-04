# Matinee

A Roku client for a Household's own Jellyfin Home Server, with Seerr for asking for Titles it doesn't have yet. It's built to feel like a polished streaming app rather than a generic media browser, and it's meant to be shared with other Jellyfin households.
_Avoid_: Marquee (the working name), Lumen (the name of the design boards, not of the app), Jellyflix, Netfin

The Lumen boards were the starting point for the look. From the premium restyle on, the app goes its own way, with Apple TV's app as the reference: where the code and the boards disagree, the code wins. Terms marked **(Redesign)** came from the boards and may not be in the code yet.

## Language

### People

**Household**:
The group of people who watch from one Home Server.
_Avoid_: Family, account, tenant

**Viewer**:
A member of the Household who watches on the TV, and who may not know or care how the library works. Each Viewer is one Jellyfin account on the Home Server.
_Avoid_: User, profile (except in on-screen labels such as "Add Viewer"), member, account

**Child Viewer** (Redesign):
A Viewer who can watch but can't make Requests, as already set for them on the Home Server (Seerr doesn't let them request; their Jellyfin age-rating limit applies). There's no separate Matinee setting.
_Avoid_: Kids profile, restricted user

**Admin**:
The Jellyfin administrator who signed in during Setup on this TV. They're the only one who opens the Admin Area on this TV, behind the Admin PIN. Other Jellyfin administrators are ordinary Viewers on this TV. See ADR 0007.
_Avoid_: Administrator, owner, power user, operator

**Saved sign-in**:
A Viewer's sign-in kept on this TV for one Home Server, so they can pick their name without signing in again. Forgetting it means signing in again.
_Avoid_: Session, saved profile

**Who's Watching**:
The screen where the person watching picks which Viewer they are. It shows the Viewers the Admin picks in Viewers on this TV (by default, those signed in on this TV), with a lock on the Admin if they ask for it, then Add Viewer, which signs a new Viewer in once with a Quick Connect code. It appears only when more than one Viewer is shown, with the last Viewer already Focused. Switching to the Admin needs the Admin PIN only if the Admin turned on PIN to switch to the Admin in Viewers on this TV (it's off by default); any other switch is free.
_Avoid_: Profile picker, user select

### Admin

**Setup** (Redesign):
The three steps the Admin goes through once per TV: find the Home Server, sign in with Quick Connect, find Seerr, ending with choosing the Admin PIN. Only a Jellyfin administrator can finish it.
_Avoid_: Onboarding, install, connect

**Admin PIN**:
The 4-digit number, chosen at the end of Setup on each TV, that opens the Admin Area and, if the Admin wants, switches to the Admin. On a TV that had Matinee before the Admin PIN existed, the first visit to the Admin Area asks the Admin to choose one.
_Avoid_: Password, passcode, parental PIN

**PIN Pause**:
The 60-second wait after 5 wrong Admin PINs in a row. It never locks the Admin out for good. A forgotten Admin PIN is reset with the Admin's Quick Connect approval.
_Avoid_: Lockout, ban

**Admin Area**:
The PIN-protected part of the app with four sections: Approvals, Downloads, Services and Viewers on this TV. None of its controls appear anywhere else, not even greyed out.
_Avoid_: Settings, dashboard, admin panel

**Approval**:
The Admin accepting a Request in the Admin Area's Approvals, so the Title can start arriving. Approve is Focused, with Decline beside it.
_Avoid_: Confirmation, review

**Downloads**:
The Admin Area section that replaces the Activity screen: what Radarr and Sonarr are downloading, what's coming up this week, and free space. Each download offers Try another copy (drop it, block that release and search for another) and Remove (also removes it from the download client). There's no Pause, because Radarr and Sonarr can't pause downloads.
_Avoid_: Activity, queue screen

**Services**:
The Admin Area section for the Home Server's home and away addresses, Seerr, Radarr and Sonarr on this TV, with connection tests. It opens the Services screen to change the home address or Seerr. Adding Radarr or Sonarr first copies the address and API key from Seerr's settings, and falls back to Phone Link when Seerr can't supply them.
_Avoid_: Connections, Servers & services, admin page

**Phone Link**:
Handing a long value, such as a Radarr or Sonarr API key or the away address, from the Admin's phone to the TV. The TV shows an address with a one-time code for a page that the TV itself serves on the home network, and the phone sends the value back; the TV tests it before saving. (The boards also show a QR code; Matinee shows the address only.) See ADR 0008.
_Avoid_: Pairing, QR login, remote setup

**Profile Menu**:
What the profile button opens: Theme & accessibility, Playback & Home, On its way (while Seerr is set up), for the Admin only Admin Area, and Switch Viewer.
_Avoid_: Account menu, settings

### Library

**Home Server**:
The one Jellyfin server a Household watches from, reached the same way whether the TV is at home or away.
_Avoid_: Jellyfin server (in the interface), backend, host

**Title**:
A single Film or Show, treated as one thing whatever its Title State.
_Avoid_: Item, media, content, request

**Film**:
A Title watched in one sitting.
_Avoid_: Movie

**Show**:
A Title made of seasons and episodes.
_Avoid_: Series, TV show

**Title State**:
Where a Title stands for the Household: Available, Arriving, Requestable or Unavailable. Search marks each result with it.
_Avoid_: Status, availability

**Available**:
The Title State of a Title that is on the Home Server and can be played now.
_Avoid_: In library, ready

**Arriving**:
The Title State of a Title that has been asked for and is on its way: waiting for Approval, downloading, or not yet released.
_Avoid_: Downloading, pending, processing, requested

**Requestable**:
The Title State of a Title that isn't on the Home Server but can be asked for.
_Avoid_: Missing, not requested

**Unavailable**:
The Title State of a Title that isn't on the Home Server and can't be asked for.
_Avoid_: Blocked, unsupported

### Look and feel

**Theme**:
A named, per-Viewer look for the whole app: a full color palette (not just one background color), its own type and its own button and Card rounding. Layout stays the same in every Theme. There are six: **Midnight** (the default), **OLED Black**, **Slate**, **Forest**, **Ember** and **Dusk**, each with its own Accent. No light Themes.
_Avoid_: Skin, style, mode, layout

**Accent**:
The one highlight color used for focus, progress and emphasis. Each Theme has its own default and offers two or three others chosen to suit its palette.
_Avoid_: Brand color, highlight color

**Accessibility settings** (Redesign):
A Viewer's text size, reduced motion and high contrast. They're kept apart from the Theme, and high contrast overrides it. Before anyone is picked, the TV uses the last Viewer's settings. Larger text becomes the text size setting.
_Avoid_: Display settings, preferences, Larger text

**Portrait posters**:
A per-Viewer setting that shows tall Cards in Home's Watchlist, Collections, Picked for you and Highly rated Rows. Continue Watching and Next Up stay landscape. Films and Shows are always poster grids.
_Avoid_: Poster mode, layout

### Getting around

**Header menu**:
The row at the top of the main screens: the Matinee mark (the word Matinee in the Accent), then Home, Search, Films, Shows and Discover (not for Child Viewers), with the profile button at the right (it opens the Profile Menu). It replaces the Rail, so My List, My requests (now On its way), Activity and Settings (now Playback & Home) are no longer main screens.
_Avoid_: Rail, Side Rail, sidebar, drawer, Top Bar, tabs

**Focused**:
The Card, menu item or control the remote's highlight is on. A Focused button is the only solid one, so it's always clear what OK will press.
_Avoid_: Hover, hovered, selected (selecting means pressing OK)

**Spotlight**:
The large area at the top of Home that takes turns showing up to five picks, each with a short eyebrow saying why it's there: Up Next, one Picked for you, one Just arrived, one Hidden gem and one Trending Title that is Requestable. Left and Right past its buttons, or every 10 seconds on its own, move to the next pick. While the Viewer moves through the Rows below, the Hero follows the Focused Card instead; the Spotlight returns, on the same pick, once Focus is back on its buttons.
_Avoid_: Hero (on Home), featured, carousel, billboard

**Up Next**:
The one Title, or episode of a Show, a Viewer is most likely to want to play right now: the Spotlight's first pick, with Resume or Play episode 10.
_Avoid_: Featured

**Hidden Gem**:
A highly rated Title on the Home Server (7.5 or more) that the Viewer hasn't started, added over a month ago.
_Avoid_: Underrated, recommended

**Mood**:
A Genre tile on Home (Feel-good, Edge of your seat...) standing for a fixed set of genres; it opens the Films and Shows in any of them.
_Avoid_: Category (that's Discover), genre (one genre)

**Hero**:
The large area at the top of Discover and its categories showing the Focused Title's artwork, name, details and actions. On Home it shows the Spotlight while its buttons are Focused, and follows the Focused Card once Focus moves into the Rows. Films and Shows are poster grids without one.
_Avoid_: Banner, billboard, spotlight

**Rows lift**:
On Home, Discover and its categories, Focus moving from the Hero's buttons into the Rows raises the Rows and the Hero text, so more of the Rows shows; they settle again once Focus is back on the buttons. It follows the motion level (none with Reduce motion).
_Avoid_: Scroll, collapse

**Logo**:
A Title's own name artwork (a transparent image), drawn in place of the text title in the Spotlight, the Hero, on wide Cards, on Detail, Request Details and the Collection screen, in Search results and in the Player header (never on poster Cards). Titles on the Home Server use Jellyfin's Logo, and Episodes their Show's. Seerr has none, so Titles not on the server get TMDB's Logo when the Admin has added a TMDB API key in Admin Area › Services; without one, or when TMDB has none, the text title stays.
_Avoid_: Title art, clear logo, wordmark

**Row**:
A titled, horizontally scrolling list of Cards.
_Avoid_: Shelf, carousel, lane

**Card**:
One Title's artwork in a Row or grid, either portrait or landscape.
_Avoid_: Tile, item, poster (when meaning the general concept)

**Deep link**:
A request from Roku (Search, voice, a home screen banner) to open Matinee on a Title, made of a Jellyfin item id and a Roku media type. Films and episodes play from where the Viewer stopped, a Show plays its next episode, and a season opens Details.
_Avoid_: launch link, direct link

### Browsing

**Shows**:
The main screen with every Show from all of the Home Server's show libraries, as a grid of poster Cards under a bar of sort and filter chips (Sort, Genre, Unwatched, Arriving, Watchlist), saved per Viewer. Arriving Shows sit in the grid with an Arriving badge. Laid out like Films.
_Avoid_: Series, TV library

**Films**:
The main screen with every Film from all of the Home Server's movie libraries, as a grid of poster Cards, eight to a row, under a bar with the count and the sort and filter chips (Sort, Genre, Unwatched, Arriving, Watchlist), which are remembered per Viewer. Arriving Films sit in the grid where the sort puts them, with an Arriving badge, and open Request Details. No Hero.
_Avoid_: Movies, film library

**Ratings**:
A Title's scores in its meta line, always in the same order: IMDb, then Rotten Tomatoes, or TMDB's alone when neither is known. Each shows its source's mark, and the line is drawn once, never swapped after it appears.
_Avoid_: Reviews, stars

**Auto-play**:
Off unless "Start a title you stay on" is turned on in Playback & Home. On Home it applies only to the Spotlight (which then stops moving on by itself). Staying on a Title in the Spotlight or the Hero until its Trailer Preview ends, or for 12 seconds when it has none, opens the player and starts it. A Title the Viewer is Watching skips its Trailer Preview: after 12 seconds it resumes, or starts the next episode. The last 5 seconds show the Auto-play Countdown. Any key press restarts the wait (during a Trailer Preview's Countdown, it waits the full time again after the trailer ends).
_Avoid_: Autoplay next (that's the next episode, in the player)

**Auto-play Countdown**:
The "Starting in 5" pill at the bottom right of the Spotlight or the Hero, with an Accent bar filling under the number, over the last 5 seconds before Auto-play starts a Title, including the end of a Trailer Preview. It takes the place of the trailer sound hint.
_Avoid_: Up Next Prompt (that's in the player)

**Watching**:
A Title the Viewer is partway through: a Film or episode with a resume point, an unwatched episode, or a Show with some but not all episodes watched.
_Avoid_: In progress, started

**Trailer Preview**:
A Title's trailer, stored on the Home Server, playing large behind the Spotlight or Hero text, shifted right so more of it shows, with its edges fading into the screen, after its buttons or Card have been Focused for 5 seconds. On Home it plays only for Up Next, not for Cards in the Rows. It has sound unless Trailer sound is off, and the header fades out while it plays.
_Avoid_: Autoplay, preview video

**Continue Watching**:
Titles the Viewer started but didn't finish.
_Avoid_: Resume list, in progress

**Next Up**:
The next unwatched episode of each Show the Viewer is following.
_Avoid_: Up next (that name belongs to the following episode during playback)

**Watchlist**:
A Viewer's own list of Titles to come back to, in any Title State. Available Titles are that Viewer's Jellyfin Favorites, so they're the same in every Jellyfin app. The rest are in that Viewer's Seerr Watchlist, and Matinee moves each one into Favorites once it arrives, the next time Home loads the Watchlist Row. Without Seerr, the Watchlist shows the Available ones only. It's a Row on Home after Continue Watching and a filter in the Films and Shows bar, not a screen of its own. See ADR 0005.
_Avoid_: My List, favourites, saved, bookmarks, queue

**Collection**:
A Jellyfin BoxSet, such as a film series. Its Card on the Collections Row opens the Collection screen, laid out like Detail, with its Titles in a Row, oldest first.
_Avoid_: BoxSet (in the interface), franchise

**Title Options**:
A short list of actions for one Title, in a panel at the right: Play from the start, Remove from Continue watching (a Card on that Row), Mark watched or unwatched, Add to or Remove from Watchlist, and Go to the Show for an episode. Holding OK on a Card, or pressing *, opens it; on Detail it is the More button. Marking a whole Show or season watched asks first.
_Avoid_: Context menu, long-press menu, options menu

**Toast**:
A short message at the bottom of the screen that confirms a change, such as "Added to Watchlist" or "Marked watched", and fades after a moment. Never during playback.
_Avoid_: Snackbar, notification, popup

**Search**:
The one place to look up a Title by name, both in the library and among Requestable Titles, typed on its keys or said into the voice remote. Results are one list, Available Titles first, then Arriving and Requestable ones, and a scope note says what it covers. Before anything is typed it shows Discover. Child Viewers, and everyone while Seerr is down, see Available Titles only.
_Avoid_: Discover search, request search

**Suggestion**:
A Title under the Search keys that finishes what's being typed, taken from the current results. The top one also shows faintly in the query field. Choosing one searches for that Title and moves to its results.
_Avoid_: Autocomplete, hint

**Recent search**:
One of a Viewer's last five searches, kept on this TV for that Viewer and shown under the Search keys, with a clock, before anything is typed; Suggestions take their place once typing starts. Choosing one searches for it again. A search is kept when the Viewer presses Search, picks a Suggestion or opens a result.
_Avoid_: History, search history, previous search

### Playback

**Still watching?**:
The question the Player asks instead of starting the next episode after three episodes in a row with no button pressed.
_Avoid_: Are you still there, idle prompt

**Player OSD**:
Matinee's own on-screen playback controls, in three rows the Viewer moves between with Up and Down: the title with the Subtitles, Audio, Chapters and Stream info chips; the seek bar (Focused when it opens); and the back, play/pause, forward and Next episode buttons with the chapter's name. It shows no key hints. Back hides it and playback carries on; Back with it hidden leaves the player.
_Avoid_: Trickplay bar, HUD, player UI

**Skip Intro**:
The button that shows while playback is inside a Title's Intro, as marked by the Home Server's media segments (the Intro Skipper plugin). It is Focused while the Player OSD is hidden or on the seek bar, so OK jumps past the Intro.
_Avoid_: Skip opening, skip credits

**Scrubbing**:
Moving through a Title fast in the Player OSD, with the picture paused: Fast-forward or Rewind starts it and pressing again goes faster (three speeds); holding Left or Right does it until let go, speeding up the longer it's held (2x after 2 seconds, 3x after 5). A Trickplay Preview shows where it will land. Letting go, OK or Play jumps to the spot; Back cancels.
_Avoid_: Trickplay, seeking (one jump by the Skip Length)

**Skip Length**:
How far one press of Left or Right, the back and forward buttons, or Instant Replay jumps in the Player: 10, 15 or 30 seconds, per Viewer, in Playback & Home › Playback & quality.
_Avoid_: Seek length, skip interval

**Trickplay Preview**:
The small picture over the seek bar while seeking or Scrubbing, from the thumbnails Jellyfin makes when trickplay image extraction is on for a library.
_Avoid_: Thumbnail scrubbing, BIF

**Track Picker**:
The panel during playback for choosing subtitles, the audio track or a chapter, and for Stream info. * or holding OK on a Roku TV opens it at Options; a Player OSD chip opens its own list. A track choice is remembered for the Show (or Film) per Viewer.
_Avoid_: Language menu, options menu

**Chapters List**:
The Track Picker's list of a Title's chapters (from the chapters Jellyfin reads from the file), each with its start time, the one playing ticked. Picking one jumps to its start. Offered only when the Title has chapters; the seek bar has no marks for them.
_Avoid_: Chapter marks, chapter menu, bookmarks

**Up Next Prompt**:
A small card at the bottom right that offers to play the following episode: its picture with the countdown as a bar filling along the bottom, then its name. It comes up when the end credits (the Outro segment) start, or 25 seconds before the end when the Home Server doesn't know where they are.
_Avoid_: Autoplay screen, Up Next Card

### Requests

**Seerr**:
The Household's separate request app, which adds Titles to the Home Server when someone asks for them. Each Viewer signs in to it with their own Jellyfin account. See ADR 0006.
_Avoid_: Jellyseerr, Overseerr

**Request**:
A Viewer asking Seerr to add a Requestable Film, or some or all seasons of a Show, in their own name. A declined Request returns the Title to Requestable.
_Avoid_: Order, download, add

**Discover**:
The main screen for browsing Titles that aren't on the Home Server yet, to Request them. A Films | Shows switch (each Viewer's last choice is kept), a Hero rotating through the Top 10 with Request and Details, then Rows: On its way (while the Viewer has Requests in flight), Top 10 to request this week, Trending, Popular, Coming soon, Top rated, Critically acclaimed and Hidden gems, each ending in See all. Then Explore Rows: Streaming services, Genres, Studios (Films) or Networks (Shows), Decades and Languages, each opening a Discover category. Arriving Titles carry an On its way badge and Shows partly on the server Some seasons; Titles all on the server are left out. Child Viewers don't get it; without Seerr it says what's missing (Set up Seerr, Sign in, or Try again). Search, before anything is typed, keeps a light version: Trending to request and Coming soon.
_Avoid_: Requests screen, Explore, Discover grid

**Discover category**:
What an Explore chip on Discover opens: a Hero for the Focused title and Rows for one streaming service, genre, studio, network, decade or language, each Row ending in See all.
_Avoid_: Discover screen, category page

**Brand Tile**:
A streaming service, network or studio in Discover's Explore Rows, shown by its own white wordmark centred on a wide tile (never an app icon). It opens that Discover category. When there's no logo, the name shows instead. Genres, Decades and Languages are Genre tiles of the same size.
_Avoid_: Logo (that's a Title's), Card (that's a Title), chip, pill

**Genre tile**:
A tile with no artwork, a gradient from the Accent into the Theme's secondary color with its name at the bottom left: Discover's Genres, Decades and Languages, and Home's Moods. Flat with High contrast.
_Avoid_: Chip, mood chip, Brand Tile (that has a wordmark)

**See all**:
The last Card of a Discover Row: it opens every Title of that Row as a poster grid, loading 20 more as you move down, with a Popular, Newest or Top rated sort where Seerr can sort that list.
_Avoid_: View all, More

**Request Details**:
The screen for one Requestable or Arriving Title, laid out like Detail: Request in place of Play (it opens the Request Sheet), season pills for Shows, the Request Status once it's requested, Watch when part of it is on the Home Server, Report a problem, More in this collection for a Film in a collection, and More like this. Titles that are all on the Home Server open their Detail instead.
_Avoid_: Request panel, request dialog

**Request Sheet**:
The panel at the right that Request opens: seasons for a Show, HD or 4K when 4K is on offer, how many Requests the Viewer has left, and for those allowed, the server, quality profile and folder. One Request button at the bottom sends it.
_Avoid_: Request dialog, request modal

**Just Arrived**:
The Row on Home with every Title, or new episode, that became Available since the Viewer last opened the app. The Viewer's own Requests are marked "you asked for it" and stay until played (or for 14 days); when one arrives, Matinee announces it with a Toast, never during playback. It replaces the Ready to watch and Recently added Rows. Below Just Arrived and On its way, Next Up, Picked for you and Highly rated are optional Rows, turned on in Playback & Home.
_Avoid_: Ready to watch, Recently added, new, available requests

**On its way**:
A Viewer's own Requests that haven't arrived yet, as a Row on Home beside Just Arrived and as a screen from the Profile Menu with a progress bar for each. Each says where it stands, in the same words in both places: "Waiting for Approval", "Looking for a download", "Downloading", or why its download is stuck ("Stalled", "Download failed"). All of it comes from Seerr, never from Radarr or Sonarr (ADR 0006). Choosing one opens its Request Details. It replaces the My requests screen; Approve and Decline are in the Admin Area's Approvals, and arrived Titles move to Just Arrived.
_Avoid_: My requests, Downloads, request queue

**Request Status**:
Where a Title stands in Seerr: Not requested, Pending approval, Downloading, Partly available or Available.
_Avoid_: Download state

**Radarr**:
The Household's separate app that downloads and organizes Films. Matinee reaches it only from the Admin Area.
_Avoid_: Movie Seerr, downloader

**Sonarr**:
The Household's separate app that downloads and organizes Shows. Matinee reaches it only from the Admin Area.
_Avoid_: TV Seerr, downloader

### Viewer choices and connecting

**Playback & Home**:
The Profile Menu item, and its screen, for a Viewer's own choices that aren't Theme or Accessibility settings: Playback & quality (bitrate, Direct play, the next episode, Skip intros, Still watching?), Auto-play & trailers (Trailer Previews, Trailer sound, Auto-play), Subtitles, which Rows show on Home and in what order, and Requests (the Viewer's own Seerr sign-in). Portrait posters stay in Theme & accessibility. It replaces the Settings screen; settings that belong to the whole TV are in the Admin Area, and Servers & services becomes its Services.
_Avoid_: Settings, preferences, options

**Connect**:
The screen for choosing a Home Server, by Server Discovery, by address or by Quick Connect.
_Avoid_: Server picker, login

**Server Discovery**:
Finding Jellyfin servers on the home network automatically.
_Avoid_: Scan, auto-detect

**Away address**:
A second address for one Home Server, for when the TV is outside that server's home network. It is never used for another server. The Admin adds it in Services with Phone Link.
_Avoid_: Fallback server, backup server

**Quick Connect**:
Jellyfin's sign-in method where the TV shows a short code and the Viewer approves it on a phone or another signed-in device, so nobody types a password with the remote.
_Avoid_: Pairing, device code, login code
