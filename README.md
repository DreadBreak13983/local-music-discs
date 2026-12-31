# Local Music Discs

Standalone Fabric mod for **Minecraft 26.3** that turns a normal jukebox into a local music player with a URL/upload library, a music playlist and full playback controls.

![Jukebox music interface](docs/screenshot-jukebox.png)

![Playlist tab](docs/screenshot-playlist.png)

![Settings tab](docs/screenshot-settings.png)

- **Version:** 1.1.0
- **Status:** Public release 1.1.0 (2027-01-01)
- **Minecraft:** 26.3
- **Fabric Loader:** 0.20.1 (requires >= 0.15.3)
- **Fabric API:** 0.166.2+26.3 or newer for 26.3 (requires >= 0.166.2+26.3)
- **Java:** 25
- **License:** MIT

See [CHANGELOG.md](CHANGELOG.md) for version history.

## Features

- Adds a **Custom Music Disc** to the vanilla **Tools & Utilities** creative tab, immediately after the vanilla music discs. It can be crafted from **any music disc plus a gold ingot**.
- The recipe recognises every disc in Fabric's `c:music_discs` convention tag (all 22 vanilla music discs and modded discs that declare themselves music discs), the Custom Music Disc itself, and optionally Galacticraft's four legacy discs when Galacticraft is installed.
- Optional support for Galacticraft's four legacy discs when Galacticraft is installed (`galacticraft:legacy_music_disc_mars`, `..._mimas`, `..._orbit`, `..._spacerace`). The mod itself is completely standalone and does not require Galacticraft.
- Right-click an empty jukebox while holding a supported disc to insert it and open the **jukebox interface**. Right-clicking a jukebox that already holds a supported disc opens the interface again, whether you hold a disc or nothing. It does not eject or replace the disc.
- **Pause, seek, speed/range/volume changes, track changes and Eject are only available inside the interface.** Right-clicking can no longer pause or pop out a supported disc.
- **Pause survives closing the interface.** Closing any Minecraft screen normally resumes all OpenAL channels; this mod keeps its user-paused music channel paused. Reopening the jukebox shows the paused state and only Resume (or another explicit playback action) continues it.
- **Clickable and draggable progress bar.** Click anywhere on the bar to seek there, or press and drag to preview and release to seek.
- **Seeking while paused keeps playback paused.** The target position is sent to the server immediately and the timeline updates; press Resume to continue from the new position with the progress bar moving again.
- **Configurable distance fade.** Jukebox music fades linearly from full volume at the jukebox to silence at the selected radius, from 1 to 128 blocks. The default is 64 blocks. The client computes this fade itself so it works consistently regardless of the jukebox's default OpenAL attenuation.
- **Volume and boost slider:** the Settings tab offers 0–200% in 5% steps. 0–100% adjusts normal volume; above 100% applies a real gain boost shown as **Boost**. The setting belongs to the jukebox, is validated by the server, synchronizes to every listener and combines with distance fade. Default: 100%.
- **Transport controls:** previous, play/pause/resume, next, playback mode, speed/pitch and Eject.
- **Numeric controls:** type a playback range (1–128 blocks), a speed/pitch factor (0.5–2.0) and/or a target time, then press **Apply**. Empty fields are left unchanged. The current range and speed appear as hints in their fields.
- **Playlist tab:** every URL and uploaded track you add is appended to the jukebox's playlist. Click an entry to play it or `×` to remove it. URLs and uploads already in the playlist are selected instead of duplicated.
- **Playback modes:** Sequential, Loop list, Shuffle and Repeat one. In sequential mode playback stops after the last track; loop and repeat wrap; shuffle avoids repeating the same track twice in a row when possible.
- **Speed/pitch control:** presets `0.5×`, `0.75×`, `1.0×`, `1.25×`, `1.5×` and `2.0×`, plus a numeric input for any value in that range. Speed and pitch are linked (OpenAL changes both through the playback rate); this is a coupled speed/pitch control, not an independent pitch shifter.
- **Numeric time jump:** enter seconds (`30`, `30.5`) or `mm:ss` / `hh:mm:ss` (`01:30`) to jump to that position in the current track. The value is validated against the track duration.
- **Direct URL playback:** enter an `http`/`https` URL that points directly to an OGG Vorbis file. The server sends the URL to all players; each client downloads and validates it on its own. The server waits for all ready responses (or its timeout), then starts all ready clients at the same time.
- **Upload playback:** click **Upload OGG** to open the native system file picker and choose a local `.ogg` file (maximum **20 MB**). The file is sent to the server in chunks, saved persistently in the world, added to the playlist and starts playing when the upload finishes.
- **Server music library:** the uploader chooses Public or Private. Public uploads are visible to everyone; Private uploads are visible only to the uploader and operators. The uploader or an operator can delete an upload; deleting also removes the server file, removes it from affected playlists and stops its playback.
- **Per-player URL history:** saved on the player's client, shown in the Music tab, and manually deletable. The last 100 URLs are kept.
- **Mute system:** everyone can use the feature by default. Operators can mute/unmute a player with `/localmusicdiscs mute <player>` and `/localmusicdiscs unmute <player>`. Muted players cannot upload, add tracks or start tracks, but can still listen, pause/resume an existing track, seek, change mode/rate or Eject from an open interface.
- **Use restriction commands:** operators can run `/localmusicdiscs denyuse <player>` and `/localmusicdiscs allowuse <player>`. A denied player cannot open the jukebox interface, insert/replace or eject a disc, upload or delete, pause/resume, seek, change mode/rate/range/volume or start tracks. An interface already open for that player closes with a chat message. The restriction does not itself block listening; `denylisten` is separate.
- **Listen restriction commands:** operators can run `/localmusicdiscs denylisten <player>` and `/localmusicdiscs allowlisten <player>`. A listen-denied player receives no playback prepare/control packets and any current local audio stops immediately. Allow again with `allowlisten`; rejoining a track already in progress is not supported, so the next playback is the first one they hear again.
- **Personal uploader ignore:** any player can run `/localmusicdiscs ignore <player>`, `/localmusicdiscs unignore <player>` and `/localmusicdiscs ignorelist` to stop hearing tracks uploaded by that player. Ignoring is stored by the uploader's UUID, persists per world, stops that uploader's current track for the listener immediately and does not affect URL tracks (which have no uploader). Unignoring applies to the next playback. Ignoring yourself is rejected. Uploads still show their uploader's name as the source in the server library tooltip.
- **Singleplayer ESC pause is synchronized.** Opening the ESC pause menu pauses both the live OpenAL channel and the server jukebox timeline; the progress bar no longer keeps moving silently behind a paused sound. Returning to the jukebox resumes both together. A use-denied player cannot pause through this menu either: their local music channels keep playing and the server ignores pause requests. If the restriction is applied while they were already menu-paused, playback resumes.
- **Resource reload recovery:** changing language/resource packs or reloading the sound engine rebuilds each active local stream at its saved position. User pause, singleplayer menu pause, rate, range and volume are preserved, and the server state and progress bar stay in sync after the reload.
- The interface does not pause the world, including in single-player.
- Localization: English (`en_us`) and Simplified Chinese (`zh_cn`).

