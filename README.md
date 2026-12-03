# muse

A minimal, keyboard-driven YouTube Music terminal player written in Rust with Vim-style keybindings. Stream, search, queue, and download audio directly from the terminal without an account or browser.

## Features

* **Vim-style navigation:** `j`/`k`, counts (`5j`), `gg`/`ge`, tab switching, and a `:` command bar.

* **Synced lyrics:** Toggleable side panel (`L` or `:lyrics`) powered by LRCLIB.

* **Queue & playlists:** Build queues, save/reorder local playlists, import YouTube/YouTube Music playlists by URL, and track Liked Songs (`f`).

* **Discovery & history:** Browse artist tracks (`ga`), similar tracks (`gs`), albums (`gb`), and listening history.

* **Downloads:** Save individual tracks, albums, or entire queues/playlists (`D`, `gd`, `gD`, `:download`).

* **Linux desktop integration:** MPRIS support for media keys, `playerctl`, and status bars (e.g., Waybar), plus automatic session restore.

* **ListenBrainz scrobbling:** Add your user token under `[listenbrainz]` to submit plays. Failed submissions are queued locally for retry.

## Installation

### Prerequisites

* **Rust** (1.88 or newer)

* [**mpv**](https://mpv.io/) (audio playback backend)

* [**yt-dlp**](https://github.com/yt-dlp/yt-dlp) (stream extraction)

On Arch Linux:

```bash
sudo pacman -S mpv yt-dlp rust
```

### Build from source

```bash
git clone https://codeberg.org/Doxl/muse.git
cd muse
cargo install --path .
```

Ensure `~/.cargo/bin` is in your `$PATH`.

## Usage

```bash
muse                    # Launch the TUI
muse "arctic monkeys"   # Launch directly with a search query
muse --check            # Verify mpv and yt-dlp dependencies
muse --completions zsh  # Generate shell completions (bash, zsh, fish, elvish, powershell)
```

## Keybindings

| Key | Action |
| ----- | ----- |
| `j` / `k` or `↓` / `↑` | Move down / up, counts work: `5j` |
| `Ctrl-d` / `Ctrl-u` | Half page down / up |
| `Ctrl-f` / `Ctrl-b` or `PgDn` / `PgUp` | Page down / up |
| `gg` / `ge` or `Home` / `End` | Jump to top / bottom |
| `Tab` / `Shift-Tab` | Cycle Results, Queue, Playlists, Recent, Most Played |
| `gr` / `gq` / `gp` / `gh` / `gm` | Jump to Results / Queue / Playlists / Recent / Most Played |
| `Q` | Show or hide the queue sidebar |
| `Enter` | Play selected track, or load the selected playlist |
| `Space` | Pause / resume |
| `n` / `N` or `>` / `<` | Next / previous track |
| `h` / `l` or `←` / `→` | Seek backward / forward, counts work: `6l` |
| `+` / `-` or `=` / `_` | Volume up / down |
| `s` / `r` | Toggle shuffle / cycle repeat |
| `a` / `A` / `P` | Queue track / queue all / play all |
| `dd` / `x` / `Delete` | Remove from queue or playlist |
| `J` / `K` | Move item down / up in queue or playlist |
| `f` | Like / unlike track |
| `G` | Open track menu |
| `ga` / `gs` / `gb` / `gB` | Go to artist / similar tracks / album / save album |
| `D` / `gd` / `gD` | Download current / highlighted / all tracks |
| `d` | Download the whole album or playlist from its picker |
| `L` | Toggle lyrics side panel |
| `/` / `:` | Search / open command prompt |
| `?` | Show keybind help |
| `Esc` / `Backspace` | Go back |
| `q` or `Ctrl-c` | Quit |
| `p` `n` `a` `g` `s` `b` `l` `f` `x` `i` | In song menu: play, next, queue, artist, similar, album, playlist, like, remove, info |
| `1` to `6` | Jump to a help page while help is open |

## Commands

Open the command line with `:`:

* `:search "query"` — Search YouTube Music

* `:seek 90` / `1:30` / `+10` — Seek to timestamp or offset

* `:vol 50` / `+5` — Set or adjust volume

* `:speed 1.25` / `reset` — Adjust playback speed (`0.25x`–`4x`)

* `:sleep 30` / `song` / `off` — Set or cancel sleep timer

* `:save <name>` / `:load <name>` / `:append <name>` — Manage playlists

* `:import <url>` — Import a YouTube or YouTube Music playlist

* `:download [current|selected|all]` (alias `:dl`) — Download audio files

* `:lyrics` — Toggle the lyrics side panel

## Configuration

Configuration lives at `~/.config/muse/config.toml` (Muse reads this file without overwriting it):

```toml
[playback]
volume = 80
shuffle = false
repeat = "off"        # "off", "all", or "one"
autoplay = false
restore_session = true
seek_step = 5.0
volume_step = 5.0

[artist]
popular_first = false

[ui]
accent = "cyan"       # Color name or hex value (e.g. "#FF8800")

[audio]
download = false
download_max_minutes = 15
download_dir = "~/Music/muse"
cookies_from_browser = ""
stream_client = ""

[listenbrainz]
token = ""            # Set to enable ListenBrainz scrobbling
```

Custom keybindings can be overridden under a `[keys]` table in the same file.

### Environment Variables

* `MUSE_CONFIG_DIR` — Override configuration directory (`~/.config/muse`)

* `MUSE_STATE_DIR` — Override state/session directory (`~/.local/state/muse`)

* `MUSE_MPV_ARGS` — Extra CLI flags passed directly to `mpv`

## License

Muse is released under the MIT License. Copyright (c) 2026 Doxl.
