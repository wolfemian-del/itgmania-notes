# ITGmania architecture

> Status: published draft, revision 2027-01-02-b. Install/root discovery and preference-layering
> exactness deepened in `notes/itgmania_install_reference.txt`
> (install), correcting the installer/registry account below;
> panel-reviewed
> (Grok, accuracy; ChatGPT-6, cold reader) against revision
> 2026-12-15-a; content enumeration (§4–§5), the cache (§5), and
> write-side hazards (§4, §8) deepened from Claude's deep-inspection
> dispatches 1–3, reference detail in
> `notes/itgmania_content_enumeration_reference.txt` (enum),
> `notes/itgmania_cache_format_spec.txt` (cache), and
> `notes/itgmania_write_side_reference.txt` (write), profiles
> (§8) in `notes/itgmania_profile_reference.txt` (profile), and courses
> (§5, §8) in `notes/itgmania_course_format_reference.txt` (cref).
> Written by Muse
> from the v1.3.0 source, with the notes in this repository as leads.

This document describes how ITGmania is put together: what owns what, where
the entry points are, how data flows, and what will bite an external tool or
a new contributor. It is written first for people building tools against
the engine, second for people changing the engine itself.

**Version basis.** Statements here are checked against ITGmania
**v1.3.0**, commit `8a3bf8884a`, unless a statement says otherwise; the
exceptions are tagged where they occur. The `beta` branch has since moved
substantially; divergences that would mislead a v1.3.0 reader are
quarantined in Appendix B, not woven into the text. Confidence tags:
`[CODE]` read in source, `[INFERRED]` reasoned from code, `[UNVERIFIED]`
not determined, `[RAN]` executed in an agent sandbox (script and
version named where used), `[TESTED]`/`[OBSERVED]` run in game. In this document —
unlike the findings notes, where every claim is tagged — a plain statement
with a file + class/function citation is a `[CODE]` reading, and tags mark
claims weaker or stronger than that. Citations name file and
class/function, not line numbers.

## External-tool quick start

If you are building a tool against the game, this is the short version;
each point links to the section that earns it.

- **There is no single Songs directory.** Content is a virtual filesystem:
  install tree, per-OS user tree, `AdditionalFolders*` preferences, and
  `Packages/` ZIPs mounted over each other, most recently mounted winning
  (§4). On Windows the install root is normally the parent of `Program/`
  (where the executable lives), user data is `%APPDATA%\ITGmania`, and a
  `Portable.ini` in the install root (on Windows the parent of the
  folder that holds the executable; on Linux the executable's own
  folder) keeps everything in the install tree. A tool that does not
  know where the executable is can usually learn it on Windows: the
  installer (script in the source, `CMake/Modules/NSIS.template.in`)
  writes the install folder to the registry
  (`HKLM\SOFTWARE\ITGmania Developers\ITGmania`, default value; read
  both that view and `HKLM\SOFTWARE\WOW6432Node\...`) and defaults
  to `C:\Games\ITGmania` [CODE template; which registry view is used
  is INFERRED; UNVERIFIED released installer]. The game program itself writes no install location
  (it reads the registry only for hardware/driver information,
  `RegistryAccess.cpp`); extracted or copied installs should have
  no such key [INFERRED], so fall back to probing, then asking (install:1, install:5).
- **Scores** live in `Save/LocalProfiles/<id>/Stats.xml` (`.xml.gz` when
  profile compression is on), machine scores in
  `Save/MachineProfile/Stats.xml`. Songs are keyed by exact-case folder
  path, charts by steps type + difficulty (Edit charts add description +
  CRC32) — renaming a folder orphans its scores, re-charting a non-Edit
  chart keeps them (§8).
- **Favorites and playlists are not engine data.** They are Simply Love
  plain-text conventions (`<profile>/favorites.txt`,
  `<profile>/Playlists/*.txt`) written by theme Lua; another theme need
  not have them (§8).
- **The cache is derived, lossy, and can be stale** under FastLoad; the
  simfile is the original; the running game may differ from both (§5).
- **Disk lags memory.** Profiles and preferences save at explicit points
  and are rewritten whole from memory. Courses are safe to write while
  the game runs, but a change is noticed only after a reload, a restart
  under FastLoad may serve the cached course, and renaming a course
  file orphans its scores (cref:11, cref:21, cref:23.6); profiles,
  preferences and keymaps are not safe to write while running, and the
  verdict per file kind is in write:4 (§8).
- **Much of what the player sees is theme, not engine** — screen flow,
  options presentation, grade bands, favorites, GrooveStats submission
  (§9–§11). Detailed format references live in this repository's notes:
  `notes/itgmania_cache_format_spec.txt`,
  `notes/itgmania_course_format_reference.txt`,
  `notes/itgmania_load_memory_findings.txt`,
  `notes/itgmania_score_matching_findings.txt` (see `INDEX.md`).

## 1. What ITGmania is

ITGmania is a fork of StepMania 5.1, maintained for In The Groove-style
play at home and in arcades (`README.md`). That lineage explains most of
its architecture: the engine core, the theme system, the simfile formats,
and much of the directory layout are StepMania's, with ITGmania changes
layered on top — built-in networking, a fully 64-bit build, in-game song
reload, per-player visual delay and timing-window toggles, and content
features such as pack `Series` (§5, Appendix A). It runs on Windows
(7 or later), macOS (11 or later), and Linux, on x86-64 and ARM where the
platform allows; the release matrix in `.github/workflows/release.yml`
builds Ubuntu x86-64 and ARM, macOS Apple Silicon and Intel, and Windows.

The single most important structural fact is the **engine/theme split**.
The engine is a C++ program (C++17, with Objective-C++ `.mm` files for
macOS platform code) that owns content loading, gameplay, scoring,
persistence, input, sound, and rendering. What the player sees and how
menus flow is a **theme**: Lua 5.1 scripts, `metrics.ini` values, and
assets, interpreted by the engine at runtime (§9–§10). The repository
ships `_fallback`, the engine's built-in base theme that every other theme
falls back to, and pins Simply Love — the theme nearly every installation
actually runs — as a git submodule at `Themes/Simply Love`. Simply Love is
a separate project with its own repository; this document treats it as a
boundary, not a subsystem, and flags the places where user-visible
behaviour lives in its Lua rather than in engine code.

The repository is large (5,262 tracked files) but most of it is not engine
code, and a reader who knows what to ignore can navigate it quickly:

| Path | What it is |
|---|---|
| `src/` | The engine: 1,077 files, roughly 280k lines. Flat — subsystems are filename prefixes (`Rage*` platform layer, `Screen*`, `Actor*`, `Song*`, `Lua*`), not directories. The main subtrees are `src/arch/` and `src/archutils/` (platform drivers: input, sound, lights, windows, memory cards, per-OS code); `src/RageUtil/` is a small utility subtree and `src/tests/` holds unbuilt legacy tests (§12). |
| `Themes/` | `_fallback` (594 files: metrics, Lua scripts, graphics, fonts, sounds) plus the Simply Love submodule. |
| `extern/` | Vendored third-party libraries — GLEW, PCRE, Lua 5.1, libmad, jsoncpp in-tree; FFmpeg, mbedTLS, IXWebSocket, zlib, Ogg/Vorbis, libusb, hidapi, stb, libtomcrypt/math as submodules. Build inputs, not architecture. |
| `NoteSkins/`, `Songs/`, `Courses/`, `Characters/`, `BGAnimations/`, `BackgroundEffects/`, `BackgroundTransitions/`, `Announcers/` | Shipped content and assets. |
| `Data/` | Engine data files: shaders, translations, `Defaults.ini`/`Static.ini`, CA bundle, icons. |
| `Docs/` | Inherited StepMania documentation: the Lua API reference (`Docs/Luadoc/`), themer docs, user docs, developer docs, simfile-format notes. Useful, unevenly current. |
| `CMake/`, `StepmaniaCore.cmake`, `Installer/`, `Utils/`, `.github/` | Build system, packaging, utilities, CI. |

Two consequences follow for tool developers. First, the formats a tool
must interoperate with — simfiles, courses, caches, `Stats.xml`,
preferences — are engine formats defined by `src/`, and they are stable
across themes; theme-defined conventions (Simply Love's favorites and
playlists, for example) are plain files with no engine schema. Second,
because `src/` is flat and prefix-named, "where is X" is usually answered
by a filename search rather than by knowing a package hierarchy — a habit
the rest of this document relies on

## 2. Startup and shutdown

The whole program is orchestrated from `sm_main` in `src/StepMania.cpp`,
and reading it top to bottom is the fastest way to learn the architecture:
the engine is a set of global singleton managers, constructed in a
deliberate order, each depending on the ones before it. There is no
dependency injection and no service registry; code anywhere reaches the
managers through globals such as `SONGMAN`, `GAMESTATE`, `THEME`, and
`FILEMAN`. The construction order in `sm_main` is therefore load-bearing,
and the comments there state several of the constraints explicitly.

Startup proceeds in phases:

1. **Platform and scripting first.** `HOOKS` (`ArchHooks::Create`, crash
   handling) and then `LUA` (`LuaManager`) are created before anything else
   (`LUADEBUG`, the Lua debugger server, is created here only when
   `--lua-debugger` is passed, and is null otherwise),
   because preferences, metrics, and theme files can all contain Lua
   expressions that later phases evaluate.
2. **The virtual filesystem.** `FILEMAN` (`RageFileManager`) mounts the
   initial filesystems; if `/Portable.ini` exists the install is portable
   and user data stays in the install tree, otherwise
   `MountUserFilesystems` maps the per-OS user-data directory over the same
   virtual paths (§4). Almost nothing in the engine opens a real path
   directly — it opens a VFS path — so this phase decides where every
   later read and write actually lands. `LOG` follows, early enough that
   crashes from here on are reportable.
3. **Preferences, then more mounts.** `PREFSMAN` (`PrefsManager`) loads
   `Save/Preferences.ini` layered over `Data/Defaults.ini` and
   `Data/Static.ini` (the latter overrides the user file — a fact external
   tools that read preferences must reproduce). Preference-driven mounts
   follow: additional folders, song folders, and course folders are mounted
   onto `/`, `/Songs`, and `/Courses`, and `Packages/` ZIP files are
   mounted at the virtual root. Because a mounted tree can itself contain
   a `Data/Static.ini`, preferences are then re-read. This two-pass
   arrangement is why "where do songs come from" has no single-directory
   answer.
