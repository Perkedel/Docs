# Jukebox Karaoke

A built in module for Van Elektronische Ultimate Touchscreen Arcade box

## Rough

- This is a feature for Touchscreen Arcade
- It is always on. Daemon runs or connect to
  - Locally. Other machine connects to here
  - Server. A dedicated Jukebox machine, where Arcade machines can connect to and act as remote
- Hard Queue media files.
  - Auto select queue can be overidden with explicit request
  - a Request costs 1 defined credit.
  - You can Request
    - Music
      - Karaoke? A sing rhythm game. Sing the lyric like advanced karaoke game
      - Listen? Listen and enjoy music only
    - Video / Film
  - cannot cancel queue.
    - If advanced credit system used, cancel queue and refund will be available.
- When Jukebox Karaoke is enabled, it will replace all other built-in musics in any games.
- You can anytime open up Jukebox Karaoke in bottom drawer during game.
- If no request, Jukebox will go back choosing media automatically.
- If the selected Queue is Video, Jukebox Karaoke will open video screen automatically when no game being played
  - Or if monitor set to external, it will play on that monitor. Server or local.
- Supports many installable format frameworks
  - e.g. if you wish to have niche format, you can build the library and load it to it so you can queue those niche format songs.
  - Included formats built-in e.g.
    - MIDI using SF2 or an emulator
    - MP3
    - OGG
    - FLAC
    - Opus
    - Trackers XM, MOD, S3M, IT, etc.
    - WEBM
    - MP4
    - MKV whatever etc.
    - MPV powered
- Includes only licensed songs, all ToobSafe
  - You can bring and load your own with license and litigation at your discretion.
- Safety!
  - Mark custom song ToobSafe if it is royalty free. Comes with announcement warning otherwise, to tell stop recording to warn content creators in vicinity, when the queue about it is about to be played.
  - Announce karaoke preparation when music request queue is a Karaoke
  - Also has NSFW tag too. Same, with related warnings as well.