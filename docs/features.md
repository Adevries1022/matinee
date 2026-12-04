# Matinee features and remote controls

Everything Matinee does, screen by screen. For installing and first-time setup, see the [README](../README.md).

## Features

### Watching
- **Header menu:** the row at the top of Home, Search, Films, Shows and Discover: the Matinee mark (the word Matinee in your Accent and your Theme's title font), then Home, Search, Films, Shows and Discover (not for Child Viewers), with your profile button at the right. The screen you're on is underlined in your Accent. Up from the top of a screen moves into it. For this TV's Admin, the profile button shows how many Requests wait for Approval.
- **Profile Menu:** the profile button opens it: Theme & accessibility, Playback & Home, On its way (your own Requests; while Seerr is set up), Admin Area (for this TV's Admin only, with the number of Requests waiting for Approval) and Switch Viewer. The Watchlist is on Home, Films and Shows.
- **Home:** built to help you find something to watch, not just list the library. At the top, the **Spotlight** takes turns showing up to five picks, each with a short eyebrow (spaced capitals in your Accent) saying why it's there: Up Next (what you're in the middle of, else the next episode of a show you follow, else something unwatched), one Picked for you (Jellyfin's suggestions), one Just arrived, one Hidden gem and one Trending title that isn't on your server yet (with Request). Left and Right past its buttons move between the picks. It moves on by itself every 10 seconds while its buttons are Focused, but holds still during a Trailer Preview, with Reduce motion, or with Auto-play on, and stops once you move through the picks yourself. OK or Play pressed just as it moves on goes to the pick you were looking at. Moving down into the Rows, the Rows lift up to meet you and the Hero follows the Focused Card instead, a moment after you stop on it: its artwork, title, details and story, with the Row's name as the eyebrow and no buttons. Back on the buttons, the Spotlight returns. Each pick has Resume or Play ("Play episode 10" for a new episode, Request for a title that isn't here) and Details (Episodes for a show). Its Trailer Preview and Auto-play run only while its buttons are Focused. Optionally, staying on it starts it: turn on "Start a title you stay on" in Playback & Home › Auto-play & trailers (off by default) and it plays when its trailer ends, or after 12 seconds if it has none, with a "Starting in 5" countdown first. The Rows below are Continue watching; **Because you watched** (the title you finished most recently: similar titles on your server, then Seerr's recommendations that aren't, marked Arriving when they're on their way); **Trending this week** (from Seerr: the ones on your server first, then the rest, marked Arriving when they're on their way); Just arrived (your own Requests that arrived, marked "You asked for it", then everything added since you last opened Matinee, or in the last day); **Hidden gems on your server** (rated 7.5 or higher, not started, added over a month ago); **Browse by mood** (Edge of your seat, Feel-good, Mind-bending, True stories, Big adventures, Family night: gradient tiles in your Accent, each opening the films and shows in a set of genres, best rated first); **Coming soon** (from Seerr: films and shows not out yet, marked with the day they come out, so you can request them ahead). Row Cards are wide, with the title's logo at the bottom left (or its name) and a progress bar on ones you've started; On its way (your Requests that haven't arrived, each marked "Waiting for Approval", "Looking for a download", "Downloading" with a progress bar, or why its download is stuck; needs Seerr) and Watchlist. Next up, Picked for you, Highly rated and Collections are off until you turn them on. Show, hide and reorder them in Playback & Home › Home. Home asks for three Rows at a time, top first, and shows as soon as the Spotlight and the first two Rows are in; the rest fill in below, so entry-level Rokus aren't swamped.
- **Films and Shows:** every film or show from all your libraries, as a grid of posters, eight to a row (the title shows in text only until a poster loads), each with its year and runtime (or seasons) under it. An Accent dot marks the ones you haven't watched. A bar under the Header menu shows how many titles match and has chips: **Sort** (Recently added, A
- **Details:** seasons and episodes for shows, More like this for films, as posters (similar titles from your library, then Seerr's recommendations you can request), and buttons for Watchlist, Start over (a movie you've started), Trailer and … (Title Options). There is no back pill: Back leaves Details. A movie's meta line says when it would end if you started it now ("Ends at 10:42 PM", from where you left off), following the TV's 12- or 24-hour clock.
- **Title Options:** hold OK on any title (a Card in a Row, an episode, a search result), or press *, for a short list of actions: Play from the start, Remove from Continue watching, Mark watched or unwatched, Add to or Remove from Watchlist, and Go to the show for an episode. On a Seerr title it offers Request, which opens the Request Sheet, Add to or Remove from Watchlist (while you're signed in to Seerr), and Request details. More on Details opens the same list for the title on screen. Marking a whole show or season watched asks first. A short message at the bottom confirms each change.
- **Remove from Continue watching:** in Title Options on a Continue watching Card. With the [DiscontinueWatching](https://github.com/jon4hz/jellyfin-plugin-discontinue-watching) plugin on the server, the title is hidden and keeps your place, and playing it again brings it back. Without the plugin, Matinee asks first and then clears where you stopped.
- **Ratings:** the Spotlight, the Hero on Discover categories and Details show IMDb and Rotten Tomatoes scores. Rotten Tomatoes comes from Jellyfin when its OMDb plugin has filled it in; IMDb, and Rotten Tomatoes for series, come from Seerr while you're signed in to it. When neither is known, TMDB's score shows instead. Each score has its source's mark, always in the order IMDb, Rotten Tomatoes. The scores wait up to 1.5 seconds for Seerr, so they appear once and never change source on screen.
- **Collections:** a collection (a Jellyfin BoxSet, such as a film series) opens its own page, laid out like Details, with its films and shows in a Row.
- **Watchlist:** films and shows to come back to, whether or not they're on your server yet. The ones on your server are your Jellyfin Favorites, so they're the same in every Jellyfin app. The ones that aren't are in your own Seerr watchlist (while you're signed in to Seerr), with their Request Status on the Card. When one arrives on the server, Home moves it into your Favorites the next time it loads the Watchlist Row. Add or remove a title with the Watchlist button on Details and Request Details, or from Title Options. It's a Row on Home, and a chip on Films and Shows. Taking a title off the Watchlist removes the Favorite everywhere.
- **Search:** a search bar across the top, keys on the left (Roku's own voice keyboard in Matinee's colours, drawn as bare letters with only the Focused key solid: A to Z seven to a row with - and ', a column at the right with Delete and 123, which swaps in 0 to 9 and a few symbols, and Space, Clear and Search pills below) and results on the right. Clear empties the search; Search moves to the results. It finds titles by name as you type, in one list: titles on your Home Server first, then ones on their way and ones you can request, each marked Available, Arriving or Requestable. Before you type, your last five Recent searches sit under the keys, each with a clock; pick one to search for it again. Once you type, up to three Suggestions take their place and finish the title you're typing, and the top one shows faintly in the search bar. Pick one to jump to its results. Each Viewer has their own Recent searches, kept on the TV; a search is kept when you press Search, pick a Suggestion or open a result. To search by voice, hold the mic button on a voice remote while you're on the keys (the search bar lights up then) and say a title; it goes into Matinee's search, not Roku's. Back clears what you've typed. There are no hints on the page; a note above the results appears only when Search can't cover everything: when Seerr is down or you're not signed in to it, it says the results are only from your Home Server. Before you type, Search shows Trending to request and Coming soon (with Seerr), or popular titles from your Home Server (without it).
- **Player:** Matinee's own controls, in three rows. At the top, the title and chips for Subtitles ("Subtitles · English"), Audio ("Audio · English 5.1"), Chapters (only when the title has chapters) and Stream info, with when it will end ("Ends at 10:42 PM") under them. In the middle, the seek bar. At the bottom, back, play/pause and forward buttons (and Next episode during a show) and the chapter's name. The controls open on the seek bar; Up and Down move between the rows, Left and Right along one. Chapters opens a list of the chapters with their start times; pick one to jump there. How far Left/Right, the buttons and Instant Replay jump is the **Skip length** (10, 15 or 30 seconds) in Playback & Home › Playback & quality. A countdown near the end of an episode offers the next one. Picture-based subtitles (like PGS) are burned in by the server.
- **Subtitles and audio for each Show:** what you choose in the Player is remembered for that Show (or Film), per Viewer, and used for its other episodes, even after Matinee restarts. The top of the Player then says "remembered for this Show".
- **Stream info:** in the Player's subtitle and audio panel: whether it's playing directly or converted by your Home Server, the picture (codec, resolution, HDR), the sound, the subtitles and the file's bitrate.
- **Plays what your Roku can play:** Matinee tells Jellyfin exactly which video and audio formats this Roku handles (10-bit H.264 never, HEVC 10-bit, AV1, DTS and TrueHD only when it can, surround AAC as stereo), so the server converts only what it must, often just the sound. Jumping far ahead in a converted video restarts the conversion at the new spot. When the Roku can't play a file itself (it reads the wrong length, as some large MKV files make it, or it doesn't start, fails, or stops long before the end), Matinee carries on from the same spot with the server repackaging the file, and if that fails too, converting it.
- **Subtitles:** a forced track in the language you're listening to (signs and foreign dialogue) turns on by itself. Matinee follows the Roku's own captions setting, and turning captions on or off from Roku's * menu picks or clears a subtitle. **Subtitle timing**, in the subtitle choices, moves text subtitles earlier or later in half-second steps; applying it reloads the video at the same spot.
- **Still watching?** After three episodes in a row with no button pressed, Matinee asks before starting the next one (turn it off in Playback & Home › Playback & quality).
- **Skip intro:** during an episode's intro, a Skip intro button shows at the bottom right; OK jumps past the intro. When the end credits start, the Up next countdown comes up (or 25 seconds before the end when the server doesn't know where the credits are). Turn on "Skip intros automatically" in Playback & Home › Playback & quality to skip without a press (the first episode you start still plays its intro). Both need the [Intro Skipper](https://github.com/intro-skipper/intro-skipper) plugin, or another plugin that fills in Jellyfin's media segments.
- **Find subtitles:** at the bottom of the Subtitles list, "Find English subtitles…" (in your preferred subtitle language) searches Jellyfin's subtitle plugins for the playing title. Pick a result and Jellyfin saves it next to the video, then playback picks up where it was with the new subtitles on. This needs a subtitle plugin on the server, such as Open Subtitles (Dashboard › Plugins › Catalog, then your opensubtitles.com sign-in in its settings), and a Jellyfin account that is allowed to manage subtitles.
- **Trailer Preview:** stay on the Spotlight's buttons on Home for about 5 seconds and its trailer plays behind it, shifted right so you can see it clearly, with sound (turn Trailer sound off in Playback & Home › Auto-play & trailers to start them muted). The header fades out while it plays.

### Requests and downloads
- **Discover** is the last tab in the Header menu, for browsing films and shows that aren't on your Home Server yet. Child Viewers (whose Seerr account can't request) don't get it. Matinee finds Seerr by itself: until the Admin enters an address, it looks on port 5055 of the Jellyfin machine, then at seerr.home, seerr.lan, seerr.local and seerr, and keeps the first that answers. If the TV later can't look up Seerr's name, Matinee goes through the Jellyfin machine's address instead. Each person signs in to Seerr with their Jellyfin account (in Playback & Home › Requests), so requests are in their name. Without Seerr, Discover says so: Set up Seerr (asks for the Admin PIN, then opens Admin Area › Services), Sign in to Seerr, or, when Seerr doesn't answer, Try again. At the top, a Films | Shows switch (Matinee remembers your choice) and a Hero that rotates every 10 seconds through the top five of the week, with Request and Details. Its details line has the year, certificate, runtime (films) or seasons (shows), first genre and scores, from Seerr; it waits up to 3 seconds for them so the line is drawn once. Below: On its way (your own Requests with their progress, while you have any), Top 10 to request this week (big outlined numbers tucked behind the posters), Trending, Popular, Coming soon (with release dates; titles on your Watchlist say so), Top rated, Critically acclaimed and Hidden gems. Titles already on your Home Server are left out; ones on their way say On its way, and shows partly on the server say Some seasons. Each Row ends in See all, a poster grid of the whole list that loads 20 more as you move down, sorted Popular, Newest or Top rated. Then Explore Rows: Streaming services (Netflix, Prime Video, Disney+ and others in Seerr's region), Genres, Studios (A24, Pixar, Studio Ghibli...) or Networks (HBO, AMC, FX...), Decades and Languages (Anime, Korean, Japanese, Spanish, French, Hindi). Streaming services, studios and networks are Brand Tiles: their white wordmark centred on a wide tile, or their name when there is no logo; genres, decades and languages are gradient tiles of the same size, in your Accent, with their names at the bottom left. Each opens a Discover category with a Hero for the Focused title. A streaming service's page is browsed like that service: popular, new and top rated shows and films, then Rows by genre, all on that service. A genre opens popular, new, top rated and coming soon titles, mixed with Rows of that genre on each streaming service and by decade. A studio, network, decade or language opens popular, new, top rated, coming soon and hidden gems. Rows Seerr has too few titles for are left out, and no title shows twice. OK on a title opens its Request Details: artwork, scores, the story and a Request button (Request on the Hero opens the Request Sheet straight away), with season pills and an Episodes Row for shows, More in this collection for a film in a series of films, and More like this below. Once it's requested, the Request Status shows where the button was.
- **On its way** is in the Profile Menu, and the On its way Row on Home shows the same Requests. It lists your own requests that haven't arrived yet, newest first, each marked the same way as on Home: "Waiting for Approval", "Looking for a download", "Downloading 42%" with a progress bar, or why its download is stuck ("Stalled", "Download failed", "Queued"). It all comes from Seerr, so it works without Radarr or Sonarr. OK opens the title's Request Details. Once a title arrives it moves to Just arrived on Home.
- **Approve and decline** are in the Admin Area's Approvals (see below), for this TV's Admin when their Seerr account can manage requests.
- **Just arrived:** when one of your requests arrives on the server, a message says so on whatever screen you're on (after the video, if you're watching one), and the title waits at the front of Just arrived on Home until you play it (or for 14 days).
- **Report a problem:** on Request Details for a title that's on the server, report a video, audio or subtitle problem (for a show, with the season and episode) to whoever runs Seerr. Needs a Seerr account that can report issues.
- **Request** opens the request sheet at the right: for a show, the seasons (all, the rest, or any of them; seasons already there are checked), **HD or 4K** (only when "Show 4K requests" is on and Seerr has a 4K server for that kind of title), how many requests you have left this week, and, for people who can, the server, quality profile and folder. "Request the collection" on a film lists the films in its collection to request together.
- **Radarr and Sonarr** can be set up from Seerr: in the Admin Area's Services, Change or Add opens the Services screen, where on Seerr the Admin, if their Seerr account can manage Seerr's settings, picks "Set up from Seerr". Matinee copies the address and API key Seerr uses and keeps the first address that answers from the TV. While Seerr is signed in, Radarr and Sonarr aren't listed on the Services screen until they're set up. They're optional: On its way shows download progress through Seerr without them, and the Admin Area's Downloads needs them. They're listed for typing in by hand when Seerr isn't signed in or couldn't set them up.