4. **Game objects and theme.** `MESSAGEMAN` (the broadcast bus, §3),
   `GAMESTATE`, the loading window, then `GAMEMAN` (game types and styles),
   `THEME` (`ThemeManager`, §9), `ANNOUNCER`, and `NOTESKIN`.
   `SwitchToLastPlayedGame` selects the game type and theme before any
   content loads, because content filtering depends on both.
5. **Sound, lights, input mapping.** `SOUNDMAN`/`SOUND`, `BOOKKEEPER`,
   `LIGHTSMAN`, `INPUTFILTER`, `INPUTMAPPER`, `INPUTQUEUE`. Note that
   `INPUTMAN` (the device layer) is *not* created yet: input handlers can
   depend on the video system, so devices wait for the display.
6. **Content.** `SONGINDEX` and `IMAGECACHE` (the on-disk caches), then
   `SONGMAN->InitAll`, which loads every song and course (§5) and is
   normally the slowest part of startup. `CRYPTMAN`, `MEMCARDMAN`,
   `CHARMAN`, then `PROFILEMAN->Init` — explicitly after `SONGMAN`,
   because profiles reference songs — followed by `UNLOCKMAN`, `NETWORK`,
   and `STATSMAN`.
7. **Display and screens.** Only after content loads does `StartDisplay`
   create the window (`DISPLAY`, `TEXTUREMAN`, `MODELMAN`), so a slow
   library load happens behind the loading window rather than a black
   fullscreen. `INPUTMAN`, `FONT`, and `SCREENMAN` follow;
   `SCREENMAN->ThemeChanged` loads overlay screens and global sounds, the
   initial screen is set, and `GameLoop::RunGameLoop` takes over.

The game loop (`src/GameLoop.cpp`) is a conventional fixed-structure loop:
each iteration updates input, sound, textures, `GAMESTATE`, network,
screens, memory cards, and lights (`GameLoop::UpdateAllButDraw`), then
draws through `SCREENMAN`. An optional concurrent renderer moves drawing
to a second thread; the update order is unchanged. Theme and game-type
changes are handled inside the loop by destroying and recreating
`SCREENMAN` (`DoChangeTheme`/`DoChangeGame`), which is a useful tell for
how much state lives in screens versus in the managers: screens are
disposable, managers are not.

Shutdown is the mirror image only loosely: the loop exits, preferences are
saved (`PREFSMAN->SavePrefsToDisk`), and `ShutdownGame` tears the managers
down. Two consequences matter to tool authors. First, several files a tool
might read — preferences above all — are written at exit, not continuously,
so a running game holds newer state than disk does. Second, because
construction order encodes dependencies, adding a manager or moving a
construction earlier is an architectural change, not a tidy-up

## 3. The global-singleton architecture

The engine's coordination mechanism is a set of global singleton managers,
each reachable from anywhere through a global pointer (`SONGMAN`,
`GAMESTATE`, `THEME`, `FILEMAN`, …), each constructed once in `sm_main`
in a deliberate order (§2), and none of them substitutable: there is no
dependency injection, no interface layer, and no test double for any of
them. The build files name 26 of them "Global Singletons"
(`src/CMakeData-singletons.cmake`); a further ten globals of the same
character live outside that list. `CommandLineActions` appears in the
singletons list but is not a singleton — it is a namespace of functions
called once during startup. The ten outside the list are `HOOKS`,
`FILEMAN`, `LOG`, `SOUNDMAN`, `INPUTMAN`, `SONGINDEX`, `IMAGECACHE`,
`DISPLAY`, `TEXTUREMAN`, and `MODELMAN`; `SOUND` (`GameSoundManager`) and
`BOOKKEEPER` are in the CMake list. 25 listed singletons + 10 unlisted =
the 35 rows below.

| Global | Class | Owns |
|---|---|---|
| `HOOKS` | `ArchHooks` | Platform hooks, crash handling, multiple-instance check |
| `LUA` | `LuaManager` | The single Lua state (§10) |
| `LUADEBUG` | `LuaDebugManager` | Lua debugger server; only with `--lua-debugger`, null otherwise |
| `FILEMAN` | `RageFileManager` | The virtual filesystem (§4) |
| `LOG` | `RageLog` | Logging to disk and console |
| `PREFSMAN` | `PrefsManager` | Preferences (below) |
| `MESSAGEMAN` | `MessageManager` | The broadcast bus (below) |
| `GAMESTATE` | `GameState` | Session state not saved between runs: current song/steps, players joined, coins, sort order |
| `GAMEMAN` | `GameManager` | Game types (`dance`, `pump`, …) and styles |
| `THEME` | `ThemeManager` | Theme paths, metrics, language (§9) |
| `ANNOUNCER` | `AnnouncerManager` | Announcer voice clips |
| `NOTESKIN` | `NoteSkinManager` | Note skin loading |
| `SOUNDMAN` | `RageSoundManager` | Audio devices and mixing (§11) |
| `SOUND` | `GameSoundManager` | High-level game sounds |
| `BOOKKEEPER` | `Bookkeeper` | Coin insertion accounting (`Save/Coin.ini`) |
| `LIGHTSMAN` | `LightsManager` | Cabinet lights |
| `INPUTFILTER` | `InputFilter` | Raw input → game input, debouncing |
| `INPUTMAPPER` | `InputMapper` | Device-to-button mappings, persisted keymaps |
| `INPUTQUEUE` | `InputQueue` | Recent menu inputs, for code detection |
| `INPUTMAN` | `RageInput` | Input device drivers (§11) |
| `SONGINDEX` | `SongCacheIndex` | Song cache index (§5) |
| `IMAGECACHE` | `ImageCache` | Cached banner/background images |
| `SONGMAN` | `SongManager` | All songs, groups, courses (§5) |
| `CRYPTMAN` | `CryptManager` | Profile signing keys |
| `MEMCARDMAN` | `MemoryCardManager` | Memory-card detection and mounting |
| `CHARMAN` | `CharacterManager` | Dancing characters |
| `PROFILEMAN` | `ProfileManager` | Machine/local/memory-card profiles (§8) |
| `UNLOCKMAN` | `UnlockManager` | Unlockable content state |
| `NETWORK` | `NetworkManager` | Network play and web requests |
| `STATSMAN` | `StatsManager` | Non-persisted stage statistics |
| `DISPLAY` | `RageDisplay` | Rendering device (§11) |
| `TEXTUREMAN` | `RageTextureManager` | Texture cache |
| `MODELMAN` | `ModelManager` | 3D model cache |
| `FONT` | `FontManager` | Bitmap fonts |
| `SCREENMAN` | `ScreenManager` | Screen stack and overlays (§9) |

Two softer mechanisms sit on top of the globals and carry much of the
day-to-day coupling. The first is **broadcast messages**: any
`MessageSubscriber` (every actor is one) subscribes by name, and
`MESSAGEMAN->Broadcast` delivers a `Message` — optionally carrying a Lua
parameter table — to all subscribers of that name
(`src/MessageManager.{h,cpp}`). Engine-defined messages have a `MessageID`
enum (`Message_CurrentSongChanged`, `Message_PlayerJoined`, …) whose names
are also the strings themes subscribe to; theme Lua can broadcast and
subscribe to arbitrary names of its own. Delivery is synchronous and
in-order over a `std::set` of subscribers, so a broadcast is effectively a
direct call into every listener, with the usual re-entrancy hazards.

The second is **`BroadcastOnChange<T>`** (`src/MessageManager.h`): a value
wrapper whose `Set` broadcasts a named message — unconditionally, despite
the name; there is no equality check. `GameState` uses it pervasively — current song, steps,
sort order, coins, play mode — which is how screens and theme Lua learn
that session state moved without polling. The pattern to recognise when
reading code is that `GAMESTATE->m_SortOrder.Set(...)`-style assignments
have observers, and plain member assignments do not.