## Requirements

- Minecraft 26.3, Fabric Loader, Fabric API.
- The server and every client that should use or hear local music need this mod.
- All clients and the server must use the **same build**. This is the 1.1.0 public release; replace older copies together because 1.0.0 and older builds have incompatible library and jukebox control packets.
- Optional: Galacticraft with the four legacy disc item IDs (for example the Boobcat Edition 26.3 Fabric port).
- The normal game audio must be available. Playback uses the game's **Records** sound category.

## How to use

1. Obtain a **Custom Music Disc** from the Tools & Utilities creative tab, or craft one from any music disc + a gold ingot in a crafting grid (shapeless).
2. Place a jukebox and right-click it while holding the supported disc. The disc is inserted and the jukebox interface opens.
3. From now on, right-clicking that jukebox with a disc in hand or with an empty hand opens the interface. It does not swap or eject the disc.
4. Use the transport row:
   - `<` / `>`: previous / next track;
   - play button: play, pause, resume or "Preparing..." while a track is loading;
   - mode button: cycles Sequential, Loop list, Shuffle, Repeat one;
   - rate button: cycles `0.5×` through `2.0×` (speed and pitch together);
   - **Eject**: stops playback, removes the disc from the jukebox and returns it to your inventory (or drops it if your inventory is full).
   - Open the **Settings** tab for the **Volume / Boost** slider plus three numeric fields and an **Apply** button:
     - **Volume / Boost**: drag from 0% to 200% (5% steps). 0–100% is normal volume, above 100% is boost;
     - **Range**: blocks, 1–128 (default 64). Volume fades linearly to zero at this radius;
     - **Speed**: `0.5`–`2.0`, changes speed and pitch together;
     - **Jump time**: seconds or `mm:ss` / `hh:mm:ss` to seek the current track.
     Fill any combination (leave a field empty to keep its current value) and press **Apply**. The current range and speed are shown as gray hints while a field is empty.
5. In the **Music** tab, add tracks:
   - **URL:** paste a direct `http`/`https` OGG Vorbis URL and click **Add & play**; or
   - **Upload:** set **Visibility** to Public or Private first, then click **Upload OGG**, pick an `.ogg` file (max 20 MB) in the system file window, and wait. The track is stored, added to the playlist and starts playing.
   - The left list is **URL history (this player)** (click a URL to add/play it; `×` removes it from local history).
   - The right list is the **Server music library** (click an entry to add/play it; `×` deletes it if you are allowed). Deleting a server upload asks for confirmation.
   - Use the `<` / `>` buttons to page through a list.
6. Open the **Playlist** tab to see the jukebox's music list. Click a row to play it, or `×` to remove it from the playlist. Removing the current track stops playback and leaves the other entries in place.
7. Operators can run:
   - `/localmusicdiscs mute <player>`
   - `/localmusicdiscs unmute <player>`
   - `/localmusicdiscs denyuse <player>` / `/localmusicdiscs allowuse <player>`
   - `/localmusicdiscs denylisten <player>` / `/localmusicdiscs allowlisten <player>`
8. Any player can manage their own listening with `/localmusicdiscs ignore <player>`, `/localmusicdiscs unignore <player>` and `/localmusicdiscs ignorelist`.
9. Breaking or otherwise removing the jukebox disc stops playback and cleans up its playlist state. Ejecting through the interface is the intentional way to get the disc back.

## Control reference

| Control | Where | Effect |
| --- | --- | --- |
| Click progress bar | Jukebox interface | Seek to the clicked time |
| Drag progress bar | Jukebox interface | Preview a new time; release to seek |
| Play / Pause / Resume | Jukebox interface | Transport for the current track |
| Previous / Next | Jukebox interface | Manual track selection; honours shuffle for random selection |
| Mode button | Jukebox interface | Sequential → Loop list → Shuffle → Repeat one → Sequential |
| Rate button | Jukebox interface | `0.5×` → `0.75×` → `1.0×` → `1.25×` → `1.5×` → `2.0×` → `0.5×` |
| Volume / Boost slider (`音量 / 增强`) | Settings tab | Drag 0–200% in 5% steps; above 100% boosts gain up to 2× |
| Range field (`播放范围`) | Settings tab | Enter 1–128 blocks and press Apply; fades linearly to silence at the radius |
| Speed field (`播放倍速`) | Settings tab | Enter 0.5–2.0 and press Apply; speed and pitch change together |
| Jump field (`跳转时间`) | Settings tab | Enter seconds or `mm:ss`, press Apply to seek the current track |
| Eject | Jukebox interface only | Stops playback and returns the disc |
| Right-click occupied jukebox | In world | Opens the interface; never pauses, ejects or swaps the disc |
| Right-click empty jukebox with supported disc | In world | Inserts the disc and opens the interface |

## Playback modes

- **Sequential:** play from the current entry to the end of the playlist, then stop and clear the current selection.
- **Loop list:** after the last entry, continue at the first entry.
- **Shuffle:** choose a random next entry, avoiding an immediate repeat when more than one entry exists.
- **Repeat one:** restart the same entry when it ends. Pressing Next/Previous still moves manually.

## Permissions

| Action | Who |
| --- | --- |
| Use URL / upload / play / listen | All players by default |
| Open the interface and use open transports, volume, speed/range or Eject | Any player who can reach the jukebox, unless muted for actions that start tracks |
| Add/start tracks and upload | Not muted; uploader must be able to see an upload |
| Use or control a jukebox, insert/eject a disc, upload or delete | Not use-denied |
| Mute or unmute a player | Operator / gamemaster permission (`COMMANDS_GAMEMASTER`) |
| Deny or allow a player's use of custom discs / hearing of custom music | Operator / gamemaster permission (`COMMANDS_GAMEMASTER`) |
| Ignore or unignore an uploader, list ignored uploaders | Any player, for their own listening only |
| Choose Public or Private for an upload | The uploader at upload time |
| See a Public upload in the server library | Everyone |
| See a Private upload in the server library | Uploader and operators |
| Delete a server upload | Uploader or operator (OPs can delete any upload) |
| Delete a URL-history entry | The local player (client-side only) |

- A muted player still hears music started by someone else. Mute blocks uploading, adding tracks and starting tracks; it does not block listening or using the open interface's pause/seek/mode/rate/volume/Eject controls.
- A use-denied player cannot use any jukebox function, including pause, seek, transport, settings and Eject, and cannot open the interface or insert an empty jukebox's disc. They can still hear custom music unless separately listen-denied. A use-denied player's ESC pause menu also does not pause their local music.
- A listen-denied player is not sent playback for any track and is dropped from an active session immediately. They can still operate a jukebox if not use-denied. Allowing listening again does not add them to a track already in progress.
- Ignoring an uploader affects only that player's hearing of uploads owned by the uploader's UUID. It does not remove entries from the jukebox playlist, does not affect other listeners and does not affect URL tracks. Unignoring applies to the next playback.
- **Private** hides a track from other players' server library and hides its name in playlist/state packets. If that track is playing, all players present in the level still hear the jukebox like any other record.
- OPs can see every upload in the server library, including other players' Private uploads, and can delete any of them.
- The interface is a shared jukebox control: any player who can open it can control transport, playlist removal, mode/rate/range/volume and Eject. There is no per-player lock in 1.1.0.

