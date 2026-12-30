# Changelog

## 1.0.0 (unreleased development build)

### Music and jukebox

- Standalone Fabric mod for Minecraft 26.3 with a Custom Music Disc, direct URL OGG playback and chunked OGG uploads.
- Persistent server music library, per-player URL history, public/private upload visibility, mute/unmute commands and English/Simplified Chinese localization.
- Optional support for Galacticraft's four legacy discs.
- Jukebox interface with clickable and draggable timeline, previous/play/pause/resume/next, Sequential/Loop list/Shuffle/Repeat one modes, speed/pitch control and Eject.
- Pause, seek, range/speed changes, track changes and Eject are available only in the interface. Right-clicking an occupied supported jukebox opens the interface without ejecting or replacing the disc.
- Per-jukebox music playlist with add, remove/play, deduplication and automatic track advance.
- Shapeless recipe: any disc in Fabric's `c:music_discs` tag, the Custom Music Disc itself or an installed Galacticraft legacy disc, plus one gold ingot, crafts one Custom Music Disc.
- Numeric Settings tab: playback range 1–128 blocks, speed/pitch 0.5–2.0× and jump time in seconds or `mm:ss`/`hh:mm:ss`. Empty fields stay unchanged and current values are shown as hints.
- Explicit linear distance fade from full volume at the jukebox to silence at the configured radius (default 64 blocks). The client disables OpenAL's duplicate attenuation and computes the fade from the live listener position.
- Seeking while paused keeps playback paused at the new position; Resume continues from there with the timeline advancing. The client waits until a freshly rebuilt OpenAL channel is actually playing before applying pause.

### Release status

- Version remains `1.0.0` for development builds until the public release.
- Jukebox playlists, playback mode, speed and range are kept in server session memory and are not persisted across a server restart. Uploaded files, upload metadata and mute state are persistent.
- Automated verification uses an isolated development instance; the operating system file picker, Galacticraft-installed recipe variants and simultaneous two-client controls were not re-run in the final automated pass.