**Preferences** follow the same self-registration philosophy.
`Preference<T>` (`src/Preference.h`) is a typed value with a name, a
default, an optional validator, and a mutability flag; constructing one —
as a `PrefsManager` member (there are about 150) or as a file-static in the
subsystem that owns it (about 60 more) — registers it in a global list
(`IPreference`'s `SubscriptionManager` in `src/Preference.cpp`).
`PrefsManager::ReadPrefsFromDisk` then layers the files over every
registered preference in order: defaults from `Data/Defaults.ini`, the
user's `Save/Preferences.ini` `[Options]`, and finally `Data/Static.ini`,
which overrides the user file and marks values static so they are not
written back. Per-game values (theme, announcer, default modifiers) are
stored in `Game-<name>` sections of the same file. `Preference::Set`
broadcasts a preference-changed message; Lua reads and writes preferences
by name through `PREFSMAN` (`PrefsManager::GetPreference` and friends),
subject to the immutable flag. For tools, the layering is the contract:
reading only `Save/Preferences.ini` gives the wrong answer whenever
`Static.ini` or a default is in play, and the section name itself can be
redirected by `Data/Type.txt` or a `--Type` command-line argument
(`PrefsManager::GetPreferencesSection`) — but that redirection applies
only to `Defaults.ini` and `Static.ini`; `Preferences.ini` is always
read from `[Options]` (plus `Game-<name>` sections). Exact layering,
including `Fallback`, `RestoreGamePrefs` overwriting `Announcer`,
`Theme` and `DefaultModifiers` from the game section, and the
second-read replacement hazard: install:6.

The consequences of this architecture are consistent. Coupling is total
but legible: any file may use any manager, and the global names make those
dependencies greppable. Construction order is a dependency declaration
(§2), and code that runs before its manager exists — in a static
initializer, or in a constructor called from `sm_main` too early — fails
by null dereference, not by a clean error. Threading assumes a main thread
owns the managers: the song-loading pool (§5) is the notable exception and
is careful to keep non-thread-safe work on the main thread, and the
optional concurrent renderer (§2) is the other. Finally, there is no seam
at which a tool or a test can substitute a fake manager, which is why
external tools interoperate through the engine's files (§4–§5, §8) rather
than through any API

## 4. The virtual filesystem

Almost nothing in the engine opens a real filesystem path. Code opens a
virtual path — `/Songs/...`, `Save/Preferences.ini`, `Themes/...` — through
`FILEMAN` (`RageFileManager`, `src/RageFileManager.cpp`) or the `RageFile`
wrapper, and the manager resolves it against a stack of mounted drivers.
Each driver is a `RageFileDriver` subclass registered by type name:
`dir` and `dirro` (`RageFileDriverDirect`, read-write and read-only views
of a real directory), `zip` (`RageFileDriverZip`, a `.zip`/`.smzip`
archive), `mem` (`RageFileDriverMem`, mounted at `/@mem` as a cache), and
`timeout` (the memory-card wrapper, §8). Slice, deflate, and read-ahead
(`RageFileDriverSlice`, `RageFileDriverDeflate`, `RageFileDriverReadAhead`)
are not mounts; they are `RageFileObj` wrappers layered over an opened file.
Every driver carries a `FilenameDB` (`src/RageUtil_FileDB.cpp`), a cached
directory index: listings, existence, and file type are answered from the
index, not by stating the disk each time. A real directory's index is
re-read after 30 seconds (`DirectFilenameDB` sets `ExpireSeconds = 30`;
`FilenameDB::GetFileSet` discards older file sets on next access) or
when something calls `FlushDirCache`; a zip archive's index never
expires and ignores flushes. Content added while the game runs is
still invisible until a reload, but because the song sweep is one-shot
(§5), not because of this cache.

Mount order is priority order, reversed. `AddFilesystemDriver` inserts each
new driver at the front of the list, and reads (`OpenForReading`,
`GetFileType`) take the first driver that has the file, so **the most
recently mounted tree shadows everything mounted before it**. Startup
(§2) therefore layers, from lowest to highest priority: the install tree
mounted read-only at `/`; the user-data directories mounted writable over
the same names (`/Songs`, `/Save`, `/Cache`, `/Themes`, and a dozen
siblings); the preference-driven additional folders (`AdditionalFolders*`
at `/`, `AdditionalSongFolders*` at `/Songs`, `AdditionalCourseFolders*`
at `/Courses`, comma-separated real paths, read-only set mounted before
the writable set); and finally every `.zip`/`.smzip` found recursively
under `Packages/`, each mounted at the virtual root. A package can thus
shadow install and user files alike — that is the point of packages.

`MountTreeOfZips` (`src/StepMania.cpp`) runs once, from `sm_main`, after
the additional-folder mounts. It is an explicit stack walk of the
virtual `Packages/` tree: in each directory it mounts every `*.zip`,
then every `*.smzip` (each in case-insensitive name order, skipping
anything `IsAFile` rejects), then lists the subdirectories, including
any a just-mounted archive contributed, and pops the **last** one first.
Each mount goes to the front of the driver list, so the archive mounted
last wins: the highest priority belongs to the last-named archive in the
first-listed subfolder's deepest folder, the lowest to the first `.zip`
directly under `Packages/`. The walk runs over the merged virtual tree,
so `Packages/Foo.zip` in the install and user trees is one name, mounted
once from the higher-priority copy. Nothing runs it again:
`SongManager::Reload` flushes directory caches,
`RageFileDriverZip::FlushDirCache` does nothing, and a pack archive
added or removed while the game runs takes effect at the next launch.
Archives mount at `/`, so a pack is visible only if its entries are
stored as `Songs/<Pack>/<Song>/...` from the archive root. Per-entry
rules (flags, raw-byte names, duplicates, parse limits): loadmem:7x,
enum:4. Do not confuse this with installing an `.smzip`
(`ScreenInstallOverlay::InstallSmzip`): that mounts the archive
temporarily, copies every file out to the matching virtual path, and
unmounts, leaving loose files and no mounted archive.

The additional-folder lists come from the first preference read, in
`PrefsManager`'s constructor, so they depend only on install
`Data/Defaults.ini`, user `Save/Preferences.ini` (section `Options`)
and install `Data/Static.ini`, read in that order, with `Static.ini`
last. The deprecated `AdditionalFolders`, `AdditionalSongFolders` and
`AdditionalCourseFolders` keys overwrite the matching `...Writable`
value after the last layer, but only if the deprecated value is
non-empty — an empty deprecated key does not clear a `...Writable`
value (`PrefsManager::TranslateDeprecatedFlags`).
Within a list, `MountFolders` mounts entries in the order written, so
**later entries outrank earlier ones**, and read-only lists mount before
writable ones, `/` mounts before `/Songs`. Values are not trimmed
(`IniFile::ReadFile` trims only the key, and `split` drops only empty
pieces), and a value ending in `\` is a line continuation, so the next
line is appended to it. A mount root that does not exist is created
(`RageFileDriverDirect::Remount`), for `dirro` as well as `dir`, so
after one launch "the folder exists" is not evidence the user created
it. The per-OS mount stack and the 17 user-data folder names: enum:1.

Directory listings are the union across drivers
(`RageFileManager::GetDirListing`): when two or more drivers return
entries the combined list is sorted and de-duplicated with an
ASCII-only case-insensitive comparison; with one contributing driver
its own order, lower-cased name order, is kept. Names beginning `._`
are removed only from listings that return bare names; listings that
return full paths (song folders, the `Packages/` walk) are not
stripped. Case-insensitivity applies to ASCII letters only
(`MakeLower`, `CompareNoCase`), so `É` and `é` are different names.

**Where a write lands.** `RageFileManager::OpenForWriting` asks every
mounted driver for `RageFileDriver::GetPathValue`, the number of path
components that would have to be created (0 if the file already exists,
-1 if a component is the wrong kind), and tries drivers lowest value
first, ties going to the most recently mounted. If the file already
exists in some driver, drivers ranked below that one are not eligible,
so the file written is the file that will later be read. Read-only
mounts (`dirro`, zips) refuse writes and the loop falls through.
Consequence: an existing file that sits only in a read-only mount that
outranks the writable trees cannot be saved by the game at all.
Directory listings used by this rule are the same cached ones used for
reading (`DirectFilenameDB`, 30 s expiry), so a file a tool wrote
moments ago may not yet count, and the game sees its own writes
immediately while an external write surfaces after up to 30 s or a
Reload (write:1–3). Three paths are protected from Lua and from
package extraction (`ProtectPath` in `sm_main`): `Data/Defaults.ini`,
`Data/Static.ini`, and `Save/Preferences.ini` — that stops Lua and
extraction only; the game's own saves and an outside tool are
unaffected.

Where the writable trees actually are depends on platform and on
`Portable.ini`. If that file exists in the install root, the user
directories are the install tree's own subdirectories and nothing is
mounted from the OS user profile. Otherwise (`ArchHooks::MountUserFilesystems`
per platform): Windows uses `%APPDATA%\ITGmania` (`CSIDL_APPDATA` via
`SpecialDirs::GetAppDataDir`, plus `PRODUCT_ID`); macOS uses
`~/Library/Application Support/ITGmania`; on every non-portable launch
legacy Preferences and Screenshots folders are migrated into it
(lossily, for example where the destination already held a file) and
legacy Cache and Logs folders are deleted (install:4); Linux and other Unix
use `$HOME/.itgmania` (hard-coded lowercase; `HOME` unset falls back to
`./.itgmania`). The install tree itself is located from the executable:
on Windows the mount root is the parent of the executable's directory
(in the normal Windows layout the exe lives in `Program/`; a manually
arranged install can differ), on Unix the executable's directory, on
macOS the folder containing the `.app` bundle (the executable
directory collapses up out of `Contents/MacOS`), with the bundle's
Resources subdirectories mounted over the content names, so
`Portable.ini` and portable data sit beside the bundle, not inside it
(install:2-3; the unrelated `WITH_MACOS_PORTABLE_APP` build option is
install:2). Well-known
virtual paths are centralised in `src/SpecialFiles.cpp` —
`Save/Preferences.ini`, `Data/Defaults.ini`, `Data/Static.ini`,
`Save/Keymaps.ini`, `Cache/`, `Songs/`, `Courses/`, `Themes/`,
`NoteSkins/`, `Packages/`, `Save/Coin.ini` — and a tool should treat that
list, not convention, as the contract.

Path handling is forgiving in specific ways. Every path is normalised
(`NormalizePath`): backslashes become slashes, `.` and `dir/..` components
collapse (`CollapsePath` in `src/RageUtil.cpp`), a leading slash is added
if missing, and attempts to escape above the root are rejected in
listings. Matching is ASCII-case-insensitive at every level — mountpoints
(`LoadedDriver::GetPath`), directory-index entries (`FilenameDB` lowercases
names), and listing de-duplication — even on case-sensitive filesystems,
so `songs/pack/song/` and `Songs/Pack/Song/` are the same virtual path,
while the *stored* spelling in listings is whatever the winning driver
reported. Wildcards in listings are the driver's own (`*` patterns handled
by `FilenameDB`, at most two per pattern), not shell globs.

For an external tool, reproducing "the files the game sees" means
reproducing this stack, in order: install root (normally the parent of
`Program/` on Windows), portable check, per-OS user root, the six
additional-folder preferences from the layered `Preferences.ini` (§2 — remembering
`Data/Static.ini` overrides it), and `Packages/` archives, with
last-mounted-wins shadowing and ASCII-case-insensitive matching. A tool that
reads only `<install>/Songs` will silently miss user-tree songs, additional
folders, and packaged content, and will read shadowed files the game
never sees. Finding the roots in the first place — registry keys in
both views, installer default, per-OS executable-dir rules including
the absolute-`argv[0]` symlink rule, and the `Portable.ini` test — is
install:1-5.

## 5. Content model and loading

The content model has four nouns. A **Group** is a pack: one folder under
`/Songs`, described by an optional `Pack.ini` (display/sort/translit
titles, banner, sync offset, and the v1.3.0 additions `Series` and
`SeriesBanner`; the file is ignored unless `[Group] Version` is non-empty).
Pack data (`Pack.ini`, series) is never cached: `Group` has no cache
path and `Song::LoadFromSongDir` applies the pack's sync offset after
loading, so cached times in a song's cache file exclude the pack offset
(cache:11). A **Song** is one song folder inside a group, holding metadata, timing,
file references (music, banner, background), and its charts. A **Steps**
is one chart: steps type (e.g. `dance-single`), difficulty, meter,
description/chart name, its own `TimingData` where it diverges from the
song's, and note data held compressed in memory and decompressed on demand
(`Steps::Compress`/`Decompress`). A **Course** is an ordered list of
entries (`CourseEntry`: a specific song+chart, or selection criteria)
loaded from `.crs` files; a **Trail** is a course resolved against the
loaded library for a given steps type and course difficulty — the thing
gameplay actually consumes. `SongManager` (`SONGMAN`) owns all of them:
`m_pSongs`, `m_mapNameToGroup`, `m_mapNameToSeries`, `m_pCourses`, plus
derived indexes (by group, by meter, popular, preferred-sort sections).
Ownership is raw pointers with manager lifetime; `Song` owns its `Steps`.

Courses come in three kinds: disk courses from `.crs` files under
`/Courses` (the root and one group level only; the group is the folder
name, and root courses load after every group), autogenerated courses
built from the loaded library (no file), and profile edit courses
(§8, cref:23). Entries are fixed (a named song), random or ranked (a
pool pick), or criteria-based (`#SONGSELECT`, cref:6). An entry can be
dropped at load (missing song or group) or silently omitted at
resolution (criteria match nothing for this steps type and difficulty);
only the first marks the course incomplete. A non-Regular course
difficulty has a trail only if some entry's chart actually shifts slot
under the difficulty shift, so a course whose entries all carry
`nodifficult` has only the Regular trail. Course files are cached
under `Cache/Courses` by a lossy rewrite of the parsed course, and
under the default FastLoad the cache copy is trusted on existence
alone, the hash not checked — a different mechanism from the song
cache below, so a cached course can differ from its `.crs`. Format,
enumeration, resolution, cache, and edit-course detail:
`notes/itgmania_course_format_reference.txt` (cref).

Loading is one sweep, not incremental discovery. `SongManager::InitAll`
calls `InitSongsFromDisk` then `InitCoursesFromDisk`, then builds
autogenerated courses. `LoadSongDir` is called once, for `/Songs`;
additional song folders are VFS mounts merged into that tree (§4), so the
loader neither knows nor cares how many physical directories contributed.
It lists group folders, sanity-checks each (audio files directly in a
group folder mean the user nested songs wrong, and the group is skipped
with a warning), lists song folders, constructs every `Group` (parsing
`Pack.ini`) and an empty `Song` per folder, then loads the songs on a
thread pool sized by `std::thread::hardware_concurrency`. Workers claim
song indexes atomically and call `Song::LoadFromSongDir`; post-processing
that is not thread-safe happens back on the main thread as songs complete.
Groups left with no loaded songs are dropped before `AddGroup` registers
the survivors and resolves series banners. What the loader drops, in
order (`SongManager::LoadSongDir`, `Song::LoadFromSongDir`): entries
hidden by an `ignore-` marker (a directory named `ignore-X` hides itself
and `X`, per real mount; the comment in
`DirectFilenameDB::PopulateFileSet` says `.ignore`, the code implements
the `ignore-` prefix); group and song folders whose names *end* in
`CVS`, `.svn` or `.hg`; `._` names from bare-name listings; a pack that
holds a loose `.mp3`/`.oga`/`.ogg`/`.wav` in its own folder (lower-case
extensions only; the whole pack is skipped); song folders with neither
a chart file nor a sound file; songs whose music file does not resolve
(`has no music; ignored`); and packs left with no songs. Separately,
the `DisabledSongs` preference marks listed songs disabled after the
sweep. The song cache is written *before* the music check and is never
pruned, so `Cache/Songs` can describe songs the game does not list: the
cache records `#HASMUSIC:0;`. Load order is group names in
case-sensitive byte order, then song folders in case-insensitive order;
the wheel then applies its own sort. Full table: enum:5–6. `.include`
files in a group
folder add songs by reference from elsewhere in the tree
(`SongManager::LoadGroupSymLinks`). Courses then load from `/Courses` via
`CourseLoaderCRS` (two depths, root last; cref:23), and autogenerated
courses are appended after them.

Per song, `Song::LoadFromSongDir` decides between cache and source. With
FastLoad on (the default) it looks only for a per-song cache file under
`Cache/Songs` (named from the song folder path; SSC format, metadata and
chart headers but no note data) and opens it; it does not touch the song
folder's files, so the cache is trusted even after the simfile, music or
whole pack content has changed. The validity check, a hash of the
folder's file times and sizes compared with the number stored in
`Cache/index.cache`, runs only when FastLoad is off. The in-game *Reload
Songs* screen turns FastLoad off for the length of the reload, so that
screen is how a stale cache is refreshed from inside the game
(`ScreenReloadSongs` calls `SongManager::Reload(false)`, forcing
FastLoad off for the whole reload whatever the preference). The theme
metric `OnlyLoadAdditions` decides whether that screen is a full
reload or additions-only: `_fallback` sets it false, while Simply Love
sets it true for `ScreenReloadSongsSSM`, the screen its sort menu's
"Load New Songs" opens, so that path loads new content but does not
re-read changed songs or courses (cache:8, cref:23.6). On a cache miss the simfile is parsed by
`NotesLoader::LoadFromDir`, which dispatches by format priority — SSC,
then SMA, then SM, then DWI — and the result is written back to the
cache (`Song::SaveToCacheFile`), indexed by `SongCacheIndex`
(`SONGINDEX`). Banner/background images go through `ImageCache`
similarly. Nothing ever removes cache files for songs that no longer
exist: a deleted song's cache file stays on disk indefinitely, and a
song folder whose simfile was deleted but which still exists keeps
loading from its cache under FastLoad. For a tool, the safe operations
are deleting a cache file (the game rebuilds it from the simfile; the
engine does this itself in `Song::ReloadFromSongDir`) and leaving it
alone; editing one is believed by the game but unsupported, and
`index.cache` must not be deleted or edited on its own, because a
missing version number makes the game wipe the whole cache (detail and
the operation table: cache:7–9). The cache spec's basis is the
writer/loader source; no real cache file has been inspected for it.

Reloading is wholesale. `SongManager::Reload` saves machine and player
profiles first (scores reference songs), unjoins players, frees all
courses and songs, re-runs `InitAll`, then reloads profiles and rejoins.
`LoadAdditions` is the lighter path used for "reload new songs": it loads
only songs not already present. Neither path watches the filesystem; a
tool that adds songs while the game runs must expect them to appear only
after one of these explicit reloads

**Which source should a tool trust?** The simfile is the original chart
and metadata, but may not be what the running game loaded if FastLoad is
trusting a cache. The cache is an efficient, lossy snapshot of a previous
load — it carries derived chart statistics the simfile lacks, and can be
stale. The running game's memory is current and unreachable from disk;
disk state lags it by up to a session (§8). For library inventory, read
the simfiles (or the cache, accepting staleness); for "what will the game
play", only the game knows. Detailed formats:
`notes/itgmania_cache_format_spec.txt`,
`notes/itgmania_course_format_reference.txt` (cref: course format,
enumeration, resolution, course cache, edit courses), and
`notes/itgmania_load_memory_findings.txt` in this repository.

## 6. Game state and flow

If `SongManager` owns the library (§5), `GameState` (`GAMESTATE`,
`src/GameState.h`) owns the *session*: everything about who is playing
what, right now, that no other manager owns. It holds the joined players
(`m_bSideIsJoined`, `JoinPlayer`/`UnjoinPlayer`), the current style, play
mode (regular, nonstop, oni, endless, battle, rave), coin count, stage
index, demonstration/jukebox flags, and pointers to the current song,
per-player steps, current course, and per-player trails (`m_pCurSong`,
`m_pCurSteps`, `m_pCurCourse`, `m_pCurTrail`). Most of these are
`BroadcastOnChange` wrappers (§3), so assigning a new current song
broadcasts a message theme Lua can react to — that, not polling, is how
the UI tracks selection. Per-player session state lives one level down in
`PlayerState` (options, health state, controller type), one per player,
owned by `GameState`. Almost none of this persists: `GameState::Reset`
returns it to attract-mode defaults, and what does survive — preferred
modifiers, sort order, last difficulty/steps type/song — survives only
because `SaveCurrentSettingsToProfile` copies it into the profile (§8)
and `LoadCurrentSettingsFromProfile` copies it back on join.

The vocabulary of play comes from `GameManager` (`GAMEMAN`). A **game**
is one of four compiled-in definitions — dance, pump, techno, lights
(`g_Games` in `src/GameManager.cpp`) — each with its **styles**: a style
(`src/Style.h`) binds a **steps type** (`dance-single`, `pump-double`,
`techno-single8`, …; 18 values in `GameConstantsAndTypes.h`) to a player
arrangement (one player one side, one player both sides, two players
couple, two players shared/routine) and a column mapping. The steps type
is the join key between content and play: a chart declares one (§5), a
style consumes one, and filtering the library to "songs playable in the
current style" is a steps-type test. External tools should treat the
steps-type string as the stable identifier; the enum order is internal.

Song selection is the **music wheel** (`MusicWheel`, `src/MusicWheel.cpp`,
on `WheelBase`). The wheel does not sort songs on the fly. For each sort
order it builds a flat list of wheel items — songs, courses, section
headers, parent-section headers, mode-menu entries — caches it
(`m__UnFilteredWheelItemDatas`, one vector per `SortOrder`, with an
INVALID/NEEDREFILTER/VALID status each), then filters it
(`FilterWheelItemDatas`: current game/steps type, locked and disabled
songs, preferred group) into `m__WheelItemDatas`. What the player sees is
a third list: `SetOpenSections` walks the filtered list and keeps only
rows under expanded sections, so collapsing a pack is a view operation,
not a re-sort. `WheelBase` keeps only a small fixed pool of item actors
(`NUM_WHEEL_ITEMS`, from a theme metric) rebound to data near the cursor,
which is why wheel size is not a rendering cost. Sort orders
(`SortOrder` in `GameConstantsAndTypes.h`) cover group, series, title,
artist, genre, BPM, popularity (overall and per-player), top grades,
meter (overall and per-difficulty, single and double), length, recent,
roulette, preferred (a theme/profile-defined section list), and the
course sorts. Two gotchas: `IsSongSort` — the test that decides whether
a sort is saved to the profile — is a range check that admits only the
song sorts up to double-challenge-meter plus length, so series and recent
sorts are session-only; and the wheel, not `GameState`, is the authority
that writes `m_SortOrder` when the player changes sort.

**Modifiers** are `PlayerOptions` (`src/PlayerOptions.h`): scroll speed
(x-mod, C-mod, m-mod), turn/transform options, appearance and effect
percentages, noteskin, life type, fail type, and much else, serializable
to and from the comma-separated mod string (`FromString`/`GetString`)
that courses, profiles, and theme Lua all use. Options exist at four
**mods levels** (`ModsGroup<PlayerOptions>` in each `PlayerState`;
`src/ModsGroup.h`): Preferred (the player's chosen options), Stage
(Preferred plus stage-forced mods), Song (Stage plus course/attack-forced
mods), and Current, which continuously *approaches* Song so forced mods
tween in rather than snap. Assigning at a level propagates to all deeper
levels. `SongOptions` (music rate, fail/save-score behaviour) gets the
same treatment in `GameState`. The options screens are data-driven:
`ScreenOptions`/`ScreenPlayerOptions` render `OptionRowHandler` rows
whose definitions — choices, import/export behaviour — come from theme
metrics and Lua (`OptionRowHandlerLua`), so which options a player can
reach, and in what grouping, is theme policy; the engine provides the
option values and the row machinery. What persists is narrow: the
profile stores the Preferred level's saved-prefs string per game, and
forced mods never persist. One course-specific exception to the smooth
tween picture is recorded at course:12.8: at a course song change the
Current level is reset from the Stage level in one frame
(`PlayerState::SetCurrentToLevel`), which is why a per-entry `failoff`
does not carry across the change [INFERRED from code, not run;
cref:9].

## 7. Gameplay

A chart in play is two structures. `TimingData` (`src/TimingData.h`) maps
beats to seconds and back (`GetElapsedTimeFromBeat`,
`GetBeatFromElapsedTime`) from a list of **timing segments**
(`src/TimingSegments.h`), eleven types in v1.3.0: BPM, stop, delay,
time signature, warp, label, tickcount, combo, speed, scroll, and fake.
BPM/stop/delay/warp define the beat↔time mapping (a warp makes a beat
range elapse in zero time; notes inside it are unjudgable, as are notes
in fake segments); speed and scroll affect only how notes are drawn, not
when they are judged; tickcount sets hold-checkpoint density; combo
multiplies combo increments. Each `Steps` carries its own `TimingData`
where it diverges from the song's, plus a beat-0 offset. `NoteData`
(`src/NoteData.h`) is the notes themselves: per-track maps from row
(48 rows per beat) to `TapNote`, whose type is tap, hold head/tail, mine,
lift, attack, autokeysounds, or fake (`TapNoteType` in
`src/NoteTypes.h`), with judgment results written back into the note as
play proceeds. `NoteDataWithScoring` adds the counting queries scoring
needs (tap/hold/mine totals, row-judged tests). The chart the player
actually plays is a transformed copy: `ScreenGameplay::SetupSong` runs
the style's transform (`Style::GetTransformedNoteDataForStyle` — column
mapping, doubles/couple handling) and applies modifier transforms, so
note counts in play can differ from the file, which scoring accounts for
explicitly (below).

`ScreenGameplay` (`src/ScreenGameplay.cpp`) owns the stage: per-player
`Player` objects, life meters, score displays, the music `RageSound`,
pause/fail handling, and, for courses, the song queue — `SetupSong(i)`
prepares each successive song (current steps/trail pointers, transformed
note data, queued course attacks launched into `PlayerState`, autokeysounds
split out) and `LoadNextSong` advances without leaving the screen.
`Player` (`src/Player.cpp`) is the judge. Input arrives as column steps
(`Player::Step` with a timestamp); `Player::Update` sweeps for notes
whose timing window has passed. Tap judgments are `TapNoteScore` values
W1–W5 and Miss, plus HitMine/AvoidMine and hold CheckpointHit/Miss;
holds additionally resolve to Held/LetGo/Missed (`HoldNoteScore`).
Windows are preferences (`TimingWindowSeconds` per window, scaled by
`TimingWindowScale`/`Add`), so "how strict is a W1" is configuration,
not a constant a tool can assume. Judgments feed three consumers: the
life meter, the score keeper, and message broadcasts
(`ScoreChanged`, judgment/combo messages) that theme Lua renders — the
judgment graphics, combo display, and evaluation screen are theme
presentation over engine-computed values.

Life is a `LifeMeter` (`src/LifeMeter.h`) chosen by the player's life
type: `LifeMeterBar` (percentage, drain types, theme-metric deltas per
judgment), `LifeMeterBattery` (lives; a miss costs one — the oni/course
mode), and `LifeMeterTime` (seconds gained per song — the survival
course mode, `#GAINSECONDS`, cref:10). The meter
reports `IsFailing`/`IsHot`; whether failing ends the stage, and when,
is fail-type policy (`FailType` in player/song options) enforced by
`ScreenGameplay`, not the meter.

Scoring is `ScoreKeeperNormal` (with rave/shared variants) writing into
`PlayerStageStats` (`src/PlayerStageStats.h`): judgment counts, combo
and max combo, score, and two point totals. **Dance points** weight each
judgment by theme metrics (`PercentScoreWeight*` in
`ScoreKeeperNormal.cpp`) and give `GetPercentDancePoints` — PercentDP,
the headline percentage. **Grade points** use a separate weighting and
feed `PlayerStageStats::GetGrade`, which compares against theme-metric
grade thresholds (`GradePercentTier*`, `NumGradeTiersUsed`) with
full-combo/all-W2 special cases, also theme metrics. So both the weights
and the grade bands are theme policy; Simply Love's values are what most
players know, but they are not engine constants, and a tool recomputing
PercentDP from judgment counts must use the theme's weights. Possible
points are computed from the note data both before and after modifier
transforms, taking the larger, so note-adding mods raise the bar and
note-removing mods count as misses (`ScoreKeeperNormal` possible-points
logic). `StageStats` (`STATSMAN->m_CurStageStats`) aggregates the
per-player stats for the stage; `GameState::BeginStage` resets it,
course play accumulates across songs, and at the end
`StageStats::FinalizeScores` (called from `ScreenGameplay`, and again
with summary from `ScreenEvaluation`) builds `HighScore` records and
`StatsManager::CommitStatsToProfiles` writes them into machine and
player profiles (§8) — subject to save-score options, play mode (battle/
rave never save), and demonstration mode. Assist and autoplay are player
controllers (`PC_AUTOPLAY`, `PC_CPU` in `PlayerState`): the engine plays
the chart itself, marks the stage `m_bUsedAutoplay`, and such scores are
flagged rather than silently comparable.

The GrooveStats boundary is worth stating plainly. The engine computes
and stores the per-chart GrooveStats hash (`Steps::CalculateGrooveStatsHash`,
exposed to Lua, written to cache/simfile as `#GROOVESTATSHASH`), and
`NetworkManager` allowlists `*.groovestats.com` for theme HTTP requests —
but there is no score-submission code in the engine at this pin. Fetching
leaderboards and submitting scores is Simply Love Lua using that hash
and the player's API key. A tool that wants GrooveStats data is
integrating with the service and the theme's conventions, not with an
engine API

## 8. Profiles and persistence

A **Profile** (`src/Profile.cpp`, ~3,100 lines) is one player's durable
state: identity (display name, GUID, character), general statistics,
per-song and per-course high-score lists, category scores, calorie and
screenshot data, unlock state as computed against it, and theme-defined
extras. `ProfileManager` (`PROFILEMAN`) owns three kinds. The **machine
profile** is a singleton at `/Save/MachineProfile/`, always loaded at
startup (after `SONGMAN`, §2), holding the arcade-style machine high
scores; its display name is the `MachineName` preference. **Local
profiles** live one per folder under `/Save/LocalProfiles/`, the folder
name being the profile ID; all of them are enumerated and loaded (in a
preference-chosen sort order) at startup so profile select is instant,
and one is bound to each joined player. **Memory-card profiles** are the
same on-disk format on removable media, mounted through the VFS at
`/@mc1/` and `/@mc2/` behind the `timeout` driver so a slow or removed
card cannot hang the game (`MemoryCardManager`); they are mounted only
for the moments of load and save, with the profile in an `ITGmania/`
folder at the card root by default. A player with no persistent profile
plays as a guest: scores accumulate in memory and are discarded. Edits
and custom songs also live in profile folders (`Edits/`, `EditCourses/`,
`Songs/` on memory cards), but they are loaded only for the machine
profile and memory-card profiles (`ProfileManager::LoadMachineProfileEdits`,
`LoadProfileFromMemoryCard`): a local profile's `Edits/` and
`EditCourses/` are never loaded, so files placed there are inert
(cref:23.8).

On disk a profile directory contains `Editable.ini` (the human-editable
identity fields — display name, weight, birth year — deliberately INI,
size-capped at 2 KB on load), `Type.ini` (profile type, list priority,
creation time), `Stats.xml` (everything else), `Screenshots/` and
`Rivals/` subdirectories. A `LastGood/` backup — previous files moved
aside before overwrite, corrupt loads falling back to it
(`ProfileManager::LoadProfile`/`SaveProfile`) — exists for
**memory-card profiles only**; local and machine profiles have no
automatic backup and no fallback (profile:4). Worse, a local or machine
`Stats.xml` that fails to load (corrupt XML; for local profiles also a
bad signature or a file over the cap below) presents as an empty
profile, and the next save overwrites the file with that empty state
[INFERRED loss from the load path; profile:4]. `Stats.xml` has a
`<Stats>` root with `GeneralData`, `SongScores`, `CourseScores`,
`CategoryScores`, `ScreenshotData`, and `CalorieData` children
(`Profile::SaveStatsXmlCreateNode`); with the `ProfileDataCompress`
preference it is gzip-written as `Stats.xml.gz` instead, and each save
deletes the other form. A theme may prefix the filename
(`ProfileManager::SetStatsPrefix`, exposed to Lua) so different game types
keep separate stats. Load is size-capped at 100 MB for player profiles
only; the machine profile is exempt. Signing is optional
and off by default (`SignProfileData` preference): when on,
`CryptManager` writes `Stats.xml.sig` and a `DontShare.sig` chain, and
loads require valid signatures, with failure treated as tampering. With
signing off — the normal case — `Stats.xml` is plain XML a tool may read
freely, but a tool that *writes* it must expect the game to overwrite it
wholesale at the next save point. (Only a memory-card profile would
have moved the tool's version into `LastGood/` first, and only if it
validated.) The machine profile is never signed. Detail — layout,
identity keys, loader preference, data-loss hazards — is in
`notes/itgmania_profile_reference.txt` (profile:1-8).

Score identity is the part tool authors get wrong. A song score is keyed
by `SongID`: the song's virtual folder path as a string, e.g.
`Songs/Pack/Song/` (`SongID::FromSong` in `src/SongUtil.cpp`), stored as
`<Song Dir="...">`. Title, artist, simfile name, and every tag inside the
simfile are irrelevant; renaming or moving the folder — pack folder
included, case included, since the map key compares exactly — orphans the
scores under the old path. They are not deleted: scores for songs not
currently loaded are kept on save (only never-played entries are pruned),
so restoring the path restores the scores. Within a song, a chart is
keyed by `StepsID` (`src/StepsUtil.cpp`): steps type plus difficulty,
and for Edit-difficulty charts additionally the description text and a
CRC32 of the note data. Meter is not in the key, and neither are the
notes of a non-Edit chart — re-charting a Challenge chart keeps its old
scores attached to the new notes, undetected. Course scores use
`CourseID` (`CourseID::FromCourse` in `src/CourseUtil.cpp`): the course
file's virtual path without the leading slash, or the translit full
title for autogenerated courses, with a `TrailID` level beneath it
(steps type plus course difficulty). The key compares exactly, case
included, even though course lookup by path ignores case, so renaming
or moving a course file — case-only rename included — orphans its
scores under the old path; an unresolved path is then re-attached by
filename suffix to the first course whose path ends with it, which can
migrate the scores to a different course, and an unresolved
autogenerated title re-attaches to the first loaded course (cref:21).
Each list holds up to a preference-capped number of `HighScore`
records (name, grade, percent, score, judgment counts, date, modifiers)
plus play counts and last-played date. None of this is the GrooveStats
chart hash (a SHA-1 over minimised notes and BPMs, §11); the profile key
is purely path-and-slot based.

Two neighbouring features are *not* engine persistence, and the boundary
is load-bearing. The engine never names or writes `favorites.txt` —
no handling of that filename exists in `src/` [CODE: searched]; these are
Simply Love conventions (plain-text files in the profile directory)
read or written by theme Lua: Simply Love writes
`<profile>/favorites.txt` itself on a favorite toggle and on Select Music
entry or profile set, and only lists `<profile>/Playlists/*.txt`
(write:4); the engine nevertheless parses `favorites.txt` itself, via
`SongManager::SetPreferredSongs`, for the favorites view in the song
wheel, so the playlist grammar applies to it too (profile:5-6). Separately, `Profile::SaveAllToDir` ends by calling the theme's
`[Profile] CustomSaveFunction`, and load symmetrically calls
`CustomLoadFunction`. That hook is the sanctioned channel for
theme-owned per-profile files, and any tool reading favorites is reading
a theme's format, versioned with the theme, not with the engine (the
submodule pinned at this engine commit is Simply Love `dd06138`; no
format-stability promise attaches to it). Unlocks
are the opposite split: definitions come from theme metrics, and state is
machine-profile-centric — `UnlockEntry::GetUnlockEntryStatus` consults
the machine profile's `m_UnlockedEntryIDs` and requirement scores
(`src/UnlockManager.cpp`), and the unlocked IDs persist in the machine
profile's `Stats.xml` under `GeneralData/Unlocks/UnlockEntry`
(`Profile::SaveGeneralDataCreateNode`), not per local profile.