## Limits and important notes

- Only **Ogg Vorbis** is supported. The client and server check for an `OggS` container and a `vorbis` header. MP3, WAV, FLAC, Ogg Opus, WebM, etc. are rejected.
- Uploads: **max 20 MB**, `.ogg` only, chosen through the native file dialog.
- URL downloads: **max 50 MB**, `http`/`https` only.
- YouTube, Bilibili, streaming pages, HLS/DASH manifests and other non-direct links are **not** supported. No extractor is included.
- Each client downloads the URL independently. A URL that only the server/host can reach, or that blocks other clients, may fail for those players. A client that fails to prepare is skipped; the session starts when the server has all responses or its timeout expires.
- The server does **not** fetch the URL; it only passes it to clients. Clients validate the downloaded bytes before playback.
- **Speed and pitch are coupled.** Both the presets and the numeric speed input apply one OpenAL pitch factor, which changes both tempo and pitch. Independent pitch shifting/time-stretching is not implemented in 1.1.0. Valid speeds are limited to `0.5`–`2.0`.
- **Distance fade** is linear in blocks: `gain = clamp(1 - distance / range, 0, 1)`. The default range is 64 blocks, like the vanilla jukebox radius; the maximum is 128. At 64 blocks with range 128 the gain is 0.5; at 128 blocks it is 0. Sound still streams silently outside the range, so turning the range up while a player is far away brings it back without restarting the track.
- **Volume / Boost** is shared per jukebox and ranges from 0% to 200% in 5% steps. 0–100% scales normal volume; above 100% raises the OpenAL source maximum gain and can reach 2× at the jukebox. The effective gain is still multiplied by distance fade, the game's Records category volume and master volume. Very loud/boosted tracks can clip or distort; lower the game or jukebox volume if needed.
- Seeking decodes the Ogg stream from the beginning and discards frames up to the requested position through vanilla's JOrbis decoder. A seek on a long track can therefore take a moment before the new audio starts.
- The playlist, its order, the selected mode, the rate, the volume/boost setting and the playback range are held in server memory for the current server session. They are **not saved** across a server restart; after a restart the jukebox still contains its disc, but its playlist starts empty with Sequential/`1.0×`/100%/64-block defaults. Uploaded audio files, upload metadata, mute state, use/listen restrictions and personal uploader ignore lists are persistent.
- The recipe tag uses Fabric's `c:music_discs` convention tag. A modded disc works if that mod adds it to `c:music_discs`; other modded discs outside that tag and outside the optional Galacticraft legacy list are not matched.
- No music is bundled with this mod. The OGG files used during development testing are not included in the release jar or source zip.
- Not affiliated with Mojang/Microsoft, Galacticraft, or Boobcat. The optional Galacticraft support only references existing item IDs; no Galacticraft code or assets are bundled.

## Data storage

**Server (inside the world folder):**

- `<world>/localmusicdiscs/uploads/<uuid>.ogg` — uploaded audio
- `<world>/localmusicdiscs/uploads.json` — upload metadata (owner, name, visibility, size, creation time)
- `<world>/localmusicdiscs/muted.json` — muted player UUIDs
- `<world>/localmusicdiscs/use_denied.json` — players denied all custom-disc use
- `<world>/localmusicdiscs/listen_denied.json` — players denied hearing custom music
- `<world>/localmusicdiscs/ignored_uploaders.json` — per-listener ignored uploader UUIDs and cached names

Uploads, the mute list, both restriction lists and the personal ignore lists are persisted in the world and are available again after a server restart. Each jukebox's playlist/mode/rate/volume/range is held in memory for the life of the server session (see Limits).

**Client (per player):**

- `config/localmusicdiscs/url_history.json` — URLs used in the Music tab, newest first, max 100
- Downloaded/prepared OGG bytes are cached in memory for the current client session (up to 6 tracks, at most 100 MB) to make repeat/loop transitions fast; they are not written to a cache folder.

## Verification

The 1.1.0 build was tested in an isolated Fabric Loom development instance (a copy of a generated test world; the normal game instance and its saves were not modified). Tests used the real mod jar, the real client/server network path, the real screen widgets and the real OpenAL sound engine. The test automation sent mouse events through `Screen.mouseClicked`, `mouseDragged` and `mouseReleased`, and placed the block/inventory through the integrated server. A full 1.0.0 regression run and an extended 1.1.0 limits/pause run were both executed on the same build; both ended with `MUSICDISCSTEST PASS`.

Verified in the final isolated run:

- ESC pause in singleplayer pauses both the server timeline and the live client audio; the position stays fixed while the pause menu is open. Returning to the jukebox interface resumes the audio and advances the position again.
- A resource reload while ESC-paused rebuilds a fresh local stream at the saved position. It remains `AL_PAUSED`, the server stays Paused, and the position does not move during the hold; after returning to the game the playback resumes with the interface.
- `denyuse` closes an open interface, keeps the current music audible, and blocks interface reopen, Eject, toggle/pause, and a direct forged `PAUSE_FOR_MENU` action. Opening the singleplayer ESC menu while denied does not pause the server timeline or live audio.
- With a custom disc in hand on an empty jukebox, `denyuse` prevents insertion; `allowuse` allows insertion and opening the interface again.
- `denylisten` stops the active client audio immediately and a subsequent Add & play request produces no client audio/pending session. `allowlisten` lets the next playback start normally.
- The personal `ignore <player>` and `unignore <player>` commands were exercised with a second player profile available to command resolution. An upload owned by the ignored UUID did not start for the listener; after unignoring, the same upload started and played normally. Self-ignore was rejected. The ignore relation was confirmed in the persistent store.
- Right-clicking an empty jukebox with the Custom Music Disc inserts it and opens the jukebox interface.
- Direct URL download, OGG validation and duration parsing (105,461 ms test track).
- Clicking the progress bar at 35% seeks to that position.
- Dragging the progress bar from 20% to 60% seeks to that position on release.
- Seeking creates a fresh client audio stream; the client audio instance is started.
- Pause pauses both the server timeline and the live OpenAL channel (`pauseApplied=true`), and the position does not move while paused.
- Closing the jukebox interface while paused, waiting, and reopening it keeps server status Paused and the OpenAL source state at `AL_PAUSED` (4115); no resume happens merely from leaving the screen.
- While paused, clicking the progress bar at 50% moves both the server position and the visible timeline there, keeps the server in Paused status and keeps the freshly rebuilt client OpenAL stream paused. Resume then continues from that new position.
- Resume advances the position again and resumes the channel.
- Rate 1.25× reaches both the server state and the client audio instance.
- Numeric Apply: range `128`, speed `1.10` and jump time `00:30` entered through the interface reach the server state (`range=128`, `rate=1.1`, position about 31 seconds) and the client audio instance.
- Volume slider: clicking it at 150% reaches the server state and client pending audio state. With range 128 and the listener about 2.3 blocks from the jukebox, the computed normal gain is 0.982, boost is 1.500, and the live OpenAL channel reads gain 1.473 with maximum gain raised to 2.000.
- Lowering the slider to 50% reaches both states and reduces the live OpenAL gain to 0.491 with boost 1.000. The original distance-fade values remain unchanged.
- Distance fade: with range 128, the client sound's computed volume is 1.000 at 0 blocks, 0.500 at 64 blocks, 0.000 at 128 blocks and 0.000 at 192 blocks.
- Playback mode switches Sequential → Loop list.
- A short second track automatically advances back to the first track in Loop list mode.
- Playlist tab displays both entries; switching tabs works.
- Uploading a 22,768-byte OGG through `ClientUploader.startFile` stores it, adds it to the playlist as a third entry and starts playback.
- Empty-hand right-click on an occupied jukebox reopens the interface without ejecting the disc.
- Right-clicking an occupied jukebox while holding a Custom Music Disc reopens the interface without consuming or replacing it.
- Eject closes the interface, stops playback, clears the jukebox and returns the disc to the player.
- Eject also leaves no stale client pending playback and the previous OpenAL sound instance is inactive. Client-side reconciliation stops local audio whenever the authoritative jukebox state has no disc or advertises a different playback id.
- Recipe loading and crafting match for all 22 vanilla music discs and the Custom Music Disc with one gold ingot (23 variants; Galacticraft was not installed in the test instance, so its four optional disc IDs were skipped). The recipe tag uses `#c:music_discs`, so the vanilla 22 are contributed by Fabric API's convention tag.
- OpenAL initialized successfully on the test machine's Realtek headset device and the sound engine started.
- The final run log ended with `MUSICDISCSTEST PASS` and no mod-related exceptions.

