# Privacy & security

These skills act in **your own browser, signed in to your own accounts**. This page lists what they read, what they change, and where your data goes, so you can decide whether you're comfortable using them.

## Summary

| | Apple Music skill | Spotify skill |
|---|---|---|
| Runs in | Your browser, on music.apple.com | Your browser, on open.spotify.com |
| Uses your login session | **Yes. It reuses the Apple Music web player's own tokens (see below)** | Yes, through the normal Spotify website only. It never reads tokens |
| Reads | Song search results, your list of library playlists, the tracks in the playlist you're adding to, Apple Music radio station tracks | Song search results, the tracks in the playlist you're adding to |
| Changes | Creates playlists and adds songs to them | Creates playlists, adds songs, and removes a duplicate it added by mistake |
| Sends data to | Apple only | Spotify only |
| Passwords / 2FA codes | Never typed by Claude. You sign in yourself | Never typed by Claude. You sign in yourself |

Both skills also read **YouTube** pages (the Mix panel's video titles) and, for the Apple Music skill, **public Spotify playlist embed pages**. Neither needs a login for these.

## What the AI sees

While a skill runs, Claude (the AI model) sees what it needs to do the job: song titles, artist names, playlist names, search results, and sometimes page text or screenshots that can include **your account's display name**. This is part of your conversation with Claude and is handled under your Claude account's data settings, the same as anything else you share in a chat.

## Apple Music skill: how it uses your session

To search the catalog and add songs quickly, the Apple Music skill runs JavaScript **inside the music.apple.com page** and calls Apple's API (`amp-api.music.apple.com`) with the web player's own credentials:

- the **developer token** the Apple Music website itself uses, and
- your **Music User Token**, which the website creates after you sign in.

The skill:
- sends these tokens **only to Apple's own API**, from inside Apple's own page,
- never prints, saves, copies or sends them anywhere else,
- never asks for or sees your Apple ID password.

**Please be aware:**
- This isn't how Apple intends third parties to use its web player. It may not be allowed under Apple's terms, and the radio-station endpoint it uses is undocumented.
- Claude's safety checks may refuse this kind of token use, so the skill can sometimes stop partway.
- If Apple changes its website, this part can break.

If you'd rather avoid this, use only the Spotify skill, or ask Claude to add songs through the Apple Music website's normal **Add to Playlist** buttons instead.

## Spotify skill

The Spotify skill uses only Spotify's normal interface: the playlist's "Search for songs or episodes" box, its **Add** buttons, and its menus. It never reads, copies or reuses your Spotify access token, and it never calls Spotify's API directly.

**Note:** playlists made with **Create → Playlist** on Spotify are **public** by default. Make a playlist private in Spotify if you don't want others to see it.

## What the skills never do

- Type your passwords, verification codes or payment details
- Send your data to any server other than YouTube, Spotify or Apple (there is no backend)
- Save your tokens, cookies or listening history anywhere
- Delete your playlists or songs. The only removal is a duplicate the Spotify skill itself just added

## Tips

- Use the Claude desktop app's built-in browser, so you can watch every step.
- Sign out of music.apple.com and open.spotify.com in that browser when you're done if you share the computer.
- Don't paste private playlist links into bug reports.

## Reporting a problem

Found a privacy or security issue? Please [open an issue](https://github.com/manavtiwari1/claude-music-skills/issues/new/choose) and leave out any personal details or links, or contact [@manavtiwari1](https://github.com/manavtiwari1) on GitHub.
