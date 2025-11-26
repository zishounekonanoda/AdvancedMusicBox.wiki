# Installation
To install AdvancedMusicBox, begin by downloading NoteBlockAPI from the following link:
https://www.spigotmc.org/resources/noteblockapi.19287/

Place the NoteBlockAPI jar into the server’s plugins directory. Then add AdvancedMusicBox.jar to the same directory. Upon the first server launch, the plugin will automatically generate config.yml and a songs folder containing sample tracks.

If your songs exceed two octaves—most included samples do—you must also install the NoteblockAPI resource pack (instruments.zip or instruments.mcpack), available here:
https://github.com/koca2000/NoteBlockAPI

After installing the resource pack, enable extended octave mode by setting:
enable10octave: true
in config.yml, and ensure that all players apply the resource pack.

# Configuration
AdvancedMusicBox provides a bilingual configuration file that allows fine control over playback behavior and interface options.

Important settings include:
- lang — server‑wide language mode (en/ja)
- speakerRadius — playback range for speaker blocks
- jukeboxRadius — playback range for jukeboxes
- autoDestroy — stops playback when no listeners remain
- hearPermissionsCheck — requires players to hold musicbox.hear to hear music
- enable10octave — enables extended octave playback
- bossbar.* — configuration for bossbar progress displays
- economy.* — pricing and shop system settings
- bStats — anonymous metrics toggle
- printNewInstrument — developer debug logging

Extended octave mode is essential for songs that exceed Minecraft’s native range. Without it, high or low notes may be forced into the vanilla limits, altering how songs sound.

# Commands & Permissions
Players can access:
- /musicbox — opens the main music control GUI
- /musicbox give — opens the disc selection interface

Administrators have additional commands:
- /musicbox shop — purchase discs using configured prices
- /musicbox playlist — create and review playlists
- /musicbox play — play a specific song via command
- /musicbox reload — reload configuration files
- /musicbox silent — silence all music except your own
- /musicbox shutup — mute music played by other players
- /musicbox give_single — obtain a specific disc
- /musicbox give — obtain discs through the main selector

Permissions:
- musicbox.speaker — allows use of speaker mode
- musicbox.hear — required when permission checks are enabled
- musicbox.give — allows use of /musicbox give
- musicbox.shop — allows purchasing from the shop
- musicbox.give_single — obtain a single disc
- musicbox.use — general usage permission
- musicbox.admin — full administrative control
- musicbox.* — grants all permissions

# Features & Usage
AdvancedMusicBox enables players to collect custom NBT music discs and insert them into a jukebox, broadcasting songs to nearby players. When a chest is placed beside a jukebox, its contents automatically function as a playlist. If a sign is placed next to the jukebox, right‑clicking it during playback opens a control interface that allows switching tracks or seeking to a specific time. A button attached to the jukebox can be used to advance to the next track quickly.

These systems are designed to integrate naturally into ordinary gameplay, requiring no special technical skills.

# Troubleshooting
- High or low notes sound incorrect  
  This is expected when extended octaves are not active. Vanilla Minecraft supports only two octaves, and notes outside this range are automatically shifted. Install the NoteblockAPI resource pack and ensure enable10octave is enabled.

- Music cannot be heard  
  This often occurs when enable10octave is enabled but the resource pack has not been applied. Install the NoteblockAPI resource pack on the server and require players to use it.

- Version compatibility  
  Confirmed working on Spigot/Paper 1.21 through 1.21.10.
