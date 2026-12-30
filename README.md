<p align="center"><img src="logo.png" width="128" alt="RAJAVUE logo"></p>

# RAJAVUE

RAJAVUE is a bring-your-own-sources media player for Android phones and Fire TV / Android TV.

**No content is included.** There are no channels, movies, or series built in. You add your own sources, such as your own IPTV login or playlist, Plex, Jellyfin/Emby, or Real-Debrid account, and RAJAVUE brings them together in one clean app.

Every source is optional. You only need one source to get started, and you can add more later.

## Contents

- [Download and install](#download-and-install)
- [First-time setup](#first-time-setup)
- [Add IPTV](#add-iptv)
- [Add Plex, Jellyfin, or Emby](#add-plex-jellyfin-or-emby)
- [Add Real-Debrid](#add-real-debrid)
- [Personal keys worth adding](#personal-keys-worth-adding)
- [How to use RAJAVUE](#how-to-use-rajavue)
- [Updates](#updates)
- [Troubleshooting](#troubleshooting)
- [Privacy](#privacy)
- [Frequently asked questions](#frequently-asked-questions)

---

## Download and install

Download the latest version here:

**[Download RAJAVUE](https://github.com/rajaworks26/rajavue/releases/latest)**

On that page, download the file ending in `.apk`, for example `rajavue-0.9.16.apk`.

### Android phone

1. Open the download link above in your phone browser.
2. Download the `.apk` file.
3. Open the downloaded file.
4. If Android asks, allow your browser or Files app to install apps. This is normal when installing an app outside the Play Store.
5. Tap **Install**, then open RAJAVUE.

When you install a newer version later, it installs over the old version and keeps your logins, profiles, history, and settings. Do not uninstall first, or you will lose your setup.

### Fire TV / Android TV

1. On your Fire TV, install the free **Downloader** app from the Amazon Appstore if you do not already have it.
2. Go to **Settings > My Fire TV > Developer options**.
3. Turn on **Install unknown apps** (or **Apps from unknown sources**) for Downloader.
4. Open Downloader and enter the RAJAVUE Downloader code:

   **5675968**

   That is `aftv.news/5675968`, which goes to the latest RAJAVUE release. You can also type the full release address instead: `https://github.com/rajaworks26/rajavue/releases/latest`
5. Download the `.apk` file, then choose **Install**.
6. Open RAJAVUE from your apps list.

Android and Fire TV may show a warning because RAJAVUE is installed directly instead of through an app store. That warning is normal for this kind of install. Only download RAJAVUE from the release link above.

---

## First-time setup

1. Open RAJAVUE.
2. You may see a **Who's watching?** screen. Pick a profile, add one, or skip it. Profiles are optional and can be set up later.
3. You may see a source picker asking what you want to add first, such as IPTV, Plex, Jellyfin/Emby, or Real-Debrid. Pick one, or choose **Skip for now**.
4. RAJAVUE also has a **Quick Guide** with simple swipe-through cards for first-time users. It appears on first launch. You can reopen it any time in **Settings > About > Quick guide**.
5. Add at least one source using the steps below, then let it sync. The first sync can take a few minutes if your library or playlist is large.

You do not need to add everything. Start with the one source you already have.

---

## Add IPTV

Go to **Settings > Add IPTV**. This opens **Playlists**. You can add **any number of playlists**, and every enabled playlist merges into Live, Movies, Series, and Search. Turning a playlist Off hides its channels and titles everywhere, including Recent, Favourites, Home, Search, Continue Watching and multiview, without deleting anything. Turn it back On to restore them.

Each playlist has its own name, on/off switch, last sync, channel and title counts, guide status, and error message. Turning a playlist off hides its channels and titles everywhere without deleting anything. Turn it back on and they return, with no resync needed if the data is still there.

Your login details are entered only inside the app on your device. They stay encrypted on your device. Never screenshot or share them. Playlist lists never show your provider address, username, password, MAC, or playlist link.

### Add a playlist

Tap one of the add choices at the bottom of the Playlists screen:

- **M3U link:** paste your playlist URL. Add an EPG URL if you have one, or RAJAVUE uses the guide link inside the playlist header when present. Tap **Save**.
- **Xtream Codes:** enter the server URL exactly as given, including the port if there is one, plus your username and password. Tap **Save**. Live channels, movies, and series split automatically, and the guide comes from the panel unless you add your own EPG URL. If the address you entered does not answer, RAJAVUE also tries https, the panel endpoint, and common panel ports by itself, and remembers what worked. You can also paste a full Xtream link as the server and RAJAVUE will use the server part of it.
- **Stalker portal:** enter the portal URL and MAC address exactly as given. Login and password are optional for some portals. Tap **Save**.
- **Add with phone (QR):** tap it and a QR code appears. Scan it with your phone camera on the same Wi-Fi, paste the playlist name, type, link or server, username, password or MAC in the phone browser, and tap **Send to RAJAVUE**. The playlist saves encrypted on the TV or phone app and syncs by itself. The code works once, expires in 10 minutes, and only works on your home Wi-Fi. Nothing goes to any outside service. This is the easy way to paste long links instead of typing with a TV remote.
- **Local file:** pick an `.m3u` file from your device. RAJAVUE copies it inside the app so it keeps working even if the original file moves. Use **Replace file** in that playlist later to re-import an updated copy. Picking the file saves and syncs it by itself.

Give each playlist a name you recognise, for example the country, the family member it belongs to, or the type of channels. If you leave the name blank, RAJAVUE uses a simple name like M3U 1 or Xtream 1.

There is one **Save** button. Save checks the details in the background, saves them encrypted on your device only when the check passes, then syncs automatically with a progress banner you can cancel. If the check fails, you get a clear error and your working saved details stay untouched. Changing only the name or the on/off switch saves at once with no resync. **Sync now** on a playlist refreshes it with its saved details, and **Delete** removes it.

### Manage playlists

- **Sync now** refreshes only that playlist and its guide, using its saved details.
- **Edit** changes its name, on/off state, login, link, file, or EPG URL. Saved passwords, MACs, and links are never shown back. Type a new one only if you want to replace it.
- **Delete** removes only that playlist's channels, titles, and guide. Other playlists, profiles, favourites, and history stay. Leftover rows from a deleted playlist are cleaned up automatically when the app opens.
- **Refresh EPG** in Edit refreshes only that playlist's guide.
- Auto-sync updates every enabled playlist one after another. If one playlist fails, for example with an HTTP 502 server error, the others still sync and the failed playlist shows its own error.
- Channel numbers from each playlist are kept. The same channel in two playlists can show each copy's own number.
- **Hide a channel:** long-press any channel in Live and tap **Hide channel**. It leaves Live, Home and Search for your profile. Unhide it any time in Settings > Appearance > Manage groups, under **Hidden channels**. Hiding a whole category works the same way: long-press a category chip, or use Manage groups.
- **Tidier channel names** is on by default. It cleans styled names and hides separator rows such as `##### SPORTS #####`. Turn it off in Playlists if you prefer names exactly as the playlist wrote them.
- **Sort channels** (Playlists > Channels): Playlist order, Channel number, Name A-Z, or Name Z-A. It applies in All, groups, the guide, and multiview, and playlists stay in their own sections.
- **Number every group 1, 2, 3** counts channels from 1 inside a group. All channels keeps playlist numbers. **Give a channel's repeats one number** makes copies of the same channel share the first copy's number. **Open Live on** chooses All channels, Favourites, or your Last group. Typing a channel number on a remote or keyboard picks from the list on screen.
- **Match guides more loosely** (Playlists > Guide) is on by default: `&` counts as "and", punctuation and quality tags are ignored, long names one letter apart match, and a channel with no guide borrows its other copy's guide. **Match guides by channel id only** is strict matching by guide id and overrides loose matching. Long-press any channel and choose **Assign guide** to pick its guide by hand, or clear an assigned guide the same way.
- **Sort favourites** (Playlists > Favourites): My order (long-press a favourite to move it up or down), Channel number, or Name A-Z. **Number favourites 1, 2, 3** counts favourites from 1.
- **Update playlists** (Playlists > Updates): Off, On startup, Every day, or Every week. It is the same schedule as Settings > Sync, so both screens always agree.

### Per-playlist options (Edit > More choices)

Open a playlist's **Edit** page and tap **More choices**. **Fewer choices** collapses them again.

- **What to load:** Live TV, Movies, and Series switches for this playlist only. Turning one off removes its rows right away and skips that section on sync, so syncs are faster and use less storage. Turning it back on updates the playlist to load it again.
- **Choose countries:** for big accounts with dozens of countries. RAJAVUE reads the country from each group name and lists each country with its group and channel counts. Tick the ones you want, or tap a preset: **Canada + USA**, **Canada + USA + UK**, **North America + Desi + UK**, **Desi only**, **All countries**, or **Clear**. The screen shows about how many channels and titles the preset keeps before you tap Done. Hindi, Urdu, Punjabi, Gujarati, Bengali, Tamil, Telugu, Malayalam, Kannada, Marathi, Bollywood and Desi groups count as Desi languages even when the group name has no country in it. After the first sync of a very large playlist, RAJAVUE asks once which countries to keep, with the same presets and a Skip choice. It never asks again for that playlist. Rows update in place and keep your scroll position, and the **Done** button sticks to the bottom with the chosen count. Tap **Done** to apply. Unchosen countries hide in Live, Movies, Series, Search, the guide, and multiview without being deleted. Groups with no country always show. Counts update immediately, and choosing everything again brings it all back.
- **Names editor:** rename this playlist's groups, or clean every group name at once with a preview before applying. Renames are display only, survive syncs, and Reset brings the playlist name back. Long-press a channel in Live to rename that channel.
- **Lock with PIN:** set a 4 to 8 number PIN for this playlist. Playing its channels or titles, editing it, deleting it, and turning it on ask for the PIN. Names and counts still show. Forgot the PIN? Deleting the playlist is the only way past it, and that asks for a profile PIN when one is set.
- **Move up / Move down:** set the playlist order. Live playlist sections follow this order.

Updating from an older RAJAVUE version moves your existing Xtream, M3U, and Stalker setup into playlist records automatically. Your logins, channels, guide, favourites, history, profiles, and settings stay.

---

## Add Plex, Jellyfin, or Emby

These are optional. Add them only if you already use one of these library servers.

Go to **Settings > Libraries**.

### Plex

1. In the Plex section, tap the sign-in option.
2. RAJAVUE shows a short code.
3. On your phone or computer, go to [plex.tv/link](https://plex.tv/link), sign in to your own Plex account, and enter the code.
4. Wait a few seconds. RAJAVUE should connect and start syncing your libraries.

If the code expires before you enter it, just ask RAJAVUE for a new code and try again.

### Jellyfin or Emby

1. In the Jellyfin/Emby section, enter your **server URL**.
2. Enter your **username** and **password** for that server.
3. Save and sync.

Your movies and series will then show up in RAJAVUE alongside your other sources.

---

Plex and Jellyfin / Emby each have an On and Off switch in Settings, Libraries. Off hides the library everywhere without deleting it or needing a resync. On restores it.

## Add Real-Debrid

Real-Debrid support is optional and uses your own Real-Debrid account.

1. Sign in to your account at [real-debrid.com](https://real-debrid.com).
2. On your account page, find your **API token** and copy it.
3. In RAJAVUE, go to **Settings > Real-Debrid**.
4. Paste the token and tap **Test connection**.
5. If the test passes, your Real-Debrid library will appear in **Movies** and **Series**, mixed in with your other sources.

You can also paste a supported link into the Real-Debrid screen in RAJAVUE and play it from there. Real-Debrid has an On and Off switch in Settings, Real-Debrid. Off hides it everywhere without deleting it or needing a resync.

Your token stays on your device. Never screenshot or share it. Anyone with your token can use your account.

---

## Personal keys worth adding

RAJAVUE works without any keys. Keys are free, personal, and optional. They simply unlock nicer posters, scores, subtitles, and syncing.

Add them in **Settings > Keys**, then tap **Test Keys** to check they work. Your keys stay on your device.

| Key | What it does | Where to get it | Notes |
| --- | --- | --- | --- |
| **TMDB** | Posters, backdrops, overviews, cast, and where-to-watch info | Free account at [themoviedb.org](https://www.themoviedb.org), then **Settings > API** | The short API key or the long Read Access Token both work. This is the most useful key to add first. |
| **OMDb** | IMDb score, shown only inside a movie or series page | Free key at [omdbapi.com](https://www.omdbapi.com) | After signing up, open the email OMDb sends you and click the activation link, or the key will not work. |
| **OpenSubtitles** | Download subtitles when a title does not already have them | Account and API key at [opensubtitles.com](https://www.opensubtitles.com) | Only needed for downloading missing subtitles. Subtitles already included in a video work without it. |
| **Trakt** | Sync your watched history and watchlist with Trakt | Create a free API app at [developer.trakt.tv](https://developer.trakt.tv), add redirect URI `rajavue://auth/trakt`, and copy the Client ID only (Trakt no longer issues a client secret) | Only useful if you already use Trakt to track what you watch. See the Trakt steps below. |

All of these have free tiers that are plenty for personal use. Never share your keys, and never post a screenshot that shows them.

### Trakt setup (Client ID only, no secret)

Trakt changed sign-in: new apps get a **Client ID only**, there is no client secret to copy. RAJAVUE uses the secure PKCE sign-in Trakt recommends.

1. Go to [developer.trakt.tv](https://developer.trakt.tv) and create a free API app named RAJAVUE. A **Development** app is fine: it covers you plus up to 16 people you add, so friends and family can sign in with the same Client ID.
2. In the app's **Redirect URIs**, add this exact line: `rajavue://auth/trakt`
3. Leave **Allowed origins** blank.
4. Copy the **Client ID**. Do not screenshot or share it in chat.
5. In RAJAVUE, go to **Settings > Sync**, paste the Client ID in the Trakt box, and tap **Connect Trakt**.
6. Your browser opens Trakt. Sign in and approve RAJAVUE. You should come straight back to the app, connected.
7. If the browser does not return (some TVs), copy the code from the browser address bar, paste it in the **Paste code** box in RAJAVUE, and tap **Use Pasted Code**.
8. Tap **Sync Trakt Now** to push watched history and your watchlist, and pull your Trakt watchlist in.

Your Trakt sign-in stays on your device and refreshes by itself. Disconnect anytime in Settings > Sync.

---

## How to use RAJAVUE

**Back** returns to the page you were on, at the same place: open a title from Movies, Series, Search or Home and Back lands back there with your category, sort, search and scroll position kept. Settings pages step back one at a time, and the player returns to the title page. Tapping a bottom tab resets that tab to its start. Only Back on Home asks to exit.

### Home

Home is your starting screen. At the top is a large featured title. Below it you will find rows such as **Continue Watching**, recently added movies and series, live favourites, and your watchlist. Tap any poster to open its page, or tap Play to start watching.

Continue Watching remembers where you stopped, so you can pick up right where you left off. The same title from more than one source is one card showing every source, like PLEX + IPTV, with one shared resume position from your latest play. Tapping it plays the Best Source at that position; long-press and tap **Choose copy** to pick a specific copy. Removing a card or marking it watched clears every copy. My List is also one entry per title, whichever copy you add it from.

### Live TV

Channels are organized by playlist: each playlist keeps its own groups, in playlist order, with channel numbers in order inside each group. Favourites stay in the Favourites filter and do not jump to the top of All.

Every channel in your playlists is in the Live list. The count at the top matches the channels you can scroll through, even with very large playlists.

The **Live** screen is your TV guide.

- Channels are listed with their channel numbers, logos, what is on now, and what is on next.
- Tap or select a channel to preview it, then open it full screen to watch.
- Mark channels as **favourites** so they are easy to find. Long-press a channel for favourites, favourite order, and Assign guide.
- You can **hide categories** you never watch in Live, Movies and Series, so every screen stays clean. Long-press a category chip in Movies or Series to hide it, or open **Manage categories**. Hidden titles leave Browse, Home and Search, unless the same title also has a visible copy. Bring categories back in Manage categories or Settings, Playlists, Hidden categories. **Hide adult categories** in Manage categories or Playlists hides every adult, xxx or 18+ category across Live, Movies and Series in one tap, and **Unhide adult** brings them back. Adult categories also stay off the Home hero and rows by default. Turn on **Show adult on Home** in Settings, Appearance, Home if you want them there. Kids profiles never show them on Home.
- If your provider supports it, **catch-up** lets you watch programmes that already aired. Look for past programmes in the guide.
- **Radar** shows programmes that just started and programmes starting soon, so you can quickly find something to watch.
- Set **reminders** for upcoming programmes so RAJAVUE lets you know before they start.

### Movies and Series

Browse by category, or sort by recently added, name, or year. Tap a poster to open the title page, where you can read the overview, see the IMDb score if you added an OMDb key, and choose what to play.

If the same movie or episode exists in more than one of your sources, RAJAVUE groups the copies together into one title. **Play Best Source** picks the best copy for you, based on things like quality and reliability, so one tap on Play just works. If you prefer a different copy, open the copies list on the title page and pick the one you want. CAM and pre-release copies are labelled CAM and ranked last. They are never picked as Best Source while a normal copy exists.

For series, episodes are grouped by season. RAJAVUE remembers which episode you watched last.

### Search

Search looks across every source you added at the same time: live channels, movies, and series. Each title shows once with its poster, year, sources and copy count, instead of one row per copy. Open the title to pick a copy, or tap Play Best Source. Franchise collections with numbered names, like a film series listed as part 1, part 2 and so on in one source and by proper title in another, merge into the same titles. Combined two-part editions stay as their own labelled title. Movies rank before series and live channels, and franchise films list in year order, so a future series never sits above the films. Best Match only appears for an exact title match.

Search also reads the TV guide. Search a game like **leafs vs NY Rangers**, **habs against bruins**, or just a team name, and RAJAVUE shows **ON NOW** and **COMING UP** programme results: the programme, the channel airing it, and the time, with a LIVE badge or how soon it starts. Tap a live result to watch that channel. Tap an upcoming result to set a reminder or record it. Team nicknames like Leafs, Habs, Raptors and Jays are understood. This uses only the guide already synced on your device, so it works as well as your guide data does.

### Player

While something is playing:

- **Display:** Auto is the default for live, movies and series. It formats video to your screen automatically without cropping or zooming too far: it fills the screen only when the video and screen shapes nearly match (cropping 5% or less, like 16:9 on a 16:9 TV), otherwise it fits the whole picture with bars (4:3 shows pillarboxed, wide movies letterboxed, live scores and tickers never cut off). Tap the fullscreen button to cycle Auto, Fit (whole picture, black bars), Stretch (fills the whole screen with nothing cut off, slight stretch), Fill screen (fills and crops the edges), and 16:9 (forces a 16:9 picture). Long-press the button, or open player settings and tap Display, to pick directly and see why Auto chose Fit or Fill. Apply to all channels is on by default; turn it off to remember a different Display choice per channel. A Display choice you already saved stays as you set it.
- **Quality:** in player settings, tap Quality to see Automatic plus every quality the stream offers, with resolution and Mbps, for example 1920 x 1080 at 4.7 Mbps. Picking one locks it for that playback; Automatic lets the app choose. Streams with only one quality say so.
- **CC button:** turn subtitles on or off, pick a subtitle or audio track, and adjust subtitle size and position.
- **Audio tracks:** switch language or audio format if the video includes more than one.
- **Seek:** jump back or forward 10 seconds with the on-screen buttons or a double-tap.
- **Speed:** play faster or slower.
- **Skip intro:** jump past a series intro when available.
- **Sleep timer:** stop playback after a set time, handy at bedtime.
- **Picture-in-picture:** shrink the video into a small window and keep watching while you use other apps, on devices that support it.

### Codecs, quality and buffer

- **Audio formats:** AAC, MP3, AC3, E-AC3 (including Atmos core), TrueHD, DTS, DTS-HD, FLAC, Opus, Vorbis, ALAC and AMR decode in the app when your device cannot decode them itself, and surround audio downmixes to stereo on a phone speaker so it is always hearable. Passthrough to a receiver or TV only happens when that device can actually take encoded audio. If an audio format fails, RAJAVUE retries the same stream with software audio decoding, then another audio track, then the next copy. Settings, About, Codec support lists what your device decodes in hardware and what falls back to software.
- **Video formats:** H.264, HEVC, AV1 and VP9 use your device hardware decoder. RAJAVUE does not transcode or software decode video, so a format your device cannot decode falls back to another copy. The player info line shows the video and audio codec, resolution, channels, and whether decoding is hardware or software.
- **Video enhancement** (Settings, Playback): Low and High pick the highest source quality and scale it cleanly to your screen, and High also prefers higher resolution copies. This does not invent detail. There is no AI upscale, and a low resolution source stays low resolution, just shown at its best. Player info shows source resolution next to your display resolution.
- **Always highest quality** is on by default for streams that offer several qualities.
- **Buffer** (Settings, Playback): Low latency starts fast and stays near real time for live TV, but rebuffers sooner on weak internet. Balanced is the default. Large starts slower and rides out weak internet with fewer pauses. If playback rebuffers twice, the buffer steps up by itself for that session and the player info line says so. Player info also shows buffer seconds ahead and bitrate.
- **Guide times:** programme times are stored in UTC and shown in your device timezone. Each playlist has a Guide time offset under Edit, More choices, Guide: Auto trusts the guide's own timezone, or shift by 30 minute steps if every programme is early or late by the same amount. It applies at once with no resync. The same section shows how many channels have guide data and a Refresh guide now button.

### Multiview

Multiview lets you watch up to **4 live channels at once**, great for sports. Pick your channels, start multiview, tap a tile to hear its audio, and tap again to make it full screen.

### Recording and downloads

- Record a live programme from the guide or from the player.
- Recording padding can start a little early and end a little late, so you do not miss the beginning or the end. You can adjust this in Settings.
- Download movies and episodes to watch later, where your source allows it.
- Recordings and downloads are saved on your device and listed in the Recordings area, where you can play or delete them.

### Profiles

Profiles let each person in the house have their own space:

- Separate Continue Watching, history, favourites, and watchlist for each profile
- A **Kids** profile with kid-friendly categories
- An optional **PIN** to protect a profile or Settings
- Avatars and colours so everyone can spot their own profile

Switch profiles from the **Who's watching?** screen or the profile icon.

### Settings

Settings is laid out as simple cards. Tap a card to open that section:

- **Add IPTV:** Playlists list for any number of M3U, Xtream, Stalker, and local file playlists, plus hidden categories
- **Libraries:** Plex and Jellyfin/Emby
- **Real-Debrid:** token, library, and paste-link playback
- **Keys:** TMDB, OMDb, OpenSubtitles, and Trakt
- **Playback and Appearance:** subtitles, audio, picture, and how the app looks
- **Recording:** recording options, padding, and downloads
- **Profiles:** add, edit, PIN, and Kids settings
- **Sync:** how often playlists, guide, and libraries refresh
- **About:** version, Quick Guide, update options, legal note, and open-source components

---

Syncing a huge playlist runs in the background in small batches. The screen stays usable, a banner shows progress with **Cancel sync**, and Back leaves the sync running. Loaded sections are kept if you cancel or the connection drops, and **Resume sync** continues. On phones with 4 GB of RAM or less, low-memory mode uses smaller batches automatically.

## Sync phone and TV

Copy your setup between phone and TV on your home Wi-Fi. No cloud account, and nothing leaves your home network.

1. On the TV, open **Settings > Sync > Sync with another device** and tap **Receive on this device**. A QR code and a 6-digit code appear.
2. On the phone, open the same screen, tick what to send (playlists and logins, settings and library logins, profiles, favourites, history and Continue Watching, watchlist, hidden categories, channels and countries), then tap **Send to another device**.
3. Scan the TV QR code with the phone camera, or type the address, code and key shown on the TV.
4. The TV shows what arrived. Tap **Accept** to merge, or **Reject** to change nothing.

Logins travel encrypted with a one-time key from the QR code and are re-encrypted on the receiving device. The code works once and expires in 10 minutes. Only do this on your own home Wi-Fi, and only scan codes you created. Playlists that already exist on the TV are matched and updated, not duplicated. Newer Continue Watching positions win, and favourites, watchlist and hidden items are combined. Nothing on the receiving device is deleted. After syncing, sync playlists and libraries on the TV to load their channels and titles. Plex and Jellyfin logins transfer encrypted the same way; if a library will not connect after, sign in again with its PIN on the TV. Local playlist files stay on the device they were added on.

**Backup file:** on the same screen, **Export backup** saves a password-encrypted file with the ticked sections, and **Import backup** merges it on another device after asking. New backups need a password of 10 or more characters; older backups still import. Use this when the devices are not on the same Wi-Fi. Keep the file and password private, the file contains your logins.

## Updates

Settings > About > **Get RAJAVUE** shows the Downloader code **5675968** for Fire TV. Latest RAJAVUE is on GitHub releases.

RAJAVUE checks for a new version on GitHub when you open the app and when you come back to it, at most every 5 minutes. A release published minutes after your last check still appears by itself, and a failed check retries in about 2 minutes. When an update is out, a popup shows what changed. You can choose:

- **Update now:** downloads and installs the update. The download verifies the SHA-256 digest published with the release and resumes if it is interrupted. It installs over the old version and keeps your logins, profiles, history, and settings.
- **Later:** be reminded again in a few hours.
- **Skip:** skip that version. The next version will still prompt.

The popup never interrupts a video. If an update is found while you are watching, it waits until you are back browsing. You can turn the automatic check off in **Settings > Sync > Check for app updates**.

If a download or the Android installer fails, RAJAVUE says why and offers **Retry** and **Open release page**. It never fails silently. After updating, the first open shows a short **What's new** popup. You can also check manually any time in **Settings > About > Check for updates**. About also has **Check automatically**, **Show what's new after an update**, and **Test builds**. Test builds are off by default; turning them on also offers test releases published on GitHub before a full release, which can have rough edges.

Never uninstall RAJAVUE to update it. Installing over the top keeps everything.

---

## Troubleshooting

### Update seemed to freeze, or the app is slow with a huge catalogue

- Update to the latest RAJAVUE first. Version 0.9.27 makes library organizing gentle: small batches, pauses while you tap, scroll or watch, and a Pause button on the banner. Earlier versions could freeze the app or show "isn't responding" while organizing a huge catalogue.
- After updating, the app opens right away and your organizing progress is kept. If you see an **Organizing library** banner with a percentage, one-time cleanup is running in the background. Keep using the app, tap **Pause** on the banner any time, or pause it in Settings, Appearance, Home. Titles may finish merging as it progresses.
- Closing the app while it organizes is safe. It resumes where it left off next time, it does not start over, and nothing is duplicated or lost. Do not uninstall to fix slowness, that deletes your setup.
- From 0.9.34, Movies, Series, Home and Search read a merged-title summary built in the background, and the poster grid only builds the posters on screen. The first open after updating may still organize for a short while; after that tab taps should paint instantly.
- If it still feels slow after organizing reaches 100%, close and reopen the app once, then check **Settings > About** shows the latest version. **Settings > About > Performance** shows recent tab and query timings plus a main-thread database call count for the session (method names and counts only) with no links or logins; screenshot that plus your live/movie/series counts when asking for help. Cover your server, username and password in screenshots.

### Movies or Series blank, or bottom menu missing after Search

- Update to the latest RAJAVUE first. Version 0.9.21 fixed Movies and Series opening with a header and chips over a blank grid, and the bottom menu staying hidden after leaving Search. The first posters now show as soon as you open Movies or Series, and Back or a tab tap out of Search always brings the bottom menu back.
- If a grid is ever blank on the latest version, tap another category chip, then All. If it stays blank, note the count in the header and send a screenshot when asking for help.

### App closes, screens overlap, or preview spins forever

- Update to the latest RAJAVUE first. Version 0.9.20 fixed fast tab switching showing two screens at once, large libraries using too much memory, and the Live preview spinning forever on a stalled channel.
- If the app ever closes by itself, reopen it and check **Settings > About > Last crash**. Tap **Copy crash summary** and send that text when asking for help. It contains no logins, keys, playlist links, or addresses.
- If a Live preview says **Preview unavailable, tap to watch**, that channel's preview stream stalled twice. Tap it to watch fullscreen, or pick another channel. The channel itself may still play fine fullscreen.
- If posters look blank after heavy browsing, close and reopen the app. RAJAVUE keeps a limited poster cache so big libraries cannot fill the device memory.

### The app closed during a big sync

- Very large playlists, guides and catalogues now load in pieces instead of all at once, so a 50,000 channel account should not run the app out of memory.
- If it still closes, reopen RAJAVUE and check **Settings > About > Last crash**. That summary is safe to share: it has no server, username, password or keys in it.

### Xtream sync stops halfway, or the playlist says Partial

- Very large Xtream accounts can drop the connection while movies or series load. RAJAVUE loads live channels first, then movies and series group by group, and keeps every finished section and group. Nothing already loaded is wiped because a later group failed.
- If the playlist card says **Partial**, for example "Live OK, Movies partial", tap **Resume sync** on the card. It continues with the groups that are missing instead of downloading everything again. **Sync now** always does a full sync from scratch.
- A group that keeps failing is retried a few times, then skipped while the rest load. The card says how many groups were skipped, and Resume sync tries those groups again.
- To make a huge account load faster, open the playlist, tap **Edit**, then **More choices**. **Choose countries** cuts the download itself: groups outside your chosen countries are not fetched. **What to load** can turn Movies or Series off completely if you only want live TV.
- If your account allows only one connection, do not watch or preview on another device while it syncs. RAJAVUE stops its own Live preview during a sync and loads groups one at a time.
- Progress shows the group being loaded, like group 12 of 80, with a running title count. A first sync of a huge catalogue can still take a while on a slow panel. Let it finish, or leave it partial and resume later.

### Video keeps buffering

- Check your Wi-Fi. A weak signal is the most common cause. On Fire TV, try moving the device or router closer, or use a wired connection if you can.
- Try a lower quality copy. Open the title page and pick a smaller copy from the copies list instead of the best one.
- Check how many connections your IPTV provider allows. Watching on more devices than your plan allows can cause buffering or errors. Close RAJAVUE on other devices and try again.
- Restart the app, and if needed restart your router.

### The TV guide (EPG) is empty

- Open **Settings > Add IPTV**, find the playlist, and tap **Edit**. Check its EPG URL is copied exactly. For M3U and local files, RAJAVUE can also use the guide link inside the playlist header.
- Tap **Sync now** on that playlist, or **Refresh guide now** in Edit, to refresh only its guide.
- Some providers only include guide data for part of their channels. RAJAVUE shows guide coverage after a sync, so a partial percentage can be normal.
- Guide data can take a little while to load after the first sync. Give it a few minutes and check again.

### IPTV login fails

- Re-check the server URL, username, and password exactly as your provider gave them. Copy and paste can add a hidden space at the end.
- Make sure the server URL includes the **port number** if your provider gave you one, for example an address ending in `:8080`. When no port is entered, RAJAVUE tries https, the panel endpoint, and common panel ports by itself, but the exact address from your provider is always the fastest and most reliable.
- An HTTP 404 on Xtream sign-in usually means the address shape is wrong: wrong port, http where the panel wants https, or a missing path. RAJAVUE retries the common shapes automatically and the error message names the stage and code it last saw, without showing your server or login.
- Tap **Save** after fixing anything. Save checks the login first, and only saves and syncs when it works, so a typo never replaces working saved details. A working sign-in shows the account status, expiry date, days left, and connections on the playlist card.
- If one playlist shows an error such as HTTP 502, that playlist's server is having trouble. Your other playlists should still work. Try **Sync now** again later.
- If your account allows only one connection, watching, previewing, multiview, and recording at the same time can stop each other. RAJAVUE warns before it would use a second connection.
- If it still fails, ask your provider to confirm your login details and that your account is active. RAJAVUE cannot fix an expired or incorrect login.

### Update will not install

- When RAJAVUE asks, allow it to install apps. On Android, this is usually in **Settings > Apps > RAJAVUE > Install unknown apps**. On Fire TV, check **Settings > My Fire TV > Developer options > Install unknown apps**.
- Make sure your device has free storage space.
- Download the update again from **Settings > About > Check for updates**, or install the latest `.apk` manually from the [release page](https://github.com/rajaworks26/rajavue/releases/latest). Installing manually over the old version keeps your setup.

### Fire TV problems

- If the install is blocked, turn on **Install unknown apps** for Downloader, and for RAJAVUE when updating, in **Settings > My Fire TV > Developer options**.
- If storage is full, delete apps or recordings you no longer need, then try again. Fire TV devices fill up quickly.
- If the app feels slow, close other apps and restart the Fire TV from **Settings > My Fire TV > Restart**.

### Subtitles are missing

- Open the **CC** menu in the player and check if a subtitle track is available to turn on.
- Some videos simply do not include subtitles. Add a free **OpenSubtitles** key in **Settings > Keys** to download missing subtitles.
- If subtitles are too small, too large, or in the wrong spot, adjust size and position in the CC menu.

### Plex code expired

Plex codes only last a short time. Ask RAJAVUE for a new code in **Settings > Libraries**, then enter the new code promptly at [plex.tv/link](https://plex.tv/link).

---

## Privacy

- Your IPTV logins, Plex and Jellyfin/Emby logins, Real-Debrid token, MAC address, and personal keys are stored **encrypted on your device only**.
- Nothing about your accounts is sent to RAJAVUE or GitHub. RAJAVUE has no account of its own and does not collect your viewing.
- Automatic problem reports are off unless you turn them on in Settings, About. When on, crashes and terminal playback problems save a sanitized report on your device and RAJAVUE asks next open if you want to share it by QR or copy. Nothing is sent automatically, and reports contain no stream address, login, password, token or key.
- Your keys and tokens are only used to talk directly to the service they belong to, from your device.
- Never share screenshots that show your username, password, MAC address, token, or keys. If you need help, describe the error message instead.

---

## Frequently asked questions

**Does RAJAVUE include channels, movies, or series?**
No. RAJAVUE is only a player. It does not provide, sell, or host any content. You add your own sources.

**Do I need Plex?**
No. Every source is optional. An IPTV login alone works, a Plex library alone works, and so on. Add only what you already have.

**Does it work on iPhone or iPad?**
Not yet. RAJAVUE is for Android phones and Fire TV / Android TV only.

**Can Netflix or Prime Video play inside RAJAVUE?**
No. Those services use copy protection (DRM) that only their own apps can play. If you enable where-to-watch info, RAJAVUE can show that a title is available there and open the official app, but playback happens in that app.

**What does RAJAVUE cost?**
The app is free. Your own subscriptions, such as IPTV, Plex, or Real-Debrid, are separate and paid to those providers, not to RAJAVUE. The personal keys in this guide all have free tiers.

**Will updating delete my setup?**
No. Updates install over the old version and keep your logins, profiles, history, and settings. Just do not uninstall first.

**I am stuck. Where do I start?**
Open the in-app Quick Guide in **Settings > About > Quick guide**, then check the [Troubleshooting](#troubleshooting) section above. Most problems are a wrong server address, a missing port number, or weak Wi-Fi.

- **Screens overlapping or ghosting:** update to 0.9.41 or newer. Home rows, tab switches, grid cells and Settings cards use fixed heights and atomic swaps so headings, posters and cards no longer paint over each other, including on newer Android edge-to-edge screens. The opening animation plays on cold start; turn it off in Settings, Appearance, Opening animation.
- **Live tab slow, counts slow, preview timed out, or server busy (HTTP 502):** update to 0.9.42 or newer. Live paints instantly and loads its list in the background, movie and series counts read the cached summary, preview starts near the live edge and tries the other stream format, and busy-server retries wait longer and flip format. Settings, About, Performance shows Live list ready and count timings.
- **Live guide blank, preview unavailable, organizing stuck at 95 percent, grid text overlap, or Search Back shows exit:** update to 0.9.81 or newer. Guide rows load in one background batch, portal guide refresh works without a full sync, preview retries with a short reason, organizing shows its real phase, tab revisits paint cached screens instantly with no skeleton screens and only small Loading text on an empty first load, and Search Back cannot arm exit from the same press, and channels play from All with the same stream reference as Recent, and portal movies and series episodes recover a missing stream command from the portal detail row before create_link, portal sign-in is reused between plays, portal series episodes load when the title opens, and Movies and Series paint the last loaded titles instantly on cold start instead of blank placeholder blocks, and portal movies and episodes try the portal link shapes video club panels expect when the first shape is refused, and a buffering stall says Playback stalled while buffering with a copyable diagnostic trace that contains no server address, link, login or token, and IPTV series episodes load from the common source answer shapes instead of showing No episodes, and a season container row is opened to fetch its episodes, and episodes show their own numbers with portal link attempts capped at three calls and six seconds each, and a timed out link shape moves to the next shape with the shapes and call count named in diagnostics, and Plex, Jellyfin / Emby and Real-Debrid have On and Off switches like IPTV playlists, hiding everywhere with no delete or resync, and IPTV Movies and Series sync in one request for the whole section instead of one request per group, with group by group fallback if a server does not answer it, and sync finishes when the catalogue loads with guide, summary and indexes updating in the background and phase timings shown, and heavy background work pauses while you use the app and for two minutes after a sync so Movies and Playlists stay responsive, and Movies, Series, Home and Search page straight from synced rows with Organize library optional and Off by default for raw titles and duplicates, and Movies and Series show group poster rows with search and Manage groups on top, each group heading with Show all opening its grid, rows loading lazily direct from synced titles, and Live paints its first channels from a lean page query with the guide loading only for channels on screen, so Live no longer waits for the full channel list and guide scan, and Live shows grouped category sections like Movies and Series with scrolling loading more groups and channels direct in pages, header showing loaded out of total, and Live opens without the adapter crash from the list footer wrapping its adapter, and Search matches each word direct against raw titles with Organize Off, Back goes one step back through tabs and groups, and clearing history refreshes Home hero and Continue Watching without a restart, and Home, Live, Movies and Series paint cached or direct data first with no grey skeleton blocks, and About has no QR code with the Downloader code kept, Settings and About cards are opaque while scrolling, loading text replaces the hero, and the Live preview spinner no longer overlaps the channel logo, and scrolling rows on Home, Live, Movies, Search and title pages reserve their full height on opaque backgrounds so rows no longer ghost or overlap, and Organize library runs in smaller batches with longer pauses around your taps and scrolling so it slows the app less, and on Firestick a sync that got far resumes from its checkpoint instead of restarting in a loop, manual and QR syncs hold the app in the foreground so Fire OS does not close it mid sync, TV focus is a strong gold border with scale that stays visible while scrolling, Settings and source cards are compact with overscan safe margins, and the launcher tile uses the wide banner, and TV screens use a dark cinematic layout with compact blue buttons, gold focus, a contained Home hero with nav visible, a bigger Live preview and readable guide rows, a compact title page, a player buffering panel with Retry, Try next copy and Diagnostics QR phone share, clean dark About cards with Legal and GPL text, and opt-in automatic problem reports that save sanitized crash and playback reports on the device for QR or copy sharing with nothing sent automatically, and the Debug main-thread check turns itself off after an update or crash so Settings always opens, Firestick Search skips stale keystroke searches, Home and Live paint with far less TV warming, and a buffering movie that is still downloading is kept alive up to a 45 second no-first-frame cap, and Series and Movies group rows are windowed on low-memory TV sticks with card-size poster decoding and a 12 MB poster cache so scrolling no longer kills the app, Live has a Groups jump list with 10 channels per grouped section and page keys, and a stalled 4K channel on a stick that cannot decode it suggests the HD copy.
- **Categories vanishing after a sync, sync looking complete but missing titles, preview and player fighting over one connection, or update download restarting:** update to 0.9.48 or newer. Empty category responses keep your existing categories, capped syncs say titles may be missing, single connection accounts are enforced across preview, player, multiview and recording, and update downloads verify their digest and resume.
- **Guide empty after refresh, delete or section off freezing, screen never sleeping, or preview server busy:** update to 0.9.47 or newer. Guide staging, background delete and section removal, keep-screen-on only while watching, preview busy retry with backoff, enrichment saving, crash version, redirect credential stripping, private-network-only device sync with destination confirmation, and a stronger Add with phone code with lockout were fixed in an audit pass. Refresh the guide once after updating if it looked empty.
- **App not responding after an update, or What's new will not dismiss:** update to 0.9.43 or newer. The library summary rebuild runs in small background stages only when idle and charging, never in the first minute after an update, counts read from memory, and startup work runs off the main thread. Settings, About, Performance can rebuild the summary manually.
- **Slow to open a video, or a copy that never opens:** update to 0.9.34 or newer. The player opens right away and fetches the copy link inside it, with a 10 second limit and then the next copy. Settings, About, Playback starts shows recent start timings by source type. If one source is slow there and another is fast, it is that source answering slowly, not your whole connection.

## Licence

RAJAVUE is free software under the GNU General Public License v3.0 (GPL-3.0). See LICENSE. Corresponding source for each release is available from the project on request and in the source repository, as GPL requires. Third-party components keep their own licences.