### Admin and Viewers
- **The Admin** is the Jellyfin administrator who set up this TV (the first to sign in on a Home Server). At the end of Setup they choose a 4-digit **Admin PIN** for this TV. On a TV that had Matinee before, the first Jellyfin administrator to open the Admin Area becomes the Admin and chooses one then. Other Jellyfin administrators are ordinary Viewers here. Matinee keeps only a salted hash of the PIN, never the PIN.
- **Admin PIN:** a number pad on screen; the remote's number buttons work too where Roku sends them, and Instant Replay deletes a digit. A wrong PIN shakes the boxes and says how many tries are left. After 5 wrong PINs in a row comes a 60-second **PIN Pause**: the pad dims until it ends, and everyone else can keep watching. **Forgot the PIN?** shows a Quick Connect code; once the Admin approves it on their phone, the TV asks for a new PIN.
- **Admin Area**, from the Profile Menu after the PIN. Leaving locks it again. Four sections:
  - **Approvals:** Requests waiting for Approval, oldest first, with the poster, what it is, and who asked when. Approve (Focused) or Decline (asks first; the title goes back to Requestable).
  - **Downloads** (needs Radarr or Sonarr): what's downloading, with progress and why one is stuck. A stuck download offers **Try another copy** (drops it, blocks that release and searches for another); every download offers **Remove** (asks first; also removes it from the download client). Free space at the top right and what's coming up this week below. It refreshes on the interval set on the Services screen (Radarr or Sonarr's Refresh every).
  - **Services:** the home and away addresses, Seerr, Radarr, Sonarr and TMDB with a status dot and how fast each answered. Test checks again. Change or Add on the home address or Seerr opens the Services screen; on the away address, Radarr, Sonarr or TMDB it opens **Phone Link**. TMDB is optional and takes only an API key (free with a TMDB account, from themoviedb.org › Settings › API; the API key or the read access token both work): with it, titles that aren't on your Home Server show their own logo instead of their name in the Discover Hero and wide Cards, Search results and Request Details. Without it they keep their names.
- **Phone Link** hands a long value from the Admin's phone to the TV, so nobody types it with the remote. The TV shows an address such as `http://192.168.1.50:8888/?c=483127` to open on a phone on the same home Wi-Fi (there's no QR code). The TV serves that page itself, only while Phone Link is open, and only to requests carrying that one-time code, which is new each time Phone Link opens and works for 10 minutes. After 20 wrong codes it stops and offers Start again.
  - **Radarr or Sonarr:** the phone page asks for the address and the API key ("In Radarr › Settings › General, copy the API key."). Adding one first asks Seerr, as Set up from Seerr does: if Seerr's address and key answer from the TV, they're saved straight away and the phone isn't needed. Otherwise an address that answers (one Seerr knows, or port 7878 or 8989 on the Home Server) is filled in on the phone page, and Change fills in the address in use.
  - **Away-from-home address:** the phone page asks only for the address.
  - The phone page says "Type the address first." or "Paste the API key first." when something's missing, then "Sent to the TV", with Change what I sent. The TV tests what arrived (Radarr's or Sonarr's status with the key, or Jellyfin for the away address, which must be the same server; https is tried first when no http:// or https:// was typed) and saves it only if it answers. Otherwise it says why, and the phone can send again. An away address the TV can't reach from home can be saved anyway, since some routers don't allow that.
  - Back, Cancel or Done closes the page on the network straight away.
  - **Viewers on this TV:** everyone in the Household. Shown here decides who appears on Who's watching (the Admin always does; by default, whoever has signed in on this TV). Forget sign-in signs a Viewer out of this TV. Below: Add Viewer and Change Admin PIN (current PIN, new PIN, new PIN again), then two switches: Always ask who's watching, and PIN to switch to the Admin (off by default; when it's on, picking the Admin on Who's watching asks for the Admin PIN; the Admin Area always asks).

