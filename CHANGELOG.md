# Changelog

Every change to MattStream is recorded here, newest first. Each build is published to the
[`mattstream-latest`](https://github.com/matthewisley16-maker/MattStream/releases/tag/mattstream-latest)
release page; the version number only moves when the app changes in a way worth naming.

This file covers **MattStream only**. Nothing about AnyStreamSite belongs in this repository.

## 2026-12-30

### Fixed

- **TV episodes stay out of Movies** - the scanner removed bracketed text (like `[1x01]`) before it looked for an episode marker, and it did not accept `1x02a` style markers, so episodes saved as `01 - Title [1x01].mp4` were classed as films. Markers in brackets now count, `1x02a`/`1x02b` count, and a leading episode number is read as part of the episode title. The show name then comes from the show folder, skipping folders like `Season 1` or `Extras`. Videos without a marker that sit inside a show's folder (extras, featurettes) now join that show as an *Extras* season instead of landing in Movies, and Play first episode / hero art skip those extras. Checked with a rescan of the real library: Movies now holds only the one film, and the show holds its 46 episodes plus 4 extras.
- **TV casting uses the TV's own address when the router relays discovery** - on a network with two subnets, the router answers
the TV discovery request itself, and the app tried to connect to that router instead of the TV. It now reads the TV's address
from the address record inside the reply. Two parsing faults were fixed with it: names that point back into the packet, and
records whose data names are compressed. It no longer falls back to the sender address unless the reply has no address.
- **A TV cast that fails now says so** - if the TV accepts the command but cannot fetch the video (for example, the PC and
the TV are on different networks), the server now returns a clear error naming the address the TV could not reach,
instead of reporting success while the TV stays idle.

## 2026-11-17

### Fixed

- **A TV that sits on "loading" with the film's name now gets going** - a receiver can show the title and never start;
  the server now watches for that and switches it to the live transcode instead of leaving it there. Testing showed the
  media itself was served correctly (partial requests answered), so this is about the receiver giving up quietly.
- **The server scan covers bigger networks and cannot fail** - it now asks this device's own address first and sweeps a
  window around it (512 addresses), instead of the first 1024 of the subnet, so a /16 no longer misses the server. Every
  failure path ends on the picker: a scan that finds nothing, a scan that cannot start, or a stale address that stops
  answering all leave a usable screen, and only one scan runs at a time.

### Added

- **Progress while a film is made ready for the TV** - while the server copies a film for the set, *Play on TV* reads
  *Preparing 37%* using ffmpeg's own progress, with a line explaining it happens once per film, so a slow first cast no
  longer looks like nothing is happening.

### Fixed

- **The phone and TV apps find the server instead of an address baked into them** - they used to carry a literal
  address, so when the router handed this machine a different one the TV app sat on a spinner for ever and casting to it
  did nothing. On launch (and once more if a saved address stops answering) the app now looks across its own network for
  the server's status page - only on the port MattStream already has open, so nothing on the machine changes - and opens
  whatever it finds. The picker still lists servers used before and accepts a typed address.
- **Fill no longer forces a long remux** - choosing *Fill* on a film that is already the shape of the screen used to
  prepare a whole second copy before the TV was given anything, which looked exactly like a cast that never starts. It
  now plays straight away; only a picture that genuinely is not widescreen is prepared.
- `scripts/restore-wifi.cmd` is gone, and `config/defaults.json` no longer stores an address - the default library
  reports whatever this machine has at the time.

### Added

- **Fill the TV screen, or keep its own shape** - the cast menu now asks *Screen: Fit / Fill* next to the TVs on the
  network. Fill stretches the picture across the whole screen; Fit leaves the film as it is, with black bars where its
  shape does not match the set. The video is still copied untouched - only the file's display aspect changes - and the
  choice is remembered. It only applies when the video has to be prepared for the TV (a remux); a file the set can take
  as it is plays exactly as it always did, since the set itself decides how to frame it.

### Fixed

- **MattStream no longer starts with Windows by itself** - it only runs in the background when *Start with Windows* is
  ticked in its tray menu. The Startup shortcut and login item this PC had were removed, and turning the option off now
  also stops the watchdog loop that was already running (before, that loop kept relaunching the app until a reboot).
- **Wi-Fi is no longer pinned to one address** - the network adapter had been left on a fixed 192.168.80.124 with fixed
  DNS, which is why other Wi-Fi networks gave no internet and other devices could not reach this one. It is back on
  automatic addressing (DHCP), so every network hands it a working address; on this network it came back as
  192.168.80.125, and the default address in the phone/TV apps and in `config/defaults.json` follows it. MattStream
  itself never reads or writes the machine's network settings, and now may not change them at all.

## 2026-11-16

### Added

- **Cast to a TV without installing anything** - the cast dialog now finds the Chromecast built into Google TV / Android
  TV sets on the network (mDNS discovery) and lists them by their real names, as in *Family Room TV - BRAVIA 4K GB ATV3*.
  *Play on TV* starts the set's built-in Default Media Receiver through the Google Cast protocol and streams that film
  from this server with no app on the TV, no account and no cloud round trip. Play/Pause and Stop come back through the
  same remote panel; seeking and speed are hidden for a TV because a live transcode cannot honour them.

### Added

- **Border on or off for the cast controls** - the panel that appears while a TV or another screen plays now has a
  *Border on / Border off* button. Border on draws an edge around the poster and the controls; Border off removes it and
  runs the panel edge to edge on black. The choice is remembered for the next cast.

### Fixed

- **Play closes the details sheet** - pressing Play or Resume used to start the film with its details sheet left open on
  top of it (the sheet stacks above the player so casting can be chosen there). Starting playback now closes the sheet
  first, so the film is what you see.
- **Episodes too** - the same for shows: choosing an episode from a season closes the show sheet. As a backstop,
  any open sheet is also closed the moment the video actually starts playing, whatever started it.

- **Sound when casting to a TV** - the set could not decode the film's E-AC3 track, so it played silent video. The cast now
  copies the video untouched and converts only the audio to AAC stereo into a cached MP4 (verified: HEVC 1080p + AAC LC
  192 kb/s, 1:11:37), so quality and duration are unchanged and the sound plays. The app never touches the TV's volume;
  if the set's Cast volume is near zero it says so in the remote panel instead.

- **TV casting now plays the film, not a 12 second live clip** - the set was handed a live MP4 pipe, which has
  no duration, so its own player showed a 12 second stream with nothing to skip. The cast now gives the TV the
  file itself (it decodes the MKV/HEVC/E-AC3 directly), so the TV shows the real 1:11:37 runtime, its own remote
  can pause and seek, and the stream is at **source quality** - no downscale. A transcode is used only when the
  set refuses the file, and the remote panel then hides the seek and speed controls it could not honour.

- **The app no longer guesses about the firewall** - the cast dialog used to tell you Windows Firewall was blocking
  connections even after it had been allowed. The server now reports the rule's real state (read from Windows) and
  warns only when it is genuinely blocked; `/api/network` carries `firewall: true/false`.

### Changed

- **The Android apps open already connected** - a fresh install goes straight into the library at the
  build's own server address instead of stopping on a picker, and an upgraded install retries that address
  once if its saved one no longer answers (routers hand out new IPs). The picker is still there for another
  server: Menu on a TV remote, or by itself when nothing answers. Version 1.1.1.

## 2026-11-15

### Fixed

- **The Cast button in the player works** - it opened the screen list *underneath* the full-screen player, so
  pressing it looked like nothing happened. The screen list now sits above the player, and the "Casting from"
  banner and the remote panel sit above it too while a film is playing.

- **The TV shows up under its own name** - the Android and Android TV apps now pass the device's model
  (for example the TV's real model string) to the server, so the cast list names the screen you are
  sending to instead of calling every Android device a phone.

### Added

- **Controls carry on while casting** - sending a film to the TV no longer hands over all the buttons.
  A panel on the casting device shows what the other screen is playing, its real position, and
  Play/Pause, -10s, +10s, seek, speed and *Stop casting*; every press acts on that screen and the
  time line follows it, because the screen playing reports back every couple of seconds.

- **Always choose the server** - the Android and Android TV apps now open on a picker that lists every
  address this device has used, newest first, with the entry box below for a new one. Nothing is
  re-opened silently from a saved IP that a router may have since reassigned, and the TV remote's Menu
  key brings the picker back at any time.

- **The cast dialog shows where the TV should look** - it lists the address to type into the TV app
  (the live tunnel address, or your network address when there is no tunnel) with a Copy button, so a
  screen that has never connected is one paste away. The server reports both through `/api/network`
  and reads the tunnel address straight from the tunnel log, so it is never stale.

## 2026-11-14

### Added

- **Player controls** - playback speed (0.5× to 2×), a quality picker (Auto, 1080p, 720p, 480p -
  the server really re-encodes at that height, never upscaling), and a Cast button in the player itself.
  Closing the window now pauses whatever is playing instead of leaving the sound running in the tray.

- **Cast to another screen** - a film or show can be sent to any other screen with MattStream open (the
  Android TV app, a phone, another PC). *Cast to a screen* lists the screens that are connected and
  *Play there* opens the same video on it; playback streams from the one server, nothing is copied.
  It runs over the tunnel too, so it needs no firewall change.

- **The public link keeps itself alive** - the watchdog also restarts the tunnel if it stops, writes the current
  address to `.tools/public-url.txt` and updates a `MattStream on my phone.url` shortcut on the Desktop.

- **MattStream stays running** - closing the window now hides it to the tray instead of stopping the
  server, so the library keeps serving phones and TVs. The tray has *Open MattStream*, *Copy network
  address*, *Start with Windows* and *Restart it if it ever stops*; *Quit* stops it on purpose. The
  restart watchdog runs from the Startup folder as a hidden PowerShell loop and relaunches the app
  within about ten seconds if it goes away.

- **Cover art that already exists in the file or its `.nfo` is used** - a cover stored inside an
  MKV/MP4 is extracted as the poster, and a Kodi-style `<thumb>`/`<fanart>` URL is fetched and saved
  next to the library. A frame cut from the video is only used when neither exists.

- **Your own library is the default** - `config/defaults.json` names this installation's library
  (`My Home Library` at `http://192.168.25.146:8096/`). The Windows app, the phone app and the TV app
  open on it and stream from it; anyone else edits or removes that file and points at their own server.
- **Multi-library, with a real connection chip** - the header shows the library you are on with
  `Online`, `Connecting` or `Offline` and the real error when it cannot be reached. Servers offers
  Test, Connect, Edit, Remove and **Set as default**, and one library is never merged into another.
- **First-run setup** - a device with nothing to play is asked to *Connect to my library* (name,
  address, admin key, Test connection, save as default) or *Create my library* (add the folders on the
  computer that holds the files).
- **Real metadata matching** - *Match metadata* looks the file up by name, lists the possible films or
  shows with their own posters, and saves the one you pick as that item's title, year, plot and
  artwork. Applying it to a show covers every episode of that show. The TMDB key is entered once and
  kept on the server.

- **Windows installer** - `MattStream-Windows-Setup.exe` is built and published with the phone and TV
  APKs. It installs per-user (no admin prompt), adds desktop and Start-menu shortcuts, and keeps the
  library in `%APPDATA%\MattStream\data`.
- **Artwork generated from the video** - when a file has no poster, backdrop or `.nfo` art anywhere,
  the bundled FFmpeg cuts a poster and a backdrop from the film itself and caches them in `data/art`.
  Real artwork on disk always wins over a generated frame.
- **Watchlist** - films and shows offer *Add to watchlist* in their details panel, saved per viewer,
  with a *Your watchlist* shelf on Home.
- **Public sharing without admin rights** - `share.bat` starts the server and opens a Cloudflare
  tunnel, so the library can be watched from anywhere with no firewall rule or router change.
- **Native file picker** - folders and multiple video files are chosen in the real operating-system
  dialog through `electron/preload.js` instead of browsing inside the app.
- **One-click play from posters**, with the chosen file's subtitles and artwork intact.

### Changed

- **Documentation** - README now covers the Servers page and admin key, media management, uploads,
  sharing, and the `metadata.json` / `art/` data files.
- **Management table** falls back to an episode's still when it has no poster, and no longer reports
  a still as "no poster".
- **Packaged desktop app** keeps its data under the user's AppData folder, because an installed copy
  cannot write beside the executable in Program Files.

### Fixed

- **A phone or TV can no longer be pointed at 127.0.0.1** - on another device that address means that
  device, so the app now refuses it there and names the computer's LAN address instead. The Servers
  panel lists those addresses with a Copy button.

- **A panel could close the instant it opened** - a history pop queued by the previous overlay was
  handed to the new one, which shut it before it could be read. Pops older than the panel are now
  ignored.
- **Empty artwork slots** - a library with no `poster.jpg` anywhere showed generated gradient tiles;
  frames are now extracted from the files themselves.

### Security

- **A tunneled request is no longer treated as the local owner.** Because a tunnel reaches the server
  from `127.0.0.1`, every visitor used to look like the administrator and was handed the admin key.
  Requests carrying proxy headers, or arriving for a host other than localhost, must now present the
  admin key like any other device.

### Repository

- MattStream moved out of the AnyStreamSite repository into this one, with its own copy of the
  server, web UI, Electron shell and Android phone/TV apps.
- `.tools/` (the tunnel binary) is ignored, like `data/`, `node_modules/`, `dist/` and `bin/ffmpeg.exe`.

---

## How to add an entry

1. Add your change under the current date, in the right group: **Added**, **Changed**, **Fixed**,
   **Security** or **Repository**.
2. Say what changed for the person using the app, not which file you touched.
3. If it changes how someone watches, downloads or shares, say so plainly - those are the entries
   people actually read.