Not covered by the final automated run:

- Two simultaneous clients against a dedicated server for the numeric/range controls (the server state/control code is multi-client by design, and URLs/uploads were already tested with two clients in an earlier development build, but the final controls were only run with one client).
- A Galacticraft-installed instance and its four legacy discs.
- The OS-native file picker itself (the final run entered through the same validated upload method as the picker path; the picker implementation was exercised in an earlier development build and is unchanged).
- Every mode's automatic transition (only Loop list auto-advance was run; Sequential, Shuffle and Repeat one stop/selection logic was compiled and reviewed).

## Building

Requires Java 25. Built and tested with Gradle 9.9.2 and Fabric Loom `1.20.0-alpha.31`.

```text
JAVA_HOME=<JDK 25> gradle build
```

Output: `build/libs/localmusicdiscs-1.1.0.jar`.

The source tree does not include the isolated test worlds, test audio, Gradle caches or build output.

## Implementation notes

- **Server-authoritative playback:** each jukebox has a server-side playlist, mode, rate, range, volume, current index, status and `nanoTime`-anchored timeline. The server validates every action, broadcasts a per-viewer `JukeboxStateS2C` (private upload names are hidden per viewer), and sends prepare/start/stop and pause/resume/seek/rate/range/volume control packets to clients. Clients animate the progress bar locally between state broadcasts. Numeric range/rate/jump and volume values are validated again on the server.
- **Jukebox interaction:** a server `UseBlockCallback` intercepts an occupied supported jukebox before vanilla can pop or swap its item and opens the interface instead. Eject is a separate server action from the interface. The client-side callback avoids predicting vanilla pop/swap for jukeboxes so the server can make that decision; ordinary vanilla jukebox interactions still fall through to vanilla server handling.
- **Non-pausing interface:** `JukeboxMusicScreen.isPauseScreen()` returns `false`, so the integrated server keeps ticking while the interface is open and upload/session handling can finish in single-player.
- **Audio streaming:** the client registers an in-memory Ogg stream per playback/seek and injects it through a `SoundBufferLibrary.getStream` mixin. Vanilla's `JOrbisAudioStream` decodes it and vanilla `SoundEngine`/OpenAL handles streaming, record-category volume and the sound source position. A `SeekableOggAudioStream` wrapper skips decoded frames for seeking. Every seek registers a fresh stream identifier.
- **Distance fade:** `DynamicSoundInstance.getVolume()` computes `clamp(1 - distance / range, 0, 1)` from the sound manager's listener position on every sound-engine volume update. The instance uses `Attenuation.NONE` and volume 1.0, so OpenAL does not apply a second attenuation and the configured radius is the only cutoff. SoundEngine's tickable-sound volume update writes this value to the live channel each tick, making range changes take effect without rebuilding the stream.
- **Volume and boost:** the volume slider sends 0–200%; the server clamps and broadcasts it, and start/control packets carry the current value. `DynamicSoundInstance` applies 0–100% to normal volume. For values above 100%, `SoundEngineVolumeMixin` lets only dynamic local-music instances carry the boost past vanilla's 1.0 clamp, and `ChannelVolumeMixin` raises the OpenAL source's `AL_MAX_GAIN` to 2.0 only when a boosted gain is written. Record-category and master volume still apply, so muting the game still mutes the jukebox.
- **Pause/resume, rate and range:** accessors expose `SoundEngine.instanceToChannel`, so pause/resume and rate changes operate on the live OpenAL channel rather than rebuilding the sound. Range changes update the sound instance's `range` field; its `getVolume()` fade applies on the next sound tick. The client end-detection packet is a fallback for streams whose duration is unknown; the server normally ends tracks from its own timeline.
- **Pause and screen lifecycle:** `SoundEngineResumeMixin` mirrors vanilla resume for normal sounds but skips `DynamicSoundInstance`s whose pause was requested and applied. This prevents `Gui.setScreen`'s `SoundManager.resume()` from unpausing a paused jukebox when the player closes the interface.
- **Menu pause and resource reload:** while a started local track exists, `ClientAudio` observes `Minecraft.isPaused()` and sends new `PAUSE_FOR_MENU`/`RESUME_FOR_MENU` actions when the singleplayer pause state changes. The server records `pausedForMenu` on the session, so a menu resume never undoes a user pause. `SoundEngineReloadMixin` runs after `SoundEngine.reload` and asks `ClientAudio` to rebuild active streams at their anchored position. `SoundEnginePauseMixin` leaves a use-denied player's local music channels running during vanilla's singleplayer pause-all; the server ignores pause-for-menu from a use-denied listener but still accepts resume to undo an earlier menu pause.
- **Restrictions and personal ignore:** `UploadStore` persists the use/listen-denied UUID sets and the listener-to-uploader ignore map. `ServerMusicManager` checks `canHear` before sending prepare packets, accepting a ready response or keeping a listener in the session, and `dropListener` removes a listener and sends a stop when the restriction changes mid-track. Uploads carry the uploader UUID in `Track.ownerId`; URL tracks have no owner and are never affected by personal ignore. `LibraryS2C` carries the use/listen flags to the client, which closes an open interface on a new use denial and shows the restriction state in the interface.
- **Protocol compatibility:** 1.1.0 adds the two restriction booleans to `LibraryS2C` and adds two jukebox action IDs. All clients and the server must update together; 1.0.0 peers are incompatible.
- **Eject and stale audio:** each `JukeboxStateS2C` is reconciled against local pending audio. A no-disc state, or a state whose playback id differs from the local pending session, stops the stale local stream. Stopping also marks `DynamicSoundInstance` cancelled; `isStopped()` then lets the vanilla sound engine keep stopping it, covering the race where an asynchronous stream load completes shortly after Eject or a track switch.
- **System file dialog:** Minecraft runs the client VM with headless AWT in this environment, so Swing/AWT dialogs fail. The mod calls SDL3's native `SDL_ShowOpenFileDialog` through the LWJGL bindings that Minecraft already loads.