Save points are explicit, never continuous. Player profiles are written
by the profile-save screen flow (`ScreenProfileSave` →
`GameState::SavePlayerProfiles`), every three stages in event mode
(`GameState::FinishStage`), and
before a song reload; the machine profile additionally on service-menu
actions, and any theme can trigger a save from Lua. Preferences are
written at exit, at option-screen changes, and at several other UI
events (§2). A tool running beside the game therefore sees disk state
that lags the game's memory by up to a session.

**Whole-file rewrite from memory.** Every save point writes the
complete in-memory state of the file kind: `Profile::SaveAllToDir` for
profiles, `PrefsManager::SavePrefsToDisk` for preferences (starting
from an empty `IniFile`, so keys and comments the game does not
recognise are not preserved), `InputMapper::SaveMappingsToDisk` for
keymaps, `Bookkeeper::WriteToDisk` for coins. Nothing is merged with
what is on disk. A tool that edits one of these while the game is open
will lose its edit at the next save point or at exit. Each file is
written to `new.<name>.new` and renamed over the target on close
(`RageFileObjDirect`), so a single file is all-or-nothing; a profile
save is several files in sequence and is not. Per-file verdicts:
write:4–6.

The `Stats.xml` skeleton a score-reading tool needs
(`Profile::SaveStatsXmlCreateNode`, `SongID::CreateNode`,
`StepsID::CreateNode`, `HighScoreList::CreateNode`):

