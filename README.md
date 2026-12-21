# muse

<p align="center">
  <img src="assets/logo.jpg" alt="muse" width="280">
</p>

A terminal music explorer. Browse a directory tree of audio, play it, and *see*
it — a high-fidelity braille oscilloscope synced to the DAC plus a static
waveform overview, in an elegant TUI.

```
muse            # explore the current directory
muse ~/Music    # explore a directory
```

## Status: 0.67.0

- Lazy recursive file tree (dirs scanned on expand; dotfiles, non-media, and
  directories holding no music anywhere below them are hidden)
- Audio playback via symphonia → cpal, with an ffmpeg fallback decoder
- **Live visualizers** (sample-synced via a `triple_buffer` tap
  in the audio callback) with cyclable presets (`v`): line, fast, mirror, dots,
  bars, stereo XY / Lissajous vectorscope, and a live spectrum analyzer
- **Static waveform** overview (background peak-bin analysis, cached) with a
  playhead
- `selection` panel (above the file tree) follows the cursor; a separate
  `now playing` panel tracks the engine's current track
- Read-only metadata panel (title / artist / album / genre / codec) via lofty
- Transport bar: play/pause, seek, volume, progress
- Click the now-playing waveform or transport bar to seek; `shift`+`←`/`→`
  scrubs the playhead
- OS media keys / now-playing integration (play/pause/next/prev) via souvlaki
- Fuzzy finder (`/`): searches a background-built index of every track (never
  blocks the UI); flat ranked results, `⏎` applies, `esc` resets to the tree
- Color themes (`t`): `midnight` plus pride-flag palettes (pride, trans, bi,
  lesbian, pan, nonbinary, ace) and animated modes — `prismatic` (rainbow
  borders), `trans flow` (slow trans-palette drift), `ripple` (glow pulsing
  across panels), `snow` (falling snowflakes), `cmyk` (oscillating CMY borders),
  and `not gay` (hacker-green flames on navigation, a burning playhead, and a
  Calcifer fireball in the corner) — plus static `straight` and retro `hacker`.
  More particle themes, each with their own interaction: `electric` (lightning
  in the scope), `matrix` (digital rain; scroll spawns cascades), `aqua` (rising
  bubbles; click pops a cluster), `cosmic` (warp starfield; navigation warps),
  `sakura` (drifting petals the mouse blows like wind), and `rave` (confetti,
  strobe, beat fireworks, click mega-explosions)
- Remembers the last scope preset and theme between launches (TOML at the
  platform config dir)

Architecture leaves a `MediaProvider` seam (`src/media.rs`) so image/video
preview + compare can be added later without touching the core.

## Keys

| key | action |
|---|---|
| `j`/`k` or `↑`/`↓` | move cursor |
| `l`/`→` | expand dir |
| `h`/`←` | collapse / jump to parent |
| `g`/`G` | top / bottom |
| `⏎` | expand dir or play file |
| `space` / `p` | play / pause |
| `,` / `.` | seek −5s / +5s |
| `shift`+`←`/`→` | scrub playhead ∓1s |
| click waveform/transport | seek to position |
| drag pane divider | resize tree/inspector or wave/scope (double-click resets; saved to `config.toml`) |
| `-` / `+` | volume |
| `v` / `V` | cycle visualizer preset (forward / back) |
| `t` / `T` | cycle color theme (forward / back) |
| `n` / `p` | next / previous track |
| `r` | loop mode (off / all / one) |
| `/` | fuzzy find (⏎ apply · esc reset) |
| `:` / `ctrl`+`p` | command palette |
| right-click | context menu |
| `?` / `q` | help / quit |

### Custom keys

Bind a key to any palette command (matched by title, case-insensitive) in
`config.toml`. Bindings add to the built-in keys and override them for that
key. Keys are one character, or `space`, `enter`, `esc`, `tab`, `up`, `down`,
`left`, `right`. Unknown keys or titles are ignored. The palette shows your
binding as the hint.

```toml
[keys]
x = "Next Track"
z = "Toggle Shuffle"
```

## Build

```
cargo build --release
./target/release/muse ~/Music
```

Requires `ffmpeg` on PATH only for the fallback decoder (HE-AAC / odd formats).

## Layout

```
src/
  main.rs         terminal setup/teardown, event loop, --probe smoke test
  app/            App state + behavior (single mutation surface)
    cmd.rs        command palette and context menus
    input.rs      keyboard handling
    mediakeys.rs  OS media keys / now-playing
    mod.rs        App struct, event dispatch
    mouse.rs      click, drag, and scroll
    nav.rs        tree expand/collapse and cursor
    panes.rs      drag-to-resize pane dividers
    playback.rs   play / next / prev / loop
    queue.rs      play queue and .m3u import/export
    shuffle.rs    shuffle bag and history
  archive.rs      in-memory zip/tar/7z listing and reads
  audio.rs        decode (symphonia/ffmpeg) -> rtrb -> cpal; triple_buffer scope tap
  beat.rs         onset/energy tracker for beat-reactive themes
  color.rs        shared hue, gradient, and glow math
  config.rs       themes, scope presets, persisted settings
  dircache.rs     persistent per-directory recursive stats cache
  effects/        one ThemeEffect per animated theme
  event.rs        input/tick/worker event bus
  media.rs        MediaProvider/Meta seam + audio provider + lofty tags
  metacache.rs    persistent per-file metadata cache
  model.rs        lazy flattened file tree
  particles.rs    shared particle pool for animated themes
  spectrum.rs     FFT spectrum analyzer bands
  ui/             all rendering
    inspector.rs  now-playing, waveform, oscilloscope
    mod.rs        layout and draw entry
    modals.rs     help sheet, theme picker, queue
    overlay.rs    command palette, context menu, divider highlight
    transport.rs  bottom progress/volume/loop bar
    tree.rs       file tree, fuzzy results, selection panel
    widgets.rs    shared panels, borders, hover-seek
  util.rs         formatting
```

## Roadmap

P2 move + undo · P3 auto-sort (dry-run) + tag write · P4 A/B compare ·
P5 image/video providers (proving the media seam).

## License

[MIT](LICENSE)