## AI disclosure and support

This mod was developed primarily by AI under the direction of **DreadBreak13983**. The 26.3 API research, implementation, tests, documentation and release preparation were produced by AI; feature decisions and bug reports came from the user.

This is a work-in-progress project. Most features have been tested, but new or edge-case bugs can appear. Maintainer time is limited; support and further updates are not guaranteed. If you redistribute it, keep the MIT license and copyright notice.

## License

MIT. See [LICENSE](LICENSE).

---

## 中文说明

这是一个适用于 **Minecraft 26.3 / Fabric** 的独立音乐唱片模组。不依赖 Galacticraft；安装了 Galacticraft 时可额外识别它的四张 legacy 唱片（Mars、Mimas、Orbit、Space Race）。服务器和所有需要听歌或使用功能的客户端都必须安装本模组和 Fabric API。

**状态：1.1.0 公开发布（2027-01-01）。**

![唱片机音乐界面](docs/screenshot-jukebox.png)

![音乐单标签页](docs/screenshot-playlist.png)

![设置标签页](docs/screenshot-settings.png)

### 功能

- 在原版创造物品栏“工具与实用物品”的原版唱片后面加入一张**自定义唱片**。可用**任意唱片 + 一个金锭**无序合成。
- 配方识别 Fabric 的 `c:music_discs` 惯例标签中的全部唱片（原版 22 张以及声明自己为音乐唱片的模组唱片）、自定义唱片本身，以及安装 Galacticraft 时其四张 legacy 唱片。
- 拿着支持的唱片右键空唱片机：插入唱片并打开**唱片机界面**。右键已有支持唱片的唱片机时，无论手持唱片还是空手，都会再次打开界面，不会弹出或替换唱片。
- **暂停、跳转、倍速、范围/音量修改、切歌和弹出只能在唱片机界面中完成。** 手持支持唱片时右键不再能暂停或弹出。
- **暂停状态在关闭界面后保持。** 关闭任何 Minecraft 界面时原版会恢复所有 OpenAL 通道；本模组会让用户暂停的唱片机通道继续保持暂停。重新打开唱片机仍显示暂停状态，只有点击继续或其他明确的播放操作才会恢复。
- **可点击、可拖动的音乐进度条**：点击任意位置跳转；按住拖动可预览位置，松开后跳转。
- **暂停时跳转会保持暂停**：目标位置立即发给服务端并刷新界面时间/进度条；点击继续后才从新位置播放，进度条随之推进。
- **可配置距离衰减**：唱片机音乐在 1–128 格范围内从满音量线性递减到静音，默认 64 格。客户端自己计算衰减，因此不依赖原版 OpenAL 的默认衰减距离。
- **音量与增强滑杆**：设置标签页提供 0–200%，每 5% 一档。0–100% 调节正常音量；超过 100% 应用真实增益并以“增强”显示。该设置属于唱片机，由服务端校验并同步给所有听众，同时与距离衰减相乘。默认 100%。
- **控制栏**：上一首、播放/暂停/继续、下一首、播放模式、倍速/音调、弹出。
- **数字输入**：可填写播放范围（1–128 格）、倍速/音调（0.5–2.0）和/或目标时间，再点击“应用”。留空的项不会改变；当前范围和倍速以灰色提示显示在输入框中。
- **音乐单标签页**：每次添加的链接或上传曲目都会加入该唱片机的音乐单。点击条目播放，点击 `×` 移除；已在音乐单中的链接/上传不会重复添加。
- **播放模式**：顺序、列表循环、随机、单曲循环。顺序模式播完最后一首停止；列表循环/单曲循环自动回绕；随机模式在有多首曲目时尽量不连续重复同一首。
- **倍速/音调控制**：预设 `0.5×`、`0.75×`、`1.0×`、`1.25×`、`1.5×`、`2.0×`，并支持在 0.5–2.0 之间输入任意数值。速度和音调通过 OpenAL 的播放速率联动，不是独立的移调/变速功能。
- **数字跳转时间**：可输入秒数（如 `30`、`30.5`）或 `mm:ss` / `hh:mm:ss`（如 `01:30`），校验不超过当前曲目时长后跳转到该位置。
- **链接播放**：输入 `http`/`https` 的 OGG Vorbis 直链。服务端把链接发给所有玩家，各客户端独立下载并验证，准备完成后同步起播。
- **上传播放**：点击“上传 OGG”，通过**系统原生文件选择窗口**选择本地 `.ogg` 文件（最大 20 MB）。文件分块上传并保存在服务端世界中，加入音乐单，上传完成后自动播放。
- **服务器音乐库**：上传时可选择公开或私有。公开：所有人可见；私有：上传者和 OP 可见。上传者或 OP 可以删除；删除时会同时删除服务端文件、从相关音乐单移除并停止播放。
- **链接历史**：按玩家保存在客户端，最多 100 条，可手动删除。
- **禁麦**：所有人默认可用；OP 可执行 `/localmusicdiscs mute <玩家>` 和 `/localmusicdiscs unmute <玩家>`。被禁麦的玩家不能上传、添加曲目或开始播放，但仍可听歌，并可在打开的界面中暂停/继续、跳转、改模式/倍速或弹出。
- **禁止使用命令**：OP 可执行 `/localmusicdiscs denyuse <玩家>` 和 `/localmusicdiscs allowuse <玩家>`。被禁止使用的玩家不能打开唱片机界面、插入/替换唱片、弹出唱片、上传或删除音乐，也不能暂停/继续、跳转、改模式/倍速/范围/音量或开始播放。已经打开的界面会被关闭并在聊天栏提示。此限制本身不禁止听歌，听歌限制由 `denylisten` 单独控制。
- **禁止收听命令**：OP 可执行 `/localmusicdiscs denylisten <玩家>` 和 `/localmusicdiscs allowlisten <玩家>`。被禁止收听的玩家不会再收到播放准备/控制包，当前正在播放的本地音乐也会立即停止。解除后只会对下一次播放生效，不支持中途重新加入已播放中的曲目。
- **自己不听某位上传者**：任意玩家可执行 `/localmusicdiscs ignore <玩家>`、`/localmusicdiscs unignore <玩家>` 和 `/localmusicdiscs ignorelist`。忽略关系按上传者 UUID 记录并随世界持久化；只屏蔽该上传者上传的曲目，不影响链接曲目（链接没有上传者），也不影响其他听众。忽略时若正在听该上传者的曲目会立即停止；解除忽略对下一次播放生效。不能忽略自己。服务器音乐库仍通过 tooltip 显示上传者来源。
- **单人 ESC 暂停同步**：打开 ESC 暂停菜单时，客户端 OpenAL 通道和服务端唱片机时间轴会一起暂停，进度条不会再在静音背后继续走；回到唱片机界面时两者一起恢复。被禁止使用的玩家不能通过 ESC 菜单暂停：其本地音乐通道会继续播放，服务端也忽略暂停请求；如果限制是在其已经处于菜单暂停时施加的，会自动恢复播放。
- **资源重载恢复**：切换语言/资源包或重载声音引擎后，所有仍在活动的本地音乐会按保存的位置重建音频流，并保留用户暂停、单人菜单暂停、倍速、范围和音量；重载后服务端状态与进度条仍保持同步。
- 界面语言：简体中文、英语。
- 所有客户端和服务端必须使用**同一构建**。这是 **1.1.0** 公开发布版；1.0.0 及更旧的构建与本版本的音乐库/控制包格式不兼容，请一起替换所有副本。

