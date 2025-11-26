## Features
- Play .nbs songs with GUI.
- /musicbox → play/stop menu.
- /musicbox give → disc selection.
- Insert discs into jukebox for area playback.
- Chests → playlist, signs → remote, buttons → track skip.
- EN/JA language toggle.
- Sample songs (J-POP, Vocaloid, Undertale, Splatoon) — personal use only.

## Requirements
- Spigot/Paper 1.21–1.21.10 (tested 1.21, 1.21.10)
- NoteBlockAPI (required): https://www.spigotmc.org/resources/noteblockapi.19287/

## Octave Notes
Vanilla supports ~2 octaves.  
For >2 octaves:
1. Install resource pack: https://github.com/koca2000/NoteBlockAPI
2. enable10octave: true
3. Players must use the pack.

# Installation
## Steps
1. Install NoteBlockAPI: https://www.spigotmc.org/resources/noteblockapi.19287/
2. Place AdvancedMusicBox.jar in plugins/.
3. Start server to generate config.yml and songs/.
4. (Optional) For >2 octaves: install resource pack + enable10octave.

# Configuration
## Keys
- lang (server-wide)
- speakerRadius
- jukeboxRadius
- autoDestroy
- hearPermissionsCheck (needs musicbox.hear)
- enable10octave
- bossbar.*
- economy.*
- bStats
- printNewInstrument

## Extended Octave
Most samples exceed 2 octaves. Requires:
- Resource pack: https://github.com/koca2000/NoteBlockAPI
- enable10octave: true

# Commands & Permissions
## Player
- /musicbox — GUI
- /musicbox give — discs

## Admin
- /musicbox shop
- /musicbox playlist
- /musicbox play
- /musicbox reload
- /musicbox silent
- /musicbox shutup
- /musicbox give_single

## Permissions
- musicbox.speaker
- musicbox.hear
- musicbox.*

# Features & Usage
- Custom discs → jukebox playback.
- Chest = playlist.
- Sign = remote GUI.
- Button = track skip.
- All players in radius hear music.
- Sample songs included (personal use only).

# Troubleshooting
- Wrong notes: install resource pack + enable10octave.
- No audio: check permissions/radius.
- Language not changing: server-wide.
- Version issues: tested 1.21 & 1.21.10.
