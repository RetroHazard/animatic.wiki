Animatic is a native Rust successor to **AniDB O'Matic (AOM)** for Windows and Linux. It manages
local media files and their AniDB records, keeps MyList edits safe while offline, and imports an
existing AOM library without modifying it.

These pages describe what the desktop application does today. A setting that is stored but has no
effect, or a library capability that has no screen, is labeled as such. Linux runtime behavior and
production AniDB traffic have not been exercised by the project; see
[Status and limits](Installation#status-and-limits).

## Get started

| Page | Read it for |
|---|---|
| [Installation](Installation) | Status and limits, downloading and verifying a release, building from source |
| [Running Animatic](Running-Animatic) | Starting the application and the complete command-line reference |
| [Data locations](Data-Locations) | Where the database and settings live, portable and rehearsal profiles |
| [First launch](First-Launch) | Safe first-run settings and AniDB client registration |

Coming from AOM? Read [Migrating from AOM](Migrating-from-AOM) before the first launch.

## Use Animatic

| Page | Read it for |
|---|---|
| [Main window](Main-Window) | Layout, status bar and progress, searching and tables, menus, keyboard shortcuts |
| [Library pages](Library-Pages) | Overview, MyList, Anime, Advanced search, Hashed files, Groups, Genres, Queue, Log and the anime detail window |
| [Hashing and identification](Hashing-and-Identification) | Adding files, the single-pass hashes and identifying files on AniDB |
| [Managed folders and scans](Managed-Folders-and-Scans) | Folder rules, manual and scheduled scans, settle delay and safe removal of missing files |
| [AniDB synchronization](AniDB-Synchronization) | The command queue, MyList edits and failure handling |
| [Renaming files](Renaming-Files) | Previewing and applying a rename to one file |
| [Exports](Exports) | Statistics and hash exports |
| [External tools](External-Tools) | External players and AVDump |
| [Options window](Options-Window) | Every category of **Tools → Options…** |
| [Updating Animatic](Updating-Animatic) | Checking for, verifying and installing a newer release |
| [Migrating from AOM](Migrating-from-AOM) | Importing an AOM databank and AOM settings |

## Settings and renaming

| Page | Read it for |
|---|---|
| [Settings reference](Settings-Reference) | Every `settings.json` key: type, default, Options control and whether it does anything |
| [Settings files](Settings-Files) | Loading, saving, backup recovery, credentials in the system keystore and the AOM settings import |
| [Rename language](Rename-Language) | Syntax, values and coercion, variables and user functions |
| [Rename functions and objects](Rename-Functions-and-Objects) | Every built-in function and object property |
| [Rename targets and apply](Rename-Targets-and-Apply) | How a result becomes a path, blocking rules and the built-in naming conventions |
| [Rename patterns](Rename-Patterns) | Worked patterns, pitfalls, diagnostics and how to verify a pattern |

## Troubleshooting

| Page | Read it for |
|---|---|
| [Troubleshooting](Troubleshooting) | Limits, a symptom index, which files are in use, startup problems and recurring messages |
| [Backups and recovery](Backups-and-Recovery) | Backups, settings recovery, temporary and leftover files |
| [Network and sync problems](Network-and-Sync-Problems) | Network access, credentials, cooldowns and bans, queue states, update problems |
| [File and import problems](File-and-Import-Problems) | Scans, offline drives, hashing, renaming, AOM imports, external tools |
| [Reporting problems](Reporting-Problems) | Privacy-safe support requests and bug reports |

## Compared with AOM

[Feature parity](Feature-Parity) maps every AOM workflow to its Animatic equivalent and lists
what exists only in the Rust libraries, what is stored without effect and what is not
implemented.

## About this wiki

The wiki is published from the
[`wiki/` folder of the repository](https://github.com/RetroHazard/animatic/tree/main/wiki), and
release archives carry the same pages in `docs/` for offline reading. Corrections go through a
pull request; edits made in the wiki editor are overwritten by the next publish.
Developer documentation (architecture, storage and network contracts, development and releases)
stays in the repository: see the
[developer documentation index](https://github.com/RetroHazard/animatic/blob/main/docs/README.md).
