<p align="center">
  <img src=".github/assets/bezel.svg" width="110" height="110" alt="Bezel">
</p>

<h1 align="center">Bezel</h1>
<h3 align="center">Your whole retro library — with a companion who plays along.</h3>
<p align="center"><sub>by <a href="https://retrobezel.com"><b>RetroBezel</b></a> · retrobezel.com</sub></p>

<p align="center">
  <a href="https://github.com/BezelMedia/Bezel/releases/latest"><img src="https://img.shields.io/github/v/release/BezelMedia/Bezel?label=download&color=c07de8&cb=1" alt="Latest release"></a>
  <a href="https://github.com/BezelMedia/Bezel/releases"><img src="https://img.shields.io/github/downloads/BezelMedia/Bezel/total?color=c07de8&cb=1" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Steam%20Deck%20%26%20Linux-x86__64-E95420?logo=linux&logoColor=white" alt="Steam Deck & Linux">
  <a href="https://github.com/BezelMedia/Bezel/releases/latest"><img src="https://img.shields.io/badge/macOS-Apple%20Silicon-000000?logo=apple&logoColor=white" alt="macOS"></a>
  <a href="https://ko-fi.com/retrobezel"><img src="https://img.shields.io/badge/support-Ko--fi-FF5E5B?logo=kofi&logoColor=white" alt="Ko-fi"></a>
  <a href="https://www.reddit.com/r/Bezel/"><img src="https://img.shields.io/badge/Reddit-r%2FBezel-FF4500?logo=reddit&logoColor=white" alt="r/Bezel on Reddit"></a>
  <a href="https://x.com/retrobezel"><img src="https://img.shields.io/badge/X-@retrobezel-000000?logo=x&logoColor=white" alt="Bezel on X"></a>
</p>

<p align="center">
  <a href="https://github.com/BezelMedia/Bezel/releases/latest"><b>⬇ Download</b></a> ·
  <a href="https://retrobezel.com">RetroBezel.com</a> ·
  <a href="https://www.reddit.com/r/Bezel/">Reddit</a> ·
  <a href="https://x.com/retrobezel">X</a> ·
  <a href="https://ko-fi.com/retrobezel">Support</a> ·
  <a href="https://github.com/BezelMedia/Bezel/issues">Feedback</a>
</p>

<p align="center">
  Bezel turns a pile of scattered ROMs and discs into a gorgeous, console-style shelf —
  box art, descriptions, game soundtracks, live on-screen translation, seven themes,
  a library that follows you from PC to Steam Deck to Mac, games you can stream to your phone
  and play online with a friend — with every system you love in one place.
  And living inside it: <b>Bezelie</b>, an AI companion who watches you play, talks with
  you, remembers your runs, and even plays along. Built for the couch and the controller.
</p>

> [!NOTE]
> **Beta software** — expect rough edges and changes between builds. Bezel is a **launcher**: it ships **no games and no BIOS**. You bring your own files and own the rights to use them.

---

## New in 0.5 — play anywhere, play together, play the best version

<p align="center">
  <img src=".github/assets/v05.webp" width="92%" alt="Bezel 0.5: Super Mario World streamed from the PC to a phone with on-screen touch controls, beside Best version, Host online and Japanese-to-English translation"><br>
  <em>Every screen here is real: a game streamed to a phone, Best version on a real patch folder, Host online, and a Japanese cartridge's names translated by the Script tool.</em>
</p>

- **📱 Play on your phone** — press **Phone** in Bezel's player and scan the code: the game streams to any phone, tablet or TV browser on your Wi-Fi, sound and all, with touch controls laid out like a SNES pad — or a Bluetooth controller. Nothing to install, and the link only works on your own network.
- **🌐 Host online** — netplay between any two homes with nothing to set up. Bezel hosts through RetroArch's own relay servers and copies an invite code for you; your friend pastes it, Bezel checks you both have the same ROM, and nobody opens a port. *(While the room is open, libretro's public lobby lists it — password-locked — with the host's public IP address.)*
- **✨ Best version** — one button in a game's **Patches** finds the translations, hacks, fixes and MSU-1 soundtracks already on your PC — beside your ROMs, in Downloads, inside zips — checks each against your exact ROM (BPS/UPS by checksum, IPS by name and a test apply), and stacks them in the right order.
- **🈂️ Japanese → English patches** — the Script tool finds a cartridge's alphabet and font in the ROM, draws English letters into it, translates the dialogue, item, spell and place names and the menus to fit their bytes, and lets you **preview the patch in-game** — screens are read back so leftover Japanese is found at its address — before you keep it as a BPS.

