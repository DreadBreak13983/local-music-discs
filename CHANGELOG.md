# Changelog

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
