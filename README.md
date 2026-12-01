# 🎵 Claude Apple Music Skill

**YouTube Mixes + Spotify playlists → Apple Music, automatically.**

A [Claude](https://claude.ai) skill that moves songs from **YouTube** and **Spotify** into an **Apple Music** playlist.

Send Claude a YouTube Mix link, a single YouTube video, a public Spotify playlist or an Apple Music radio station, and name a playlist. Claude reads the track list, finds each song on Apple Music, skips the ones already in your playlist, adds the rest, and then lists anything Apple Music doesn't have.

## What it does

- **Reads track lists** from:
  - YouTube Mixes (`list=RD…`), including artist Mixes (`list=RDEM…`)
  - single YouTube videos
  - public Spotify playlists (through the embed page, with no login needed)
  - Apple Music radio stations (takes the station's next ~30 songs, and more on request)
- **Picks the right version**: the original film soundtrack or the original single, not remixes, lofi, slowed or sped-up versions, karaoke, or covers.
- **Skips duplicates** that are already in your playlist or repeated within the source.
- **Adds everything in one go** through Apple Music on the web, then re-reads the playlist to confirm every song landed.
- **Reports clearly**: what was added, what was skipped, and what isn't on Apple Music, with alternative versions where they exist.

## Requirements

- Claude with a **browser** it can control (the Claude desktop app's built-in browser, or Claude in Chrome).
- An **Apple Music subscription**. You sign in at music.apple.com yourself; Claude never types your password.

## Install

The skill lives in the [`apple-music-playlist-import/`](apple-music-playlist-import/) folder.

1. Download this repo (**Code → Download ZIP**) or clone it:
   ```bash
   git clone https://github.com/manavtiwari1/claude-apple-music-skill.git
   ```
2. Zip the `apple-music-playlist-import` folder and add it to Claude as a custom skill. You can also copy the folder into your Claude Code skills directory (`~/.claude/skills/`).
3. Start a chat and send a link, for example:

   > Add this to my "Road Trip" playlist: https://youtube.com/playlist?list=RD…

## Notes

- If YouTube shows a "verify you're not a robot" page, Claude will ask you to complete it yourself. The skill never bypasses CAPTCHAs.
- It uses Apple Music's own web player session (MusicKit) in your browser. Nothing is sent anywhere else.
- Some songs (especially independent Pakistani and Punjabi releases) may not be on Apple Music in your country. The skill tells you which ones are missing.

## Repo layout

```
claude-apple-music-skill/
├── README.md
└── apple-music-playlist-import/
    └── SKILL.md      ← the skill itself
```

## Author

Made by [Manav Tiwari](https://github.com/manavtiwari1).