### Playback & Home
Each Viewer's own choices, from the Profile Menu. Themes, Accents, text size and Portrait posters are in Theme & accessibility; the whole TV's services are in the Admin Area.

- **Themes:** six, each a whole look rather than a color swap: Midnight (navy with an indigo glow, Space Grotesk titles), OLED Black (true black and silver, condensed titles in capitals, sharp corners), Slate (blue-grey steel, Space Grotesk, small corners), Forest (moss and pine with cream text, serif titles, soft corners), Ember (charcoal with a coal-red glow, serif titles) and Dusk (violet to plum, condensed titles, pill-shaped buttons). Each has its own Accent and two others chosen to suit it; an Accent picked under another Theme falls back to the new Theme's own. Body text is Inter in every Theme. High contrast replaces all of it with black, white and yellow.
- **Focus and motion:** the Focused Card lifts, casts a soft shadow and glows faintly in your Accent, with a thin edge (no ring, except with High contrast); the other Cards are a little dimmer, and every Row title but the current one is muted. Wide Cards, Search results and the Hero show the title's own logo in place of its name when Jellyfin has one (or, for titles not on your Home Server, when TMDB has one and the Admin added a TMDB key). Only the Focused button is solid, with the same soft glow. Rows glide under a fixed spot at the left, and the Header menu tucks away once you move below the first Row. On Home, Discover and its categories, moving from the Hero's buttons into the Rows lifts the Rows and the Hero text up (Discover's Films | Shows switch tucks away too); back on the buttons they settle again. Side panels (Options, the Request Sheet, the Profile Menu) are tinted and partly see-through. On capable TVs new screens slide in; entry-level TVs (an older graphics system, or short of memory) skip that and use shorter fades; Reduce motion turns all of it off.

| Section | What's there |
|---|---|
| Playback & quality | Bitrate, Direct play, playing the next episode automatically, Skip intros automatically, Skip length (10, 15 or 30 seconds), Ask if you're still watching |
| Auto-play & trailers | Trailer previews on Home, Trailer sound, Start a title you stay on |
| Subtitles | On, off or the server's default, and a preferred language |
| Home | Show, hide and reorder Home's Rows (Continue watching, Because you watched, Trending this week, Just arrived, Hidden gems, Browse by mood, Coming soon, On its way, Watchlist, Next up, Picked for you, Highly rated, Collections), Reset to default. Trending this week, Coming soon and On its way need Seerr |
| Requests | Your own Seerr sign-in: OK signs in with your Jellyfin account, or signs out |

The Matinee version and Roku model are at the bottom left.

### Servers and sign-ins
- **Connect** finds servers on your network, takes a typed address, or signs you in with Quick Connect on the server you highlighted or entered.
- Sign-ins are saved separately for each server. The Admin forgets one in Viewers on this TV.
- **Who's watching?** shows the Viewers the Admin picks, with a lock on the Admin if they turned on PIN to switch to the Admin (then switching to them needs the Admin PIN), then **Add Viewer**: the new Viewer enters the code shown in Quick Connect on their phone, once (or uses a username and password). It opens at start when more than one Viewer is shown, or every time if the Admin turned on "Always ask who's watching".
- An **away address** belongs to one server and is tried at start when that server's main address doesn't answer.
- After an Administrator first signs in to a server, an optional step offers to set up the other services, then they choose the Admin PIN.

## Remote controls

### Getting around
| Where | Button | What it does |
|---|---|---|
| Home | Up from the Spotlight's buttons | Moves into the Header menu |
| Films, Shows | Up from the chips | Moves into the Header menu |
| Search | Up from the search bar | Moves into the Header menu |
| Header menu | Left / Right, then OK | Goes to that screen, or opens the Profile Menu from the profile button |
| Header menu | Down or Back | Returns to the screen |
| Profile Menu | Up / Down, then OK | Goes there |
| Profile Menu | Back or Left | Closes it |
| Most screens | Back | Goes back. From Who's watching at start, exits Matinee |
| Home, on the Spotlight's buttons | Back | Moves into the Header menu. Back again exits Matinee |

### Home
| Where | Button | What it does |
|---|---|---|
| Any Row | OK | Opens details. Play on the remote plays it, picking up where you left off (on a collection or mood page too) |
| Any Row or Search result | Hold OK, or * | Opens Title Options |
| Details, on a button | * | Opens Title Options for the title |
| Details, on an episode | Hold OK, or * | Opens Title Options for that episode |
| First Row | Up | Moves to the Spotlight's buttons |
| Spotlight's buttons | Up | Moves into the Header menu |
| Spotlight's buttons | Left on the first / Right on the last | The previous or next pick |
| Browse by mood | OK | Opens that mood's films and shows |
| Any Row or button | Play | Turns a playing Trailer Preview's sound on or off. With none playing, plays the Focused Card, or the Spotlight's title from its buttons |
| Rows, away from the first Card | Back | Jumps to the first Card |

### Films and Shows
| Where | Button | What it does |
|---|---|---|
| A poster | OK | Opens its Details (Request Details for an Arriving title) |
| A poster | Play | Plays it, picking up where you left off (a show plays its next episode) |
| A poster | Hold OK, or * | Opens Title Options |
| Top row of posters | Up | Moves to the chips |
| Away from the first poster | Back | Jumps to the first poster; Back again goes to Home |
| Chips | Left / Right | Moves between Sort, Genre, Unwatched, Arriving and Watchlist |
| Sort or Genre chip | OK | Changes to the next sort, or the next genre |
| Unwatched, Arriving or Watchlist chip | OK | Turns that filter on or off |
| Chips | Up / Down / Back | Moves into the Header menu / to the posters / goes back to Home |

### Other screens
| Where | Button | What it does |
|---|---|---|
| Details | Up / Down | Moves between the buttons, seasons and Cards |
| Details or Request Details, on Watchlist | OK | Adds the title to your Watchlist, or takes it off |
| Details, on the seasons | Left / Right | Shows another season |
| Details, on a button | Play | Plays or resumes |
| Search, on the keys | OK | Types the letter or a space, deletes one (Delete, hold to keep deleting), swaps letters and numbers (123 / ABC), empties the search (Clear) or moves to the results (Search) |
| Search, on the keys | Up from the top row | Moves to the Header menu |
| Search, on the keys | Right past the last column | Moves to the results, or to Trending and Coming soon before you type |
| Search, before you type | OK on a title / Left or Up from the first Row / Back | Opens Request Details / returns to the keys or the Header menu / jumps to the first Card, then returns to the keys |
| Discover, on Films and Shows | Left/Right, OK / Down / Up | Picks one and loads it / moves to the Hero's buttons / opens the Header menu |
| Discover, on the Hero | Left/Right, OK / Down / Up | Request (opens the Request Sheet) or Details / moves to the Rows / moves to Films and Shows |
| Discover, on the Rows | OK on a title / on See all / on an Explore chip | Opens Request Details / opens the poster grid / opens that Discover category |
| Discover, on the Rows | Up from the first Row / Back | Returns to the Hero / jumps to the first Card, then returns to the Hero |
| Discover category | OK / Back | Opens Request Details (See all opens the grid) / returns to Discover |
| See all | Up from the top row / OK on Popular, Newest or Top rated / Back | Moves to the sort / re-sorts the grid / jumps to the first poster, then returns |
| Search, on the keys | Instant Replay / Back | Deletes a letter / clears the search |
| Search, on the keys | Down from the pills | Moves to the Recent searches before you type, or to the Suggestions |
| Search, on the keys | Hold the mic button (voice remote) | Searches for what you say |
| Search, on a Suggestion or a Recent search | OK | Searches for it and moves to its results |
| Search, on the Suggestions or Recent searches | Up from the first, or Back | Returns to the keys |
| Search, in the results | OK / Hold OK, or * | Opens Detail for an available title, or Request Details for one you can ask for / opens Title Options |
| Search, in the results | Left or Back / Up from the first | Returns to the keys / moves to the Header menu |
| Admin Area, on the sections | Up / Down | Shows another section. Up from Approvals moves to Leave Admin Area |
| Admin Area, on the sections | Right or OK / Back | Goes into the section / leaves the Admin Area |
| Admin Area, in a section | Up / Down, Left / Right, then OK | Moves between rows and their buttons, then presses one. Left from the first button returns to the sections |
| Admin Area, in a section | Back | Returns to the sections |
| Phone Link | Left / Right, then OK | Picks Cancel, Done, Start again or Save it anyway |
| Phone Link | Back | Closes Phone Link and the page on the network |
| Admin PIN | Arrows, then OK, or the remote's number buttons | Types a digit; Delete (or Instant Replay) removes one |
| Admin PIN | Left from the pad | Moves to Forgot the PIN? (and Switch Viewer) |
| Admin PIN, Forgot the PIN? | Back, or OK on Back to the PIN | Returns to the PIN |
| Admin PIN | Back | Goes back without the PIN |
| Playback & Home | Right or OK / Left or Back | Goes into a section / back out. Back on the sections goes to Home |
| Playback & Home, on a value | OK | Changes it to the next choice, or turns it on or off |
| Playback & Home › Home, on a Row | OK / Rewind or Fast-forward | Shows or hides it / moves it up or down |
| Playback & Home › Requests | OK | Signs you in to Seerr, or out |
| Services (from the Admin Area) | Up / Down, then Right or OK | Picks a service, then goes into its panel. Left or Up from the first reaches the back pill; Back returns to the Admin Area |
| Services, in a panel | OK on a field / a tile | Opens the keyboard / changes it to the next choice. Save keeps it |
| Who's watching? | Left / Right, then OK | Picks a Viewer (the Admin asks for the Admin PIN, if that's on), or Add Viewer |
| Who's watching? | * | Changes server (anyone can) |
| Connect | Right or OK / Left or Back | Goes into a method / back to the list |
| Connect, on the list of methods | Back | Cancels if you opened it from inside Matinee; otherwise exits |
| Sign in | OK or Play | Uses a password instead of the code |
| Keyboard | Play, or Down then OK | Done |
| Keyboard | Back | Cancels |