### 使用

1. 从“工具与实用物品”创造栏取得**自定义唱片**，或用任意唱片 + 金锭无序合成。
2. 放置唱片机，拿着支持的唱片右键它，插入唱片并打开界面。
3. 以后手持唱片或空手右键该唱片机，只会重新打开界面，不会弹出或替换唱片。
4. 控制栏：`<` / `>` 上一首/下一首；播放按钮在播放、暂停、继续和“准备中…”之间显示；模式按钮循环顺序→列表循环→随机→单曲循环；倍速按钮循环六档；**弹出**会停止播放、清空唱片机并把唱片还给你（背包满时掉落到附近）。
   - 打开**设置**标签页，有**音量 / 增强**滑杆、三个数字输入框和“应用”按钮：
     - **音量 / 增强**：拖动范围 0%–200%（每档 5%）；0–100% 为正常音量，超过 100% 为增强；
     - **范围**：1–128 格（默认 64），音量线性递减到该半径边缘为 0；
     - **倍速**：0.5–2.0，同时改变速度和音调；
     - **跳转时间**：秒数或 `mm:ss` / `hh:mm:ss`，跳转当前曲目。
     可任意组合填写（留空的项保持不变），然后点击“应用”。输入框为空时会以灰色提示显示当前范围和倍速。
5. **音乐**标签页：输入链接后点击“添加并播放”，或选择公开/私有后点击“上传 OGG”。左侧是仅自己可见的链接历史，右侧是服务器音乐库；点击条目添加并播放，`×` 删除（服务器上传会先确认）。
6. **音乐单**标签页：显示该唱片机的音乐单，点击行播放，`×` 移除；移除当前曲目会停止播放并保留其他条目。
7. OP 可执行 `/localmusicdiscs mute <玩家>`、`/localmusicdiscs unmute <玩家>`、`/localmusicdiscs denyuse <玩家>`、`/localmusicdiscs allowuse <玩家>`、`/localmusicdiscs denylisten <玩家>`、`/localmusicdiscs allowlisten <玩家>`。
8. 任意玩家可执行 `/localmusicdiscs ignore <玩家>`、`/localmusicdiscs unignore <玩家>`、`/localmusicdiscs ignorelist` 管理自己不听的上传者。
9. 破坏/移除唱片机会停止播放并清理该唱片机的音乐单状态。界面里的“弹出”才是主动取回唱片的方式。

### 权限

| 操作 | 谁可以 |
| --- | --- |
| 使用链接/上传/点歌/听歌 | 默认所有玩家 |
| 打开界面并使用暂停/跳转/模式/倍速/音量/弹出 | 能接触到唱片机的玩家；禁麦只阻止开始新曲目和上传 |
| 添加曲目、开始播放、上传 | 未被禁麦的玩家；上传项必须对其可见 |
| 使用或控制唱片机、插入/弹出唱片、上传或删除 | 未被禁止使用的玩家 |
| 禁麦/解禁 | OP（`COMMANDS_GAMEMASTER` 权限） |
| 禁止/允许某玩家使用自定义唱片或收听自定义音乐 | OP（`COMMANDS_GAMEMASTER` 权限） |
| 忽略/取消忽略上传者、查看忽略列表 | 任意玩家（只影响自己的收听） |
| 选择公开或私有 | 上传者（上传时） |
| 在音乐库看到公开项 | 所有玩家 |
| 在音乐库看到私有项 | 上传者和 OP |
| 删除服务器上传 | 上传者或 OP（OP 可删除任何人的上传） |
| 删除链接历史记录 | 本地玩家（只删自己的客户端记录） |

- “禁麦”只禁止上传、添加曲目和开始播放，不禁止听歌，也不禁止使用已打开界面的暂停/跳转/模式/倍速/音量和弹出。
- “禁止使用（denyuse）”禁止该玩家使用任何唱片机功能：打开界面、插入空唱片机、弹出、暂停/继续、跳转、控制栏、设置、上传和删除。已经打开界面时会被关闭并收到提示。它本身不禁止听歌（另有 `denylisten`）。被禁止使用者在单人 ESC 菜单中也不能暂停，其本地音乐通道继续播放。
- “禁止收听（denylisten）”使该玩家不再收到任何曲目的播放准备/控制，并立即退出当前播放会话。若未被禁止使用，他们仍可正常操作唱片机。解除禁止后不会中途加入当前曲目，只对下一次播放生效。
- “忽略上传者”只影响该玩家自己收听该上传者 UUID 名下的上传曲目，不删除唱片机音乐单条目，不影响其他听众，也不影响没有上传者的链接曲目。忽略时若正在播放该上传者的上传曲目会立即停止；解除忽略对下一次播放生效。
- “私有”只控制音乐库和界面显示；该曲正在播放时，同一维度内其他玩家仍会从唱片机位置听到它。
- OP 可在服务器音乐库看到所有人的公开/私有上传，并可删除任何条目。
- 唱片机界面由所有能打开它的玩家共同控制（没有单人锁）；1.1.0 没有把弹出/暂停限制为插入者本人。

### 限制

