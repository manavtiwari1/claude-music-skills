# 🎵 Claude Music Skills

**Move songs between YouTube, Spotify and Apple Music, automatically.**

Two [Claude](https://claude.ai) skills that fill a playlist for you. Send Claude a link, name a playlist, and it reads the track list, finds each song, skips the ones you already have, adds the rest, and lists anything it couldn't find.

| Skill | From | To | Good for |
|---|---|---|---|
| [`apple-music-playlist-import`](apple-music-playlist-import/) | YouTube Mixes & videos, Spotify playlists, Apple Music radio stations | Apple Music | iPhone / Apple Music users |
| [`youtube-to-spotify`](youtube-to-spotify/) | YouTube Mixes & videos, or a list of song names | Spotify | Android / Spotify users |

## What they do

- **Read track lists** from:
  - YouTube Mixes (`list=RD…`), including artist Mixes (`list=RDEM…`)
  - single YouTube videos
  - public Spotify playlists (through the embed page, with no login needed) *(Apple Music skill)*
  - Apple Music radio stations, taking the station's next ~30 songs and more on request *(Apple Music skill)*
- **Pick the right version**: the original film soundtrack or the original single, not remixes, lofi, slowed or sped-up versions, karaoke, or covers.
- **Skip duplicates** that are already in your playlist or repeated within the source.
- **Check their work** by re-reading the playlist to confirm every song landed.
- **Report clearly**: what was added, what was skipped, and what isn't on the service, with alternative versions where they exist.

## Requirements

- Claude with a **browser** it can control (the Claude desktop app's built-in browser, or Claude in Chrome).
- An account on the service you're adding to. You sign in yourself; Claude never types your password.
  - **Apple Music:** a subscription, signed in at music.apple.com.
  - **Spotify:** signed in at open.spotify.com.

## Install

1. Download this repo (**Code → Download ZIP**) or clone it:
   ```bash
   git clone https://github.com/manavtiwari1/claude-music-skills.git
   ```
2. Zip the skill folder you want (`apple-music-playlist-import` or `youtube-to-spotify`) and add it to Claude as a custom skill. You can also copy the folder into your Claude Code skills directory (`~/.claude/skills/`).
3. Start a chat and send a link, for example:

   > Add this to my "Road Trip" playlist on Spotify: https://youtube.com/playlist?list=RD…

## How they work

- **Apple Music:** uses the Apple Music web player's own session (MusicKit) in your browser to search the catalog and add songs.
- **Spotify:** uses the Spotify web player like a person would: the playlist's "Search for songs or episodes" box and its **Add** buttons.
- **No backend and no API keys.** Everything runs in your own browser, and nothing is sent anywhere else.

## Notes

- If YouTube shows a "verify you're not a robot" page, Claude will ask you to complete it yourself. The skills never bypass CAPTCHAs.
- Spotify adds duplicate songs without warning, so the Spotify skill always checks the playlist first.
- Some songs (especially independent Pakistani and Punjabi releases) may not be on every service in every country. The skills tell you which ones are missing.
- Both skills rely on how the Apple Music and Spotify web players work today. If those sites change, the skills may need an update.

## Repo layout

```
claude-music-skills/
├── README.md
├── apple-music-playlist-import/
│   └── SKILL.md      ← YouTube / Spotify / stations → Apple Music
└── youtube-to-spotify/
    └── SKILL.md      ← YouTube → Spotify
```

## Author

Made by [Manav Tiwari](https://github.com/manavtiwari1).