<p align="center">
  <img src=".github/assets/phone.webp" width="70%" alt="Super Mario World streamed from Bezel to a phone, with on-screen touch controls"><br>
  <em>Streamed from your PC — scan the code, play.</em>
</p>

---

## New in 0.4 — a new look, and one library on every device

<p align="center">
  <img src=".github/assets/glass.webp" width="92%" alt="Bezel in the new Glass theme: a floating frosted top bar, a rounded hero for the selected game, rows of box art and a centred icon dock over a violet aurora"><br>
  <em>Glass — the new flagship theme.</em>
</p>

- **✨ Glass, and every theme refined** — a new flagship theme of frosted glass over a slow violet aurora, with a floating top bar and icon dock. Bezelie's Room, Console, Night Drive, Amber, Classic and Midnight get the same finish: rounded hero stages, cleaner selection rings, softer dialogs, and one seamless surface from the top bar down.
- **☁️ Bezel Everywhere** — favorites, playtime, collections and per-game settings sync between your PC, Steam Deck and Mac through the cloud folder you already use for saves. No account, no server; an hour on each device adds up to two. *Settings → Folders.*
- **⏯️ Continue anywhere** — quit on one device, pick up on another. Bezel shows where you left off (“left off on DESKTOP, 20 min ago”) and waits for your newest save to arrive instead of loading an older one.
- **🔎 Ask your library** — search by what you mean: *“two player fighting game”*, *“something like Breath of Fire II”*, *“favorites I never played”*. Every game gets a **More like this** row. Runs entirely on your machine (a one-time ~33 MB download, only when you switch it on).
- **🎞️ Previews without playing** — one click gives a whole system gameplay previews: Bezel boots each game quietly in the background and records a real clip for its tile.
- **🈳 Deeper ROM translation** — the script tool reads a game's control codes, dumps whole text boxes, finds its font, adds Latin letters into free font slots, and exports your work as a **BPS** patch.

<p align="center">
  <img src=".github/assets/themes.webp" width="92%" alt="Bezel's seven themes: Bezelie's Room, Glass, Console, Night Drive, Amber, Classic and Midnight"><br>
  <em>Bezelie's Room · Glass · Console · Night Drive · Amber · Classic · Midnight</em>
</p>

---

## Meet Bezelie — your companion

<p align="center">
  <img src=".github/assets/bezelie.webp" width="88%" alt="Bezelie standing beside your library in Bezel, reacting to the game you left off in"><br>
  <em>Bezelie, live in your library — she clocks what you're playing and has opinions about it.</em>
</p>

**Bezelie is a fully-voiced AI companion who lives inside Bezel.** Switch her on and your library stops being a file browser and starts being a place someone lives — part hype crew, part backseat gamer, part friend who's genuinely glad you're back.

- **👀 She watches, and reacts** — Bezelie sees your screen in real time and commentates out loud: hyping a clutch play, groaning at a cheap death, clocking exactly which boss just wrecked you.
- **🎙️ She talks — and listens** — she speaks in her own built-in voice (free — or bring your own ElevenLabs voice). Hold a button and just talk back: about the game, the lore, or nothing at all.
- **🧠 A mind that grows** — she keeps memories, a diary of who she's becoming, moods, opinions and a bond that deepens the more you play. Her whole self saves to one portable **soul** file that survives a reinstall or moves to a new PC.
- **🎮 She can play, too** — stuck on a part? Bezelie can take the controller. She learns your games, practises on her own, studies how the best players do it, and drives.
- **🎭 Make her yours** — pick her personality (a teasing tsundere by default, sweet, or write your own), tune her voice and how chatty she is, and adjust her look.

> Bezelie has a free tier (her built-in voice and reactions); her deeper mind features are an optional Premium that helps cover the AI that powers them.

