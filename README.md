# Flicker

A small video editor written in Rust. It runs on Linux and is light enough for an old laptop.

![Flicker with two clips on the timeline](docs/screenshot.png)

## What it does

- Timeline with video, picture, sound and text tracks
- Cuts, trims, splits, speed, crop, rotate and motion effects
- Cross-fades and dips to black between clips
- Plays the timeline with sound as you edit, with no render step
- Subtitles shown in the player, added as a track or burned in
- Exports to MP4, WebM, MKV, MOV, or sound only
- Exports carry no source tags, GPS, encoder names or dates
- Project files are encrypted with a password
- Never goes online

Shortcuts, file formats and design notes are in [docs/DETAILS.md](docs/DETAILS.md). Plans are in [ROADMAP.md](ROADMAP.md).

## Run

You need [Rust](https://rustup.rs) and [FFmpeg](https://ffmpeg.org/download.html) (`ffmpeg` and `ffprobe` on `PATH`, or next to the `flicker` binary).

```bash
cargo run --release
```

`samples/` has a clip and subtitles to try. `cargo test` runs the tests against real ffmpeg.

## License

See [LICENSE](LICENSE).
