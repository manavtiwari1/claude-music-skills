# 🎵 Playlist Porter

**Move songs between YouTube, Spotify and Apple Music, automatically.**

![Demo: a YouTube Mix link turns into an Apple Music or Spotify playlist](assets/demo.gif)

**Playlist Porter** is a pair of [Claude](https://claude.ai) skills that fill a playlist for you. Send Claude a link, name a playlist, and it reads the track list, finds each song, skips the ones you already have, adds the rest, and lists anything it couldn't find.

| Skill | From | To | Good for |
|---|---|---|---|
| [`apple-music-playlist-import`](skills/apple-music-playlist-import/) | YouTube Mixes & videos, Spotify playlists, Apple Music radio stations | Apple Music | iPhone / Apple Music users |
| [`youtube-to-spotify`](skills/youtube-to-spotify/) | YouTube Mixes & videos, or a list of song names | Spotify | Android / Spotify users |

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

### Claude Code (one command)

This repo is also a Claude Code plugin marketplace. Inside a Claude Code session:

```
/plugin install playlist-porter --marketplace manavtiwari1/claude-music-skills
```

Or from your shell:

```bash
claude plugin marketplace add manavtiwari1/claude-music-skills
claude plugin install playlist-porter@manav-music-skills
```

The skills then show up as `/playlist-porter:apple-music-playlist-import` and `/playlist-porter:youtube-to-spotify`. Get updates with `claude plugin update playlist-porter@manav-music-skills`.

### Claude app (claude.ai / desktop)

1. Download this repo (**Code → Download ZIP**) or clone it:
   ```bash
   git clone https://github.com/manavtiwari1/claude-music-skills.git
   ```
2. Zip the skill folder you want from `skills/` (`apple-music-playlist-import` or `youtube-to-spotify`) and add it to Claude as a custom skill.

### Then just ask

> Add this to my "Road Trip" playlist on Spotify: `https://youtube.com/playlist?list=RD…`

## How they work

- **Apple Music:** uses the Apple Music web player's own session (MusicKit) in your browser to search the catalog and add songs.
- **Spotify:** uses the Spotify web player like a person would: the playlist's "Search for songs or episodes" box and its **Add** buttons.
- **No backend and no API keys of your own.** Everything runs in your own browser and talks only to YouTube, Spotify and Apple.

## 🔒 Privacy

The skills act in **your own signed-in browser**. In short:

- **Claude never types your passwords or verification codes.** You sign in yourself.
- **Apple Music skill:** reuses the Apple Music website's own login session (its developer token and your Music User Token) inside music.apple.com to search and add songs. The tokens go only to Apple and are never printed or saved, but Apple may not intend its web player to be used this way.
- **Spotify skill:** uses only Spotify's normal buttons and never reads your tokens. New Spotify playlists are **public** by default.
- **Claude sees** song titles, playlist names, and sometimes your account's display name while it works, as part of your chat.
- **Nothing is sent** to any other server, and nothing is deleted except a duplicate the Spotify skill itself just added.

Full details: **[Privacy policy](https://github.com/manavtiwari1/claude-music-skills/blob/main/PRIVACY.md)**

## Notes

- If YouTube shows a "verify you're not a robot" page, Claude will ask you to complete it yourself. The skills never bypass CAPTCHAs.
- Spotify adds duplicate songs without warning, so the Spotify skill always checks the playlist first.
- Some songs (especially independent Pakistani and Punjabi releases) may not be on every service in every country. The skills tell you which ones are missing.
- Both skills rely on how the Apple Music and Spotify web players work today. If those sites change, the skills may need an update.

## Repo layout

```
claude-music-skills/
├── .claude-plugin/
│   ├── plugin.json         ← plugin manifest (Playlist Porter)
│   └── marketplace.json    ← lets Claude Code install it by name
├── skills/
│   ├── apple-music-playlist-import/
│   │   └── SKILL.md        ← YouTube / Spotify / stations → Apple Music
│   └── youtube-to-spotify/
│       └── SKILL.md        ← YouTube → Spotify
├── LICENSE
├── PRIVACY.md              ← what the skills access and where data goes
└── README.md
```

## Feedback & contributing

- If these skills saved you some clicks, please **⭐ star the repo**. It helps other people find it.
- Found a song that went wrong, or a step that broke? [Open a bug report](https://github.com/manavtiwari1/claude-music-skills/issues/new?template=bug_report.md).
- Want a new source or direction, like Spotify → Apple Music or YouTube Music? [Suggest it](https://github.com/manavtiwari1/claude-music-skills/issues/new?template=feature_request.md).
- Pull requests are welcome.

## License

[MIT](LICENSE) © Manav Tiwari

## Author

Made by [Manav Tiwari](https://github.com/manavtiwari1).