- 只支持 Ogg Vorbis；MP3、WAV、FLAC、Ogg Opus、WebM 等均不支持。
- 上传最大 20 MB；链接下载最大 50 MB。
- 不支持 YouTube、Bilibili 等页面链接或流媒体清单，不包含任何解析/提取器；必须是可直接获取的 OGG 音频文件链接。
- 每个客户端都要能访问该 URL；仅房主能访问或屏蔽其他客户端的链接会导致部分玩家加载失败。服务端不会代替客户端下载 URL。
- **倍速与音调联动**：OpenAL 只有一个播放速率因子，无法在不变调的情况下变速；1.1.0 未实现独立移调/时间拉伸。
- 范围和倍速的有效范围分别为 `1–128` 格和 `0.5–2.0`。距离衰减为线性：`增益 = clamp(1 - 距离 / 范围, 0, 1)`。默认范围 64 格，与原版唱片机半径一致。范围 128 时，64 格处增益约 0.5，128 格处为 0；超出范围后仍会在后台静音播放，调大范围即可恢复，无需重新开始曲目。
- 跳转进度会从头解码 OGG 并丢弃目标位置前的采样，因此长曲跳转后可能需要短暂等待才出声。
- **音乐单、播放模式、倍速、音量和播放范围保存在服务端运行内存中，服务器重启后不保留**；重启后唱片仍在唱片机里，但音乐单为空，模式回到顺序、倍速回到 `1.0×`、音量回到 100%、范围回到 64 格。上传文件、上传元数据、禁麦名单、禁止使用/禁止收听名单以及个人忽略列表会持久化。
- **音量 / 增强**属于单台唱片机并由所有听众共享，范围 0%–200%、每档 5%。0–100% 缩放正常音量；超过 100% 会提高 OpenAL 声源的最大增益，在唱片机旁最多达到 2×。实际增益仍会乘以距离衰减、游戏的“唱片机/录音”分类音量和主音量，因此游戏静音时不会发声。音量过高或增强的曲目可能削波/失真，可按需降低游戏或唱片机音量。
- 合成标签使用 Fabric 的 `c:music_discs`：模组唱片只有声明加入该标签才能合成；不在该标签且不在 Galacticraft 四张 legacy 列表中的其他模组唱片不会被匹配。
- 模组不内置任何音乐；开发测试用的 OGG 不会随发布包分发。
- 与 Mojang/Microsoft、Galacticraft、Boobcat 无官方关联。对 Galacticraft 的支持仅引用其既有物品 ID，不包含其代码或资源。

### 数据位置

- 服务端（世界里）：`<世界>/localmusicdiscs/uploads/<uuid>.ogg`、`uploads.json`、`muted.json`、`use_denied.json`、`listen_denied.json`、`ignored_uploaders.json`。
- 客户端：`config/localmusicdiscs/url_history.json`。
- 上传文件、禁麦名单、禁止使用/禁止收听名单和个人忽略列表持久化；每个唱片机的音乐单/模式/倍速/范围只在当前服务器会话内存中保留。
- 已下载/准备好的 OGG 在客户端内存中缓存（最多 6 首、100 MB），不写入磁盘。

### 验证

1.1.0 在隔离的 Fabric Loom 开发实例中验证（使用生成的测试世界副本，没有改动正常游戏实例和正常存档）。测试使用真实 mod jar、真实客户端/服务器网络、真实界面控件和真实 OpenAL 声音引擎；测试自动化通过 `Screen.mouseClicked`/`mouseDragged`/`mouseReleased` 发送鼠标事件。同一构建分别运行了完整的 1.0.0 回归流程和扩展的 1.1.0 限制/暂停流程，两者都以 `MUSICDISCSTEST PASS` 结束。

最终隔离运行已验证：

- 单人 ESC 暂停同时冻结服务端时间轴和实时客户端音频，暂停菜单打开期间位置不变；回到唱片机界面后音频恢复、位置继续推进。
- ESC 暂停期间进行资源重载后，本地流会在保存位置重建并保持 `AL_PAUSED`，服务端保持暂停，等待期间位置不动；回到游戏后播放恢复并重新打开界面。
- `denyuse` 会关闭已打开界面、保留当前可听状态，并阻止界面重开、弹出、暂停/切换以及直接伪造的 `PAUSE_FOR_MENU` 操作。被禁止使用时打开单人 ESC 菜单不会暂停服务端时间轴或实时音频。
- 手持自定义唱片对着空唱片机时，`denyuse` 阻止插入；`allowuse` 允许插入并重新打开界面。
- `denylisten` 立即停止当前客户端音频，之后的“添加并播放”请求不会产生客户端音频或待播放会话；`allowlisten` 让下一次播放正常开始。
- 通过可被命令解析的第二个玩家档案执行 `ignore <玩家>` / `unignore <玩家>`。被忽略 UUID 上传的曲目不会对该听众开始播放；取消忽略后同一上传正常开始播放；忽略自己被拒绝；忽略关系已在持久化存储中确认。
- 持自定义唱片右键空唱片机：插入唱片、打开界面。
- URL 下载、OGG 验证和时长解析（105,461 ms 测试曲）。
- 点击进度条 35% 位置跳转。
- 拖动进度条从 20% 到 60%，松开后跳转。
- 跳转会创建新的客户端音频流，客户端音频实例启动。
- 暂停同时冻结服务端时间轴和 OpenAL 通道（`pauseApplied=true`），暂停期间位置不动。
- 暂停时关闭唱片机界面、等待后重新打开：服务端仍为暂停，OpenAL 声源状态保持 `AL_PAUSED`（4115），不会仅因退出界面而恢复播放。
- 暂停期间点击进度条到 50%：服务端位置和界面时间/进度条移动到 50%，服务端保持暂停，重建后的客户端 OpenAL 流也保持暂停；点击继续后才从新位置播放。
- 继续后位置重新推进、通道恢复。
- 1.25× 倍速到达服务端状态和客户端音频实例。
- 数字“应用”：在界面中输入范围 `128`、倍速 `1.10`、跳转时间 `00:30`，服务端状态变为 `range=128`、`rate=1.1`、位置约 31 秒，客户端音频实例同步更新。
- 音量滑杆：点击到 150% 后，服务端状态和客户端待播放状态都变为 150。距离 128 格范围、监听者距唱片机约 2.3 格时，基础音量计算为 0.982，增强倍率 1.500，实时 OpenAL 通道读回增益 1.473，最大增益提高到 2.000。
- 滑杆降到 50% 后，两端状态都变为 50，实时 OpenAL 增益降到 0.491、增强倍率回到 1.000；原有距离衰减在 0/64/128/192 格的数值保持不变。
- 距离衰减：范围 128 时，客户端声音计算音量在 0 格为 1.000、64 格为 0.500、128 格为 0.000、192 格为 0.000。
- 播放模式从顺序切换到列表循环。
- 第二首短曲播完后在列表循环模式下自动回到第一首。
- 音乐单标签页显示两条曲目并可切换标签页。
- 通过 `ClientUploader.startFile` 上传 22,768 字节 OGG：保存、加入音乐单（第三条）并开始播放。
- 空手右键已占用唱片机：重新打开界面，唱片不被弹出。
- 持自定义唱片右键已占用唱片机：重新打开界面，不消耗、不替换唱片。
- 弹出：关闭界面、停止播放、清空唱片机并把唱片返还给玩家。
- 弹出后不会留下过期的客户端待播放记录，之前的 OpenAL 声音实例也不再活动。客户端会按服务端权威状态对账：只要唱片机没有唱片，或当前播放 ID 与本地会话不同，就停止残留本地音频。
- 配方加载与合成匹配：全部 22 张原版唱片和自定义唱片，分别与一个金锭无序合成，共 23 种变体（测试实例未安装 Galacticraft，四张可选 legacy 唱片被跳过）。配方标签基于 `#c:music_discs`。
- 测试机耳机设备（Realtek）OpenAL 初始化成功，声音引擎启动。
- 最终日志以 `MUSICDISCSTEST PASS` 结束，无模组相关异常。