```xml
<Stats>
  <GeneralData>… <Unlocks><UnlockEntry UnlockEntryID="…"/></Unlocks></GeneralData>
  <SongScores>
    <Song Dir="Songs/Pack/SongFolder/">
      <Steps StepsType="dance-single" Difficulty="Challenge">
        <HighScoreList>
          <NumTimesPlayed>…</NumTimesPlayed><LastPlayed>…</LastPlayed>
          <HighScore>…</HighScore>
        </HighScoreList>
      </Steps>
    </Song>
  </SongScores>
  <CourseScores>
    <Course Path="Courses/Group/Name.crs"><!-- or FullTitle="…" for autogenerated -->
      <Trail StepsType="dance-single" CourseDifficulty="Regular">
        <HighScoreList>…</HighScoreList>
      </Trail>
    </Course>
  </CourseScores>
  <CategoryScores>…</CategoryScores>
</Stats>
```

Edit charts add `Description` and `Hash` attributes to `Steps`. The
matching rules in detail: `notes/itgmania_score_matching_findings.txt`.

| File (virtual path) | Format | Writer | When written |
|---|---|---|---|
| `Save/Preferences.ini` | INI, layered over `Data/Defaults.ini` + `Data/Static.ini` | `PrefsManager::SavePrefsToDisk` | exit; some option screens |
| `Save/Keymaps.ini` (+ edit-mode keymaps) | INI | `InputMapper::SaveMappingsToDisk` | remapping; debug overlay |
| `Save/Coin.ini` | INI | `Bookkeeper::WriteToDisk` | `SaveLocalData`, service actions, shutdown |
| `Save/MachineProfile/Stats.xml[.gz]`, `Editable.ini`, `Type.ini` | XML / INI | `Profile::SaveAllToDir` via `SaveMachineProfile` | profile-save flow, event-mode interval, reload, service actions |
| `Save/LocalProfiles/<id>/…` (same set) | XML / INI | `Profile::SaveAllToDir` via `SaveProfile` | profile-save flow, event-mode interval, reload |
| `<profile>/LastGood/…` | copies, memory-card profiles only | `Profile::MoveBackupToDir` | first save after a validated load (profile:4) |
| `<profile>/Stats.xml.sig`, `DontShare.sig` | signatures | `CryptManager::SignFileToFile` | with stats save, only if `SignProfileData` |
| `<profile>/favorites.txt`, `<profile>/Playlists/*.txt` | theme plain text | Simply Love Lua (favorites handler; playlists are not written) | favorites: on toggle, Select Music entry, profile set (write:4) |
| `Cache/index.cache`, per-song cache, image cache | INI index; SSC-format; binary index | `SongCacheIndex`, `Song::SaveToCacheFile`, `ImageCache` | during song load (§5) |
| `Logs/log.txt` etc. | text | `RageLog` | continuously, if log-to-disk prefs on |
| `Screenshots/…` | PNG/JPEG | `StepMania::SaveScreenshot` | on screenshot key |

