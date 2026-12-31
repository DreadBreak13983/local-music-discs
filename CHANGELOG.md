# Changelog

## 1.1.0 — restrictions, personal ignore and pause/menu fixes (2027-01-01)

### Added

- Operator commands `/localmusicdiscs denyuse <player>` and `/localmusicdiscs allowuse <player>`. A use-denied player cannot open the jukebox interface, insert/replace or eject a disc, upload or delete, pause/resume, seek, change transport mode/rate/range/volume or start tracks. An interface already open for that player closes with a chat message. The restriction does not block listening by itself.
- Operator commands `/localmusicdiscs denylisten <player>` and `/localmusicdiscs allowlisten <player>`. A listen-denied player is removed from active playback immediately and receives no prepare/control packets for later tracks. Allowing again applies to the next playback; mid-track rejoin is not supported.
- Per-player uploader ignore: `/localmusicdiscs ignore <player>`, `/localmusicdiscs unignore <player>` and `/localmusicdiscs ignorelist`. Ignoring filters only uploads owned by that uploader's UUID for that listener, persists per world, stops that uploader's current track immediately and does not affect URL tracks or other listeners. Unignoring applies to the next playback; self-ignore is rejected.
- Persistent `use_denied.json`, `listen_denied.json` and `ignored_uploaders.json` files in the world's `localmusicdiscs` folder. Uploader names continue to be shown by the existing server-library source tooltip.
- A use-denied player's local music cannot be paused through the singleplayer ESC menu: the client leaves local music channels running while vanilla pauses other sounds, and the server ignores pause requests from a use-denied listener. If the restriction is applied during an existing menu pause, playback resumes.

### Fixed

- Singleplayer ESC pause could leave the local OpenAL channel paused while the server timeline and progress bar kept moving. The client now sends a menu-pause/menu-resume action tied to the local pause, and the server freezes and resumes the jukebox timeline and all listeners' audio together. Returning to the jukebox resumes both.
- Reloading resources (for example changing language) or the sound engine could destroy the local stream without rebuilding it, leaving the interface moving with no audio. A `SoundEngine.reload` mixin now rebuilds active local streams at their saved position after the reload, preserving user pause, singleplayer menu pause, rate, range and volume.

### Verification

- The full 1.0.0 regression flow passed on 1.1.0 (`MUSICDISCSTEST PASS`), including interface controls, seek/pause/resume, rate, volume/boost, distance fade, loop, upload and Eject.
- The extended 1.1.0 run checked ESC pause synchronization, paused resource-reload recovery and resume on returning to the interface; denyuse blocking interface opening, pause, toggle, Eject and disc insertion; denylisten stopping active audio and blocking later playback; allowuse/allowlisten restoring the next permitted action; ignore/unignore by uploader UUID using a second player profile for command resolution; and final creative-mode reset.

## 1.0.0 — initial public release (2027-01-01)

### Music and jukebox

- Standalone Fabric mod for Minecraft 26.3 with a Custom Music Disc, direct URL OGG playback and chunked OGG uploads.
- Persistent server music library, per-player URL history, public/private upload visibility, mute/unmute commands and English/Simplified Chinese localization.
- Optional support for Galacticraft's four legacy discs.
- Jukebox interface with clickable and draggable timeline, previous/play/pause/resume/next, Sequential/Loop list/Shuffle/Repeat one modes, speed/pitch control and Eject.
- Pause, seek, range/speed changes, track changes and Eject are available only in the interface. Right-clicking an occupied supported jukebox opens the interface without ejecting or replacing the disc.
- Per-jukebox music playlist with add, remove/play, deduplication and automatic track advance.
- Shapeless recipe: any disc in Fabric's `c:music_discs` tag, the Custom Music Disc itself or an installed Galacticraft legacy disc, plus one gold ingot, crafts one Custom Music Disc.
- Numeric Settings tab: playback range 1–128 blocks, speed/pitch 0.5–2.0× and jump time in seconds or `mm:ss`/`hh:mm:ss`. Empty fields stay unchanged and current values are shown as hints.
- Settings now includes a shared **Volume / Boost** slider: 0–200% in 5% steps. 0–100% adjusts normal volume; above 100% applies up to 2× gain, shown as Boost.
- The server validates and synchronizes volume per jukebox in state, start and control packets. Every listener hears the same setting, and it combines with distance fade while still respecting the game's Records and master volume.
- Boost bypasses vanilla's 1.0 sound-instance clamp only for local music tracks and raises the OpenAL source maximum gain to 2.0, so the displayed boost is an actual output gain rather than a UI-only value.
- Explicit linear distance fade from full volume at the jukebox to silence at the configured radius (default 64 blocks). The client disables OpenAL's duplicate attenuation and computes the fade from the live listener position.
- Seeking while paused keeps playback paused at the new position; Resume continues from there with the timeline advancing. The client waits until a freshly rebuilt OpenAL channel is actually playing before applying pause.
- Closing the jukebox interface no longer resumes paused music. Screen closes call vanilla `SoundEngine.resume()`; a client mixin now skips local music instances with a held pause so the OpenAL channel stays `AL_PAUSED` until Resume.
- Eject is hardened against stale/racing client audio. Jukebox state packets now reconcile and stop local sessions whose playback id no longer matches or whose block has no disc, and cancelled dynamic sounds cannot be resurrected by an asynchronous stream load completing late.
- Automated verification measured the 150% setting reaching the server and client, computed base volume 0.982, boost 1.500, live OpenAL gain 1.473 and maximum gain 2.000; at 50%, boost returned to 1.000 and live gain dropped to 0.491. The existing distance-fade checks remained unchanged and the full run ended with `MUSICDISCSTEST PASS`.

### Release status

- First public release: version 1.0.0.
- Jukebox playlists, playback mode, speed, volume/boost and range are kept in server session memory and are not persisted across a server restart. Uploaded files, upload metadata and mute state are persistent.
- Automated verification uses an isolated development instance; the operating system file picker, Galacticraft-installed recipe variants and simultaneous two-client controls were not re-run in the final automated pass.