---

## Showcase

<p align="center">
  <a href="https://www.youtube.com/watch?v=dar0xdvP3MI">
    <img src="https://img.youtube.com/vi/dar0xdvP3MI/maxresdefault.jpg" width="80%" alt="Watch the Bezel beta preview on YouTube"><br>
    <em>▶ Watch the preview</em>
  </a>
</p>

<p align="center">
  <img src=".github/assets/room.webp" width="92%" alt="Bezelie's Room — the default theme: a cozy welcome, a Continue card for the game you left off in, and your recent games"><br>
  <em>Bezelie's Room, the default theme — welcome home.</em>
</p>

<p align="center">
  <img src=".github/assets/details-glass.webp" width="34%" alt="A game's Details sheet in Glass">
  <img src=".github/assets/translate.png" width="64%" alt="On-screen translation"><br>
  <em>Rich game details &nbsp;·&nbsp; live on-screen translation for import games.</em>
</p>

---

## Download & install

**Windows**
1. Grab the latest **`Setup.exe`** from [**Releases**](https://github.com/BezelMedia/Bezel/releases/latest).
2. Run it. Windows SmartScreen may warn that the app is unrecognized (it isn't code-signed yet) — click **More info → Run anyway**.
3. On first launch Bezel creates its folders under **`Documents\Bezel`** and quietly downloads RetroArch from libretro in the background. Drop your games into the matching per-system folder under `Documents\Bezel\roms`, then hit **Scan**.

**Steam Deck / Linux**
1. Download **`Bezel-x86_64.AppImage`** from [**Releases**](https://github.com/BezelMedia/Bezel/releases/latest).
2. Right-click it → Properties → Permissions → check **Is executable**, then run it.
3. To play from Game Mode: **exit Steam**, press **🎮 Add Bezel to Steam** in Settings (shortcut, artwork and launch options are set automatically), start Steam, and pick the **Gamepad** controller template on Bezel's page once. RetroArch (Flatpak) installs itself on first launch.

**macOS (Apple Silicon)**
1. Download **`Bezel-macOS-<version>-arm64.dmg`** from [**Releases**](https://github.com/BezelMedia/Bezel/releases/latest) and drag Bezel to Applications.
2. It isn’t notarized yet, so **right-click the app → Open** the first time (or *System Settings → Privacy & Security → Open Anyway*). If it still refuses, run `xattr -cr /Applications/Bezel.app`.
3. On first launch it downloads RetroArch and the offline metadata automatically. The Mac build is new and experimental — expect rough edges. _(Apple Silicon only for now.)_

> Already installed? Update in-app from **Settings → Software update** — no need to reinstall (on Linux the AppImage replaces itself in place).

---

## Features

### 💜 Bezelie — a companion who plays along
A fully-voiced AI friend who **watches you play and reacts out loud**, talks and listens, **remembers your runs**, grows a personality of her own — and can even **pick up the controller** herself. → [**Meet Bezelie**](#meet-bezelie--your-companion)

### 🗂️ A library that looks like a console, not a file manager
- **Visuals-first shelf** — box art, wide hero banners, and clear logos, browsable with mouse, keyboard, or controller.
- **Built-in offline database** — Bezel identifies each ROM **by hash** (No-Intro / Redump), gives it its real name, and pulls box art, title screens, and screenshots automatically. No scraping, no API key, no account.
- **Browse "not-collected"** — see *every* game for a system, with art, even the ones you don't own yet — a built-in wishlist and discovery tool.
- **Facts & descriptions** — genre, developer, publisher, year, player count, and a summary for thousands of titles, all offline.
- **Optional online polish** — add a free [SteamGridDB](https://www.steamgriddb.com) key for big hero banners + logos, or TheGamesDB for the rare title the built-in database misses.

### 🛋️ Couch mode (big-picture)

<p align="center">
  <img src=".github/assets/tv.png" width="80%" alt="Bezel's couch mode — a full-screen big-picture view with a cinematic hero banner above horizontal rows of box art"><br>
  <em>Lean back — one button turns Bezel into a console.</em>
</p>

- **One-button big-picture** — go full-screen into a console-style view: a cinematic hero for the game in focus over horizontal shelves of cover art.
- **The rows that matter** — *Continue playing*, *Most played*, your collections, and every system, all browsable from the sofa.
- **Controller-first** — D-pad/stick to glide the cover cursor, **A** to play, **Y** for details, **B** to drop back to the desktop view.

### 📺 A TV, built in
- **YouTube & Twitch, right in Bezel** — browse and watch either service in a controller-driven panel; no keyboard or phone needed, with an on-screen keyboard for search and sign-in.
- **Ads handled** — trackers and page ads are blocked and video ads are auto-skipped, for a clean lean-back watch.
- **Your own channels** — pin the streamers, shows, and playlists you actually follow as custom tiles.
- **Pin it into your game** — pin a video or stream and it follows you in, floating in the corner while you play — a walkthrough, a speedrun, or just something on in the background.

### 🎵 Music — your library, with a soundtrack
- **It plays your games' music** — select a game and its theme fades in, captured straight from the emulator and looped as you browse. Generate a whole system's soundtracks in one click.
- **A proper player** — a soundtrack library with album art, plus play/queue/shuffle from a player bar.
- **Audio CDs too** — pop in a music CD and Bezel identifies it (MusicBrainz), plays it, or rips it to your library.

### 🗃️ Collections, your way
- **Custom collections** — group games into named lists (Backlog, RPG night, co-op favourites) and add any game from its details page.
- **Auto cover-mosaic art** — each collection illustrates itself from its games' covers, Apple/Nintendo-playlist style, or pick from a gallery of icons and colours.
- **Smart collections** — *Recently played*, *Unplayed*, and *Recently added* build themselves, no tagging required.

### 🖼️ Beautiful hero banners
- **Wide, cinematic hero art and crisp logos** for the game you're looking at — your shelf goes from a grid of boxes to a cover-flow-worthy showcase.
- **Free to switch on:** create a [**SteamGridDB**](https://www.steamgriddb.com) account, generate an API key (takes a minute), paste it into **Settings → SteamGridDB key**, and hit **Fetch banners**. Bezel finds a matching hero banner + logo for each title automatically.
- **Yours to curate** — don't like a match? Swap or remove a banner per game and Bezel remembers your choice.

### 🎮 Play any way you like
- **RetroArch by default** — downloaded automatically from libretro on first run, with cores fetched on demand per system. Per-game core overrides, bezels, and patches; multi-disc games just work.
- **In-app play** — opt any 2D / lighter system into Bezel's built-in WASM cores for instant, no-setup play. Those cores are pre-downloaded on first run, so in-app play works offline too.
- **Pick your video driver** — OpenGL, Vulkan, or Direct3D 11, or an **Auto** mode that chooses the best one per system.
- **Custom emulators** — point any system at your own emulator (e.g. Azahar for 3DS `.cia`) with a `{rom}` argument template.
- **Save states & resume**, **in-app screenshots & recording**, **start-in-fullscreen**, and a controller-friendly in-game menu.

### 🏆 RetroAchievements
- **Earn achievements** in RetroArch-launched games, with on-screen unlock pops and an optional **hardcore mode**.
- **Built-in dashboard** — your profile, points, recent unlocks, and per-game progress, plus each game's full achievement list right in its details.
- Sign in with your free [RetroAchievements](https://retroachievements.org) account — your password is never stored, only a login token.

### 💿 Real discs, first-class
- **Identify** a disc the moment you insert it.
- **Install / rip** optical discs to clean `.chd` (or CUE+BIN) so they patch and play.
- **Play straight off the drive** — no rip needed for PS1, Saturn, Sega CD, and 3DO.

### ☁️ Bezel Everywhere — saves and library that follow you
- Point Bezel at a folder your **Google Drive / Dropbox / OneDrive / NAS** keeps synced, and your in-app **and** RetroArch saves sync across every device that uses the same folder.
- Turn on **library sync** and favorites, playtime, last played, collections and per-game settings follow too — each device writes only its own file, so cloud apps never make “conflicted copies”.
- **Continue anywhere** — Bezel knows which device you last played on and waits for the newest save to land before it launches.

### 🔎 Ask your library
- Search by meaning as well as title — *“cute puzzle game”*, *“quick snes shooter”*, *“something like Chrono Trigger”* — plus filters it understands on its own: never played, favorites, a decade, a system by any of its names.
- **More like this** in every game's details: its eight nearest neighbours, genre-aware.
- Entirely on-device: a small model (~33 MB) downloads once, only after you switch it on.

### 🌐 Read import games
- **Live on-screen translation** while you play — a **Vision model** reads and translates the whole screen (great for stylized fonts), or **OCR → DeepL** for speed. One-shot, an **Auto** mode that re-translates as the text changes, a **region selector** to box just the dialogue, and a per-game **glossary** so names stay consistent.

### 🎨 Make it yours
- **Custom bezels** — auto-generated from a game's box art, or supply your own artwork with a per-game screen cutout.
- **Seven themes**, each in light and dark — **Bezelie's Room** (the default), **Glass**, **Console**, **Night Drive**, **Amber**, **Classic** and **Midnight** — plus one-click community themes, and **controller-first** navigation throughout (with an in-game Up+Start menu and remapping).

### 🔧 Tinkerer-friendly
- **Patches & fan-translations** — apply IPS / BPS / UPS / xdelta / PPF, with an optional patch-library folder.
- **Make your own translation** — the script tool finds a game's text and font, decodes its control codes, adds Latin letters into free glyph slots and exports a **BPS** patch.
- **Gameplay previews** — generate silent gameplay clips for a whole system in one go; they fade in over the cover when you select a game.
- **Manuals & strategy guides** — drop in your own PDF / CBZ / CBR scans and read them in an in-app, controller-navigable viewer.
- **GOG library** — point at your GOG install folder to shelve and launch those games too.

### 🔒 Offline, private, free
- The database is **built in** — Bezel works without an internet connection (except optional one-time downloads). **No account, no telemetry, no store.**

---

## Supported systems

Nintendo — **NES · SNES · N64 · Game Boy · GBC · GBA · DS · 3DS · GameCube · Wii**
Sega — **Master System · Genesis/Mega Drive · 32X · Sega CD · Saturn · Dreamcast**
Sony — **PlayStation · PS2 · PSP**
NEC — **PC Engine / TurboGrafx-16 · PC-FX**
Other — **Neo Geo CD · 3DO · MSX · MSX2 · Sharp X68000 · Arcade (MAME) · GOG**

---

## Quick start

1. **Settings → ROM library folder** is pre-set to `Documents\Bezel\roms` (change it if you keep games elsewhere).
2. Drop your ROMs into the matching subfolder (`…\roms\snes`, `…\roms\psx`, …).
3. Hit **Scan** — Bezel identifies each game and fills in art + info automatically.
4. For BIOS-dependent systems (PS1, Sega CD, Saturn, etc.), set a **BIOS folder** in Settings and drop your BIOS files there.
5. Press **Play** (or **A** on a controller). That's it.

---

## FAQ

**Does Bezel include games or BIOS?**
No. It's a launcher for files you already own — it ships neither.

**Do I need RetroArch installed?**
No. Bezel downloads it for you on first run. If you already have RetroArch, you can point Bezel at it in Settings.

**Why the SmartScreen warning?**
The installer isn't code-signed yet (it's in Beta). Click **More info → Run anyway**. Signing is planned.

**Where do my games and saves live?**
Under `Documents\Bezel` by default — all paths are changeable in Settings. Cloud saves go to whatever synced folder you choose.

**Can I use Bezel on more than one computer?**
Yes. Point every device at the same synced folder and turn on library sync (**Settings → Folders**) — your saves, favorites, playtime and collections stay in step, with no account.

---

## About RetroBezel

Bezel is made by **RetroBezel** — the official site is **[retrobezel.com](https://retrobezel.com)**, with the full help guide at **[Bezelpedia](https://retrobezel.com/bezelpedia/)**.

## Not affiliated

Bezel is an independent project and is **not affiliated with or endorsed by** Nintendo, Sega, Sony, SNK, NEC, or any other rights holder. All trademarks belong to their respective owners.

## Feedback

Hit a bug or have an idea? [**Open an issue**](https://github.com/BezelMedia/Bezel/issues) — Beta feedback is hugely appreciated. ❤️