### Playing
| Where | Button | What it does |
|---|---|---|
| Controls hidden | OK, Up or Down | Shows the controls, on the seek bar. They hide again after 5 seconds while playing |
| Controls hidden, or on the seek bar | Left / Right | Back or forward by the Skip length (10 seconds unless changed). Presses add up before the jump. Hold to scrub |
| Controls showing | Up / Down | Moves between the top chips, the seek bar and the buttons |
| Top chips or buttons | Left / Right | Moves along the row |
| On the seek bar | OK | Pauses or resumes |
| On a top chip | OK | Opens Subtitles, Audio, Chapters or Stream info |
| On a button | OK | Back or forward by the Skip length, pause or resume, or Next episode |
| Chapters | OK on a chapter | Jumps to its start |
| Anywhere | Play/Pause | Pauses or resumes |
| Anywhere | Rewind / Fast-forward | Scrubs back or forward. Press again for 4×, 15× and 60×; OK jumps there, Back cancels |
| Anywhere | Instant Replay | Back by the Skip length |
| Anywhere | * or hold OK | Opens Options: Subtitles, Audio, Chapters (when the title has them) and Stream info. Roku TVs keep * for their own picture and sound menu during video, so hold OK there. The first video on a Roku TV says so |
| Subtitle or audio choices | OK | Chooses |
| Subtitles, Audio, Chapters or Stream info | Back or Left | Returns to Options, or closes if opened from a top chip |
| Options | Back, Left or * | Closes |
| Find subtitles | OK on a result | Downloads it and turns it on |
| Find subtitles | Back or Left | Returns to the subtitle choices |
| Skip intro showing | OK | Jumps past the intro (Play/Pause still pauses) |
| End-of-episode countdown | OK or Play | Plays the next episode now |
| End-of-episode countdown | Back | Keeps watching |
| Still watching? | OK on Continue watching or Stop | Plays the next episode, or leaves the Player. Back also leaves |
| Subtitle timing | Left / Right, then OK | Earlier or later by half a second, then applies. Back cancels |
| Anywhere else | Back | Stops and leaves the Player |

## Limits
- **Self-signed certificates** are accepted for API calls only, and are allowed by default (turn "Allow self-signed certificates" off on Connect to refuse them). The Roku loads video and artwork itself, so those need a certificate it trusts.
- **Trailers** are only those stored on your Jellyfin server; online trailer links aren't played. Trailarr can download trailers for your library.
- **Downloads can't be paused**, because Radarr and Sonarr can't pause them. Removing one also removes it from the download client.
- **The Admin PIN doesn't lock everything:** anyone can still change the server from Who's watching.
- **Remote number buttons** on the Admin PIN only work where Roku passes them to apps; the on-screen pad always works.
- **Phone Link** needs the phone on the same network as the TV, and a browser that opens plain `http://` addresses ("HTTPS-only" modes block it). Wi-Fi with client isolation (guest networks) keeps the phone from reaching the TV.
- **View only:** which libraries are shown, Radarr and Sonarr's quality profile and root folder, and Seerr's auto-approve.
- The seek bar doesn't show what's buffered. Thumbnails show while seeking only when Jellyfin has made trickplay images for the library (Jellyfin 10.9 and newer).
- Subtitle size and style come from the Roku's own captions settings.

## Not yet
Music and Live TV.