最终自动运行**未覆盖**、公开发布前值得手动确认的内容：

- 独立服务器 + 两个同时在线客户端对范围/倍速/跳转数字控制的同步（服务端状态/控制代码按多客户端设计；较早的开发构建做过双客户端链接/上传测试，但最终控制在自动化中只跑了单客户端）。
- 安装 Galacticraft 后四张 legacy 唱片的实际配方匹配。
- 操作系统原生文件选择窗口本身（最终测试直接调用与选择器相同的上传入口；选择器在较早开发构建中已测试，本轮未改动）。
- 每种模式的自动切换（只实测列表循环自动切歌；顺序、随机、单曲循环的停止/选曲逻辑已编译和代码审查）。

### 构建

使用 Java 25、Gradle 9.9.2 和 Fabric Loom `1.20.0-alpha.31`：

```text
JAVA_HOME=<JDK 25> gradle build
```

输出：`build/libs/localmusicdiscs-1.1.0.jar`。

源码树不包含隔离测试世界、测试音频、Gradle 缓存或构建输出。

### 实现说明

- 服务端权威：每台唱片机的音乐单、模式、倍速、范围、音量、当前索引、状态和基于 `nanoTime` 的时间轴都在服务端。服务端校验所有操作，按查看者生成 `JukeboxStateS2C`（私有曲名按查看者隐藏），并向客户端发送准备/开始/停止以及暂停/继续/跳转/倍速/范围/音量控制包。客户端在两次状态广播之间本地推进进度条。范围/倍速/跳转数字输入和音量在服务端再次校验。
- 右键拦截：服务端 `UseBlockCallback` 在占用的受支持唱片机上先于原版弹出/替换逻辑打开界面；弹出是界面内的单独服务端操作。客户端不预测唱片机的原版弹出/替换，而由服务端决定；普通原版唱片机的交互仍由服务端原版逻辑处理。
- 音频：客户端为每次播放/跳转注册内存 OGG 流，通过 `SoundBufferLibrary.getStream` mixin 提供给原版；`JOrbisAudioStream` 解码，原版 `SoundEngine`/OpenAL 处理流式播放、唱片分类音量和声源位置。`SeekableOggAudioStream` 丢弃目标位置前的采样实现跳转；每次跳转注册新流标识。
- 距离衰减：`DynamicSoundInstance.getVolume()` 在每次声音引擎音量更新时，根据声音管理器监听者位置计算 `clamp(1 - 距离 / 范围, 0, 1)`。实例使用 `Attenuation.NONE` 和音量 1.0，避免 OpenAL 再次衰减，使配置半径成为唯一衰减边界。原版 tickable sound 的音量更新会把这个值每 tick 写入正在播放的通道，因此改范围无需重建流。
- 音量和增强：滑杆发送 0–200%，服务端夹取后广播，起播/控制包也携带当前值。`DynamicSoundInstance` 把 0–100% 应用于正常音量。超过 100% 时，`SoundEngineVolumeMixin` 只允许本模组的动态本地音乐实例绕过原版 1.0 钳制，`ChannelVolumeMixin` 只在写入增强增益时把 OpenAL 声源的 `AL_MAX_GAIN` 提高到 2.0。唱片分类音量和主音量仍然参与计算，所以游戏静音时唱片机仍然无声。
- 暂停/继续、倍速和范围：访问器暴露 `SoundEngine.instanceToChannel`，直接操作正在播放的 OpenAL 通道，不重建声音；改范围会更新声音实例的 `range` 字段，由其 `getVolume()` 在下一个声音 tick 生效。客户端曲终包只是未知时长时的兜底，正常情况下服务端按自己的时间轴结束曲目。
- 暂停与界面生命周期：`SoundEngineResumeMixin` 对普通声音保留原版恢复行为，但跳过已请求并应用暂停的 `DynamicSoundInstance`，防止关闭界面时 `Gui.setScreen` 的 `SoundManager.resume()` 把暂停的唱片机恢复播放。
- 菜单暂停与资源重载：存在已开始的本地曲目时，`ClientAudio` 观察 `Minecraft.isPaused()` 的变化，在单人暂停状态切换时发送新的 `PAUSE_FOR_MENU`/`RESUME_FOR_MENU` 操作。服务端在会话上记录 `pausedForMenu`，因此菜单恢复不会误恢复用户的主动暂停。`SoundEngineReloadMixin` 在 `SoundEngine.reload` 之后运行，让 `ClientAudio` 按锚点位置重建活动音频流。`SoundEnginePauseMixin` 在原版单人“暂停全部声音”时让被禁止使用者的本地音乐通道继续运行；服务端忽略被禁止使用者的菜单暂停请求，但仍接受继续请求以撤销之前已授予的菜单暂停。
- 限制与个人忽略：`UploadStore` 持久化禁止使用/禁止收听 UUID 集合以及“听众→上传者”忽略映射。`ServerMusicManager` 在发送准备包、接受 ready 响应和保留会话成员前检查 `canHear`；限制中途生效时 `dropListener` 移除听众并发送停止。上传曲目通过 `Track.ownerId` 记录上传者 UUID；链接曲目没有上传者，从不受个人忽略影响。`LibraryS2C` 把禁止使用/收听标志发给客户端，客户端在新增禁止使用时关闭已打开界面，并在界面中显示限制状态。
- 协议兼容：1.1.0 在 `LibraryS2C` 中新增两个限制布尔值，并新增两个唱片机操作 ID。所有客户端和服务端必须一起更新；1.0.0 对端不兼容。
- 弹出与残留音频：每个 `JukeboxStateS2C` 都会与客户端待播放会话对账。收到无唱片状态，或状态里的播放 ID 与本地待播放会话不一致时，立即停止过期的本地音频。停止时还会把 `DynamicSoundInstance` 标为已取消，使 `isStopped()` 驱动原版声音引擎持续确保其停止，覆盖异步流加载在 Eject 或切歌后才完成并重新起播的竞态。
- 系统文件选择：Minecraft 客户端在此环境使用 headless AWT，Swing/AWT 对话框不可用，因此模组通过 Minecraft 已加载的 LWJGL SDL3 绑定调用 `SDL_ShowOpenFileDialog`。

本项目主要由 AI 在 DreadBreak13983 的指导下开发（26.3 API 适配、代码修改、测试、文档与发布准备由 AI 完成；需求决定和问题反馈来自用户）。这是进行中的项目，不能保证完全无 bug；维护和支持能力有限。

许可证：MIT（见 [LICENSE](LICENSE)）。再分发时请保留版权与许可声明。
