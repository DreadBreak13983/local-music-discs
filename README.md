# Local Music Discs

A standalone Fabric mod for **Minecraft 26.3** that turns vanilla jukeboxes into local music players. No music is bundled: you add your own direct OGG Vorbis URLs or upload local OGG files.

## Features

- **Custom Music Disc** (crafted from any music disc plus one gold ingot). Optional Galacticraft compatibility covers the four **music-less** legacy discs from the **Boobcat Edition 26.3 - Unofficial Fabric Port**. Galacticraft builds whose legacy discs contain built-in music are **not supported**: mixing them with this mod can start their built-in music alongside this mod's audio.
- **Jukebox interface:** right-click an empty jukebox with a supported disc to insert it and open the interface. Right-clicking a jukebox that already holds a supported disc opens the interface again and does not eject or replace the disc.
- **Clickable and draggable progress bar**, previous/next, play/pause/resume, Eject and four playback modes: Sequential, Loop list, Shuffle and Repeat one.
- **Playlist tab:** add URLs and uploaded tracks, play them, remove them; tracks already in the playlist are selected instead of duplicated.
- **Settings tab:**
  - **Volume / Boost** slider: 0–200% in 5% steps, shared per jukebox. 0–100% adjusts normal volume; above 100% applies real gain up to 2×, shown as **Boost**;
  - playback range 1–128 blocks (linear volume fade, default 64; full volume at the jukebox, silence at the edge);
  - speed/pitch 0.5×–2.0× using presets or any typed value;
  - jump time in seconds or `mm:ss` / `hh:mm:ss`.
- **Pause and Eject hardening:** pause survives closing and reopening any Minecraft screen; seeking while paused keeps the rebuilt OpenAL stream paused until Resume. Eject stops playback even when a stream finishes loading late, and state packets reconcile stale or mismatched playback sessions.
- **Direct URL playback:** each client downloads and validates the OGG itself, then all ready clients start together.
- **Uploads:** choose a local `.ogg` up to 20 MB through the native file picker; it is stored on the server, saved in the world and added to the playlist.
- **Server library and privacy:** uploads can be public or private; the uploader or an operator can delete them. Private track names are hidden from other viewers.
- **Mute system:** operators can use `/localmusicdiscs mute <player>` and `/localmusicdiscs unmute <player>`.
- Speed and pitch are coupled through OpenAL; independent pitch shift/time-stretch is not implemented.
- English and Simplified Chinese localization.

## Requirements

- Minecraft **26.3**, Fabric Loader, Fabric API **0.166.2+26.3 or newer for 26.3**.
- The server and every client that should hear local music need this mod. All copies must be the same build; the mod version is 1.0.0, and older development builds have incompatible jukebox control packets.
- Optional: the **music-removed Boobcat Edition 26.3 - Unofficial Fabric Port**, for its four legacy disc items. Do not use this optional path with a Galacticraft build that gives those items built-in music.

## Quick start

1. Craft a **Custom Music Disc** from any music disc + a gold ingot, or take it from the Tools & Utilities creative tab.
2. Place a jukebox and right-click it with the disc to insert it and open the interface.
3. Open the **Music** tab to add a direct OGG URL or upload an OGG file.
4. Use the transport row and the **Playlist** tab; open **Settings** for the Volume/Boost slider, numeric range, speed and jump-time values.
5. Pause, seek, range/speed changes, track changes and Eject are available only in the interface. Seeking while paused keeps playback paused; press Resume to continue from the new position.

## Limits and notes

- Only **Ogg Vorbis** is supported. MP3, WAV, FLAC, Ogg Opus, WebM and streaming pages are not supported.
- Uploads: max **20 MB**. URL downloads: max **50 MB**, `http`/`https` direct links only.
- URL files are downloaded independently by each client; a URL only the host can reach will fail for other clients.
- Jukebox playlists, playback mode, speed, volume/boost and range are held in server session memory and are **not persisted across a server restart**. Uploaded files, upload metadata and mute state are persistent.
- Seeking decodes from the start of the Ogg stream, so a long seek can take a moment.
- Speed and pitch are coupled; valid numeric speed is 0.5–2.0.
- Volume/Boost is shared per jukebox. Values above 100% raise OpenAL gain up to 2× and can clip or distort loud tracks; the game's Records/master volume and distance fade still apply.
- No music is bundled with this mod.
- Galacticraft legacy discs are recognised by item ID only; the mod does not inspect or control built-in songs. Use this compatibility path only with music-less legacy discs such as those in the Boobcat Edition port. Galacticraft builds that give the same four items built-in music can play two tracks at once and are unsupported.

## Verified

Automated checks in an isolated Fabric development instance covered the jukebox UI, OpenAL playback/channel pause, timeline click/drag, pause-seek regression, closing/reopening the interface while paused, Eject reconciliation, numeric range/speed/time values, the Volume/Boost slider (150% reached server/client state with computed base gain 0.982 and boost 1.500; 50% returned boost to 1.000), the linear distance fade (1.000 at 0 blocks, 0.500 at 64, 0.000 at 128 with range 128), URL and upload playback, playlist, right-click behaviour, and recipe matching for all 22 vanilla discs plus the Custom Music Disc. The final automated run ended with `MUSICDISCSTEST PASS`. See the README in the source package for the full validation scope and untested cases.

## AI disclosure

Developed primarily by AI under the direction of **DreadBreak13983**. API research, implementation, tests and documentation were produced by AI; feature decisions and bug reports came from the user. This is a work-in-progress project; support and updates are not guaranteed.

## License

MIT. See [LICENSE](LICENSE) in the source package.