Two smaller persistence facts: `Profile::SaveStatsWebPageToDir` is an
empty stub at this pin — no Stats.html is written, despite the name — and
log files are `Logs/{log,info,timelog,userlog}.txt` (`src/RageLog.cpp`).
The profile folder on a memory card defaults to `ITGmania/` at the card
root (`MemoryCardProfileSubdir` preference), with `StepMania 5.1`,
`StepMania 5`, and `In The Groove 2` as import fallbacks.

## 9. Presentation: actors, screens, and themes

Everything visible is an **Actor**: a node in a tree with position, zoom,
rotation, colour, tweening, named commands, and message subscriptions
(`src/Actor.h`; `ActorFrame` is the container). Concrete actor classes —
`Sprite`, `BitmapText`, `Quad`, `Model`, `Banner`, `StepsDisplay`,
`GrooveRadar`, and about forty others — register themselves with
`REGISTER_ACTOR_CLASS` in their `.cpp` file, which is what allows theme
Lua and XML to instantiate them by name through `ActorUtil::LoadFromNode`.
A **Screen** is an `ActorFrame` subclass with a lifecycle
(`Init`/`BeginScreen`/`EndScreen`), input handling, and screen messages;
66 screen classes register with `REGISTER_SCREEN_CLASS`. `ScreenManager`
(`SCREENMAN`) owns a stack of screens plus persistent overlay screens,
creates screens by name (`MakeNewScreen`): the theme's metrics say which
C++ class a named screen is (`Class=` in the screen's metrics group), so a
theme defines the screen *instances* and their composition while C++
provides the classes. Screen *flow* — which screen follows which — is
likewise not in C++: it comes from theme metrics (`NextScreen`, branch
expressions evaluated as Lua), so the same engine binary presents entirely
different menus under different themes.

A **theme** is a directory under `/Themes` containing `metrics.ini`,
`BGAnimations/`, `Graphics/`, `Fonts/`, `Sounds/`, `Scripts/`, and
`Languages/`. `ThemeManager` (`THEME`) resolves every element lookup —
path or metric — through a fallback chain: the current theme first, then
the theme named by `[Global] FallbackTheme` in its `metrics.ini`, and so
on down to `_fallback`, the engine's built-in base theme, which is not
itself selectable. Metrics groups have their own fallback (`Fallback=` in
a group redirects lookup to another group, evaluated as a Lua expression).
The shipped real-world theme, Simply Love, is a git submodule pinned by
the engine repo; architecturally it is *a* theme, and the boundary matters:
much of what users experience as "ITGmania behaviour" — menus, evaluation,
GrooveStats integration, operator options — is Simply Love Lua, not engine
code, and this document flags that boundary wherever it is load-bearing.

Communication between the layers is by named messages and commands rather
than direct calls. `MESSAGEMAN->Broadcast` delivers a `Message` to every
`MessageSubscriber` (actors subscribe by name, including from Lua);
`Actor::PlayCommand("On")` and friends run the command of that name defined
in theme Lua or metrics, propagating through the actor tree. This is the
mechanism that lets a theme restyle and re-choreograph screens it does not
own, and it is also why tracing "what happens when X" often means finding
a message name and searching both C++ and theme Lua for it

## 10. Lua

Lua 5.1 is embedded as the engine's extension language, and it is not a
sandbox bolted on the side: metrics values, screen-flow branches, actor
commands, option rows, and the composition of screens are Lua. `LuaManager` (`LUA`) owns the single main
`lua_State`, created second at startup (§2) because preference and metric
evaluation need it. C++ classes expose themselves through the `Luna<T>`
binding template (`src/LuaBinding.h`): each class defines a
`Luna<T>::Register` listing its methods with `ADD_METHOD`, registers via
`REGISTER_WITH_LUA_FUNCTION` or the class-registration macros, and gains a
`PushSelf` so instances can be handed to Lua as userdata with a per-object
table for instanced classes. About 123 files under `src/` contain binding
code; the pattern is uniform enough that adding a method to the Lua API is
mechanical, and the API surface itself is documented in
`Docs/Luadoc/LuaDocumentation.xml` (rendered externally as the Lua for
ITGmania reference) — this document deliberately does not duplicate that
listing.

For tool authors the relevant facts are the reach and the limits. Theme
Lua can read and write files through the VFS, read preferences and profile
data, and drive most of the UI; it cannot load native code, and its file
access is the same virtual filesystem the engine uses, with the same mount
and shadowing rules. Several engine features are only reachable, or only
*implemented*, in theme Lua — favorites and playlists, for example, are
Simply Love conventions over plain-text files in the profile directory,
not engine formats (§8). A Lua debugger (`LuaDebugManager`, `--lua-debugger`
on the command line, `Docs/LuaDebugging.md`) is built in

## 11. Platform layer

Everything that touches the operating system or hardware sits behind one
of two seams. The older seam is the `Rage*` layer in `src/` itself —
`RageDisplay`, `RageSoundManager`, `RageInput`, `RageFileManager` (§4),
`RageTextureManager` — abstract interfaces with per-platform
implementations. The newer-looking seam is `src/arch/`, where drivers are
grouped by family (`InputHandler`, `Sound`, `Lights`, `LowLevelWindow`,
`MovieTexture`, `MemoryCard`, `ArchHooks`, `LoadingWindow`, `Dialog`,
`Threads`) and self-register by name through `RageDriver`
(`src/arch/RageDriver.h`): a driver class registers a factory under a
string name, and the owning manager asks for drivers by name, usually from
a preference, falling back through a per-OS default list in
`src/arch/arch_default.h`. That pattern — preference names a driver list,
defaults are OS-specific, `Null` is the last resort — repeats for sound,
input, movie, and lights, and it is why "which driver is running" is a
runtime question, not a build-time one. `src/archutils/` holds the
remaining per-OS support code (Win32 registry and crash handling, Darwin
HID and bundle paths, Unix backtrace and signal handling).

**Display.** `DISPLAY` is a `RageDisplay` created by `CreateDisplay` in
`src/StepMania.cpp`, which walks the `VideoRenderers` preference list and
tries each named renderer until one initialises. In practice there is one
real renderer: OpenGL (`RageDisplay_Legacy` in `src/RageDisplay_OGL.cpp`,
compiled unconditionally; `SUPPORT_OPENGL` is defined in the Win32
`arch_setup.h` and defaulted on in `StepMania.cpp` elsewhere). Windows
builds additionally compile a Direct3D renderer (`RageDisplay_D3D`,
`WIN32`-only in `src/CMakeData-rage.cmake`), and the Windows default list
is `opengl,d3d` against plain `opengl` elsewhere. Two apparent renderers
are dead ends at this pin: `RageDisplay_GLES2` is only added to a Linux
build under `WITH_GLES2`, but nothing defines `SUPPORT_GLES2`, so naming
`gles2` in `VideoRenderers` silently creates nothing and falls through to
the next entry [CODE: `CreateDisplay`; the beta notes reach the same
conclusion from the removal commit, Appendix B]; and `RageDisplay_Null`
is a no-output renderer selectable by name, useful for headless runs. The
window itself belongs to `LowLevelWindow` (`src/arch/LowLevelWindow/`:
Win32, X11, macOS implementations), which the OpenGL renderer drives;
textures, fonts, and models layer on top via `TEXTUREMAN`, `FONT`, and
`MODELMAN`. Movie backgrounds are textures too: `RageMovieTexture::Create`
tries the `FFMpeg` decoder (`src/arch/MovieTexture/MovieTexture_FFMpeg.cpp`,
FFmpeg is a submodule) and falls back to `Null`.

**Sound.** `SOUNDMAN` (`RageSoundManager`) owns one `RageSoundDriver`
chosen by the `SoundDrivers` preference over the OS default list —
Windows: `DirectSound-sw, WASAPI, WaveOut, WDMKS, Null`; macOS:
`AudioUnit, Null`; Linux: `Pulse, ALSA-sw, OSS, JACK, Null`, with the
Linux drivers compiled only when the corresponding library is found
(`HAS_PULSE`/`HAS_ALSA`/`HAS_JACK`/`HAS_OSS` in
`src/CMakeData-arch.cmake`; JACK and OSS are off by default in
`CMake/DefineOptions.cmake`). Above the driver, mixing is done in
software: each playing `RageSound` pulls samples through a chain of
`RageSoundReader` filters — file decoding (WAV, MP3 via libmad, Ogg
Vorbis; `RageSoundReader_FileReader` dispatches on extension), then
resampling, pitch/speed change, panning, channel split/merge, buffering —
and `RageSoundDriver::MixIntoBuffer` sums the active sounds into the
driver's output buffer. Position reporting from this chain is what
gameplay sync ultimately trusts, which is why the choice of sound driver
is audible as a timing offset and why tools that measure offset care
which driver produced a given result.

**Input.** Devices are `InputHandler` drivers under
`src/arch/InputHandler/` — DirectInput plus arcade-board handlers (Pump,
Para, DDRIO, RTIO, MIDI) on Windows, HID and NSEvent on macOS, X11,
Linux evdev (`LinuxEvent`), and Linux joystick on Linux — created by
`RageInput::LoadDrivers` from the `InputDrivers` preference over the OS
defaults, and re-created wholesale when devices change. A driver reports
raw `DeviceInput` (device + button) to `INPUTFILTER`, which tracks
per-button state, timestamps presses, and synthesises repeat and release
events. Once per frame `HandleInputEvents` (`src/StepMania.cpp`) drains
the filter, translates each event through `INPUTMAPPER` — `DeviceInput`
to `GameInput` (controller + game button) via the mappings in
`Save/Keymaps.ini` (`SpecialFiles::KEYMAPS_PATH`; edit mode has its own
keymap file), then to menu button and player number — records it in
`INPUTQUEUE` (the recent-press history that input codes are matched
against), offers it to global handlers, and finally delivers it to
`SCREENMAN->Input`. The layering matters to tools: a keymap file speaks
in device/button names, a theme speaks in game/menu buttons, and the same
physical press is both, at different stages.

**Lights, memory cards, and the rest.** `LIGHTSMAN` computes cabinet and
game-button light state each frame and pushes it to one or more
`LightsDriver`s named by the `LightsDriver` preference (default
`SystemMessage,Export` — i.e. no hardware); the driver family under
`src/arch/Lights/` is mostly arcade I/O boards (PIUIO, ITGIO, PacDrive,
Minimaid, SextetStream, generic HID, parallel/serial) and is output-only
from the engine's point of view. Memory cards are USB storage treated as
profile carriers: `MEMCARDMAN` mounts and unmounts them around profile
load/save (§8), with threaded per-OS drivers under `src/arch/MemoryCard/`
plus a folder driver that makes any directory act as a card. The
remaining families are small and single-purpose: `ArchHooks` (crash
handling, focus, multiple-instance check, priority boost, clipboard),
`LoadingWindow` (the pre-display splash; Win32, GTK, macOS, or Null),
`Dialog` (native error dialogs; Win32 and macOS only, so Linux errors are
log-and-console), and `Threads` (a thin wrapper, pthreads or Win32,
under `RageThreads`).

**Networking.** `NETWORK` (`NetworkManager`, `src/NetworkManager.cpp`) is
a general HTTP/WebSocket client built on IXWebSocket, exposed to Lua as
the `NETWORK` global with `HttpRequest` and `WebSocket` methods; requests
run on worker threads and callbacks are delivered back on the main thread
in bounded batches from `NetworkManager::Update`. The engine itself
speaks to no service: there is no GrooveStats client in C++. What the
engine provides is the transport, a per-chart GrooveStats hash
(`Steps::CalculateGrooveStatsHash`, exposed to Lua as
`Steps:GetGrooveStatsHash`, and persisted in the song cache as
`#GROOVESTATSHASH`), and a gate: `NetworkManager::IsUrlAllowed` restricts
Lua-initiated requests to the `HttpAllowHosts` preference, default
`*.groovestats.com,*.itgmania.com`, with `HttpEnabled` as the master
switch — both marked immutable preferences, settable only outside the
game's own options. The GrooveStats protocol itself — login, score
submission, leaderboards — is implemented in Simply Love Lua over this
transport. A tool that wants GrooveStats data therefore talks to the
service directly or reads what the theme wrote; there is no engine API
to call, and the hash in the cache is the join key the service expects

## 12. Build and contribution shape

The build is CMake (minimum 3.20) and is documented for humans in
`BUILD.md`; this section covers only the shape a contributor needs. The
root `CMakeLists.txt` is three statements: include `StepmaniaCore.cmake`
(platform detection, option definitions from `CMake/DefineOptions.cmake`,
system-library discovery, packaging setup), then `add_subdirectory(extern)`
and `add_subdirectory(src)`. Submodules are required, not optional —
`git submodule update --init --recursive` before configuring — because
Simply Love and several `extern/` libraries arrive that way (§1).
`extern/CMakeLists.txt` includes one `CMakeProject-<lib>.cmake` per
vendored library; some build in-tree, some as external projects (FFmpeg
notably, with its own setup in `CMake/SetupFfmpeg.cmake`).

`src/CMakeLists.txt` builds exactly one executable target (plus the
optional Texture Font Generator in full-release builds) from explicit file
lists. There is no globbing: every source file is named in one of the
`src/CMakeData-*.cmake` lists — `actor`, `arch`, `data`, `rage`, `screen`,
`os`, `globals`, `singletons`, `file-types` — which double as IDE source
groups. Those lists are a filing taxonomy, not a layering: entries overlap
categories, everything links into one binary, and `CMakeData-rage.cmake`
still carries a "TODO: Turn Rage into a libary" [sic] comment. The
practical rule is that **adding a file means adding it to a CMakeData
list**, or it silently does not compile into the game. Build options are
`WITH_*` flags (`WITH_FULL_RELEASE`, `WITH_NIGHTLY_RELEASE`,
`WITH_CLUB_FANTASTIC`, `WITH_GTK3`, `WITH_X11`, audio backends, and so on);
the executable is `ITGmania` on Windows/macOS and `itgmania` on Linux.

Continuous integration (`.github/workflows/`) is build-only. `ci.yml`
builds every push and pull request (ignoring Markdown-only changes) on
Ubuntu x86-64/ARM, macOS Apple Silicon/Intel, and Windows, with warnings
as errors. `release.yml` builds and packages on pushes to `beta`
(nightly) and `release` (full release), with and without the Club
Fantastic songs, and attests the artifacts. `clang-format.yml` checks
formatting of changed C++ files against `.clang-format`; `codeql.yml` and
`validate-xml.yml` run static analysis and Luadoc XML validation. No
workflow runs a test suite [CODE: no test/ctest step in any workflow at
this pin].

That last point deserves emphasis, because it sets expectations for
changes. `src/tests/` contains five test `.cpp` files (audio readers, file
readers/errors, threads, timing data, misc), a header, and a README explaining that
the test inputs were never committed; nothing in the CMake files
references them, so they are not built by the normal build at all.
Verification of a change is therefore: it compiles warning-free across
the configured CI matrix, it is clang-formatted, and a human runs the game. A contributor
fixing timing, loading, or scoring logic should expect to demonstrate
behaviour in-game or with a throwaway harness, not to add a unit test to
an existing suite — there isn't one to add to.

Where a change of each common kind goes:

- **New screen**: class in `src/Screen<Name>.{h,cpp}`, `REGISTER_SCREEN_CLASS`
  in the `.cpp`, files added to `CMakeData-screen.cmake`, and a metrics
  group in `_fallback` (and any theme that wants it) naming the class via
  `Class=` (§9), and theme-flow wiring — some screen's `NextScreen` or
  branch expression must actually route to it. Registration plus metrics
  makes a screen instantiable; only the flow makes it reachable.
- **New actor**: class plus `REGISTER_ACTOR_CLASS`, files in
  `CMakeData-actor.cmake`; theme Lua can then instantiate it by name.
- **New Lua method**: an `ADD_METHOD` entry in the class's `Luna<T>::Register`
  in its own `.cpp`, plus a `Docs/Luadoc/LuaDocumentation.xml` entry —
  the XML is validated in CI, the binding is not (§10).
- **New preference**: a `Preference<T>` member on `PrefsManager` or a
  file-static in the owning subsystem; registration, persistence, and Lua
  access follow automatically (§3). A default in `Data/Defaults.ini` is
  optional.
- **New platform driver** (input, lights, sound, …): implementation under
  the matching `src/arch/<Family>/` directory, self-registering through
  `RegisterRageDriver` (`src/arch/RageDriver.cpp`), files added to
  `CMakeData-arch.cmake`/`CMakeData-os.cmake` under the right platform
  conditions (§11).
- **New simfile/course format support**: a loader/writer pair beside the
  existing `NotesLoader*`/`NotesWriter*` files, wired into
  `NotesLoader::LoadFromDir`'s priority order (§5).

Development happens on `beta`; `release` carries the current release
(v1.3.0 at this pin) and receives full-release builds. A change aimed
upstream should be based on `beta` and will be built by CI across the
configured platform matrix before a human looks at it.

## Appendix A. ITGmania versus StepMania 5.1

ITGmania is a fork of StepMania 5.1 (`5_1-new`); the README lists the
headline changes. Each item below was checked for presence in the v1.3.0
code; "presence" is verified, the contrast with 5.1 is the README's claim
unless stated.

- **Built-in networking** — `NetworkManager` over IXWebSocket, Lua-exposed,
  host-allowlisted (§11). [CODE]
- **Fully 64-bit** — build system targets x64 on Windows
  (`StepmaniaCore.cmake` sets `SM_WIN32_ARCH` from pointer size) and
  modern OSes; no 32-bit build path is maintained [INFERRED from build
  files; release binaries not inspected].
- **Reload new songs from song select** — `ScreenReloadSongs` with the
  theme metric `OnlyLoadAdditions` driving `SongManager::LoadAdditions`
  (§5). [CODE]
- **Mine fix** (DinsFire64) and **overlapping-hold fix** — gameplay
  judgment changes; present by README claim, not isolated in code in this
  survey, because verifying a fix requires the 5.1 baseline to diff
  against. [UNVERIFIED in code]
- **Held misses tracked for pad debugging** — `Player` records whether a
  missed note was being held (`TapNoteResult::bHeld`, `src/NoteTypes.h`)
  and reports it in the judgment message (`HeldMiss` parameter). [CODE]
- **Per-player visual delay** — `PlayerOptions::m_fVisualDelay`, applied
  per player in `GameState` song-position calculation. [CODE]
- **Per-player disabling of timing windows** —
  `PlayerOptions::DisableTimingWindow` and friends, Lua-exposed. [CODE]
- **Note render ordering preference** — claimed by README; not located in
  this survey (searches for render/draw-order preferences found actor
  draw order, not a note-field preference). [UNVERIFIED]
- **Stats.xml size limit raised to 100MB** —
  `MAX_PLAYER_STATS_XML_SIZE_BYTES` in `src/Profile.cpp`. [CODE]
- **P2/back default binding changed** from hyphen to backslash — the
  default keyboard mapping in `src/InputMapper.cpp` binds `KEY_BACKSLASH`
  to `GAME_BUTTON_BACK`. [CODE for the binding; the 5.1 default is the
  README's claim]
- **Group/Pack.ini/Series** — `Group` parses `Pack.ini` including
  `Series`/`SeriesBanner`; `SORT_SERIES` wheel grouping (§5, §6). [CODE]
- **Threaded song loading** — thread pool in `SongManager::LoadSongDir`
  (§5). [CODE]
- **`#SONGSELECT` course entries** — criteria-based course entries
  (title/group/artist/genre/difficulty/meter/BPM/duration filters with
  sorting), read by `CourseLoaderCRS::ParseCourseSongSelect`
  (cref:6, cref:13-14). [CODE]
- **Chart statistics in the cache** — `#TECHCOUNTS`, `#PEAKNPS`,
  `#NOTEANNOTATIONS`, and `#GROOVESTATSHASH` are written to and read from
  the SSC cache by `NotesWriterSSC`/`NotesLoaderSSC`, so tools reading
  the cache get derived chart data StepMania never stored. [CODE]

## Appendix B. Beta divergences that would mislead a v1.3.0 reader

Admission rule: only divergences that invalidate a statement in the body
of this document or change what a tool should do. Basis commits are as
recorded in the notes repo; none of this is in v1.3.0.

- **Single-pack series lose their parent row**, and the `SortOrder` enum
  is reordered with the `IsSongSort` range widened so Recent sorts become
  profile-saved preferred sorts (beta `e4b4bf0755`; series change
  `05507f6b40`). At v1.3.0 `IsSongSort` is already a range test, but it
  stops at double-challenge-meter plus length, excluding Recent and
  Series (§6). Wheel structure and remembered sort differ from §5–§6.
- **WebSocket per-message deflate defaults on** for Lua sockets
  (`2714ea8ada`); at v1.3.0 compression is never requested. Simply Love's
  GrooveStats and lobby sockets inherit the new default.
- **WASAPI becomes the default Windows sound driver** (reorder in
  `arch_default.h`, `2ae7bf08ce`); the driver exists at v1.3.0 but is not
  first in the list §11 gives. Relevant to offset measurements.
- **GLES2 and OSS backends removed, unknown `VideoRenderers` names now
  fatal** (`e9ba1e1526`). At v1.3.0 `gles2` is silently skipped (§11); on
  beta a hand-edited renderer list can abort startup.
- **Profile priority order actually applied** (`c8e69b9ca8`): at v1.3.0
  the priority sort never executes and local profiles stay in
  directory-listing order; on beta `Type.ini` priorities reorder the
  profile list. Tools enumerating profiles will see different orders.
- **Input codes gain `|` alternates** and a menu-button close-folder
  fallback (beta `28e58a78c7` era). Code strings written for beta do not
  parse the same way at v1.3.0.
- **Editor rework**: multi-level undo/redo, clipboard, mouse selection
  and scrolling, waveform and tempo detection. Any statement about editor
  behaviour at v1.3.0 (single undo level, keyboard only) is superseded.
- **Pad-sensor Lua API** (SnekConfig/PumpHID sensor state) exists on beta
  only; themes or tools using it have no v1.3.0 equivalent

## Appendix C. Glossary

| Term | Meaning |
|---|---|
| Group / pack | One folder under `/Songs` and the songs in it. Code says Group; users and `Pack.ini` say pack. |
| Section / parent section | Music-wheel grouping rows: a section is a group, a parent section is a series containing groups. |
| Series | A named set of groups declared via `Series=` in each pack's `Pack.ini` (v1.3.0 feature). |
| Song | One song folder: metadata, timing, file references, and its charts. |
| Steps / chart | One playable chart of a song: steps type, difficulty, meter, note data. Code says Steps; users say chart. |
| Steps type | The panel layout a chart is for, e.g. `dance-single`, `dance-double`, `pump-single`. |
| Difficulty / meter | Difficulty is the named slot (Beginner…Challenge, Edit); meter is the numeric rating shown for it. Neither is comparable across games or eras. |
| Course / Trail | A course is a list of song/chart entries or selection criteria, from a `.crs` file, autogenerated from the library (no file), or a profile edit course; a trail is that course resolved against the loaded library for one steps type and course difficulty. |
| Game type / style | Game type is the game (`dance`, `pump`, …) with its input scheme; a style is a way of playing it (single, versus, double, …) mapping players to controllers and columns. |
| Metrics / metrics group | Theme configuration in `metrics.ini`; a group is one `[Section]` of it, usually named for a screen or actor, with `Fallback=` chaining to another group. |
| Actor / command / message | An actor is a node in the presentation tree; a command is a named behaviour defined in theme Lua/metrics (`On`, `Off`, …); a message is a named broadcast delivered to subscribers. |
| Screen / overlay screen | A screen is a full-screen actor tree with a lifecycle; overlay screens persist on top of the screen stack (system messages, credits). |
| BGAnimations | Theme Lua/XML that composes a screen's background, foreground, and overlay layers. |
| Operator menu | The service/options menu (coin-op heritage), reached by the operator key; where machine settings live. |
| Preference | A named, typed setting registered in code (`Preference<T>`), persisted to `Save/Preferences.ini` unless immutable or static-overridden. |
| MSD | The `#TAG:value;` text container format used by simfiles (`.sm`/`.ssc`) and course files (`.crs`); parsed by `MsdFile`. |
| FastLoad | The default loading mode that trusts the per-song cache without checking the simfile directory hash, and the per-course cache on existence alone (§5, cref:11). |
| VFS mount | A real directory or ZIP attached at a virtual path in `RageFileManager`; later mounts shadow earlier ones at the same path. |
| Singleton / manager | One of the global manager objects (`SONGMAN`, `THEME`, …) constructed in `sm_main`; the engine's unit of ownership (§2–§3). |
| Theme fallback | Element/metric lookup chain: current theme, then its `FallbackTheme`, down to the built-in `_fallback` theme. |
