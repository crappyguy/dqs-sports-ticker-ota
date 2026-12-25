# Uncle Daniel's Super Gigante Deportes Ticker — Remote OTA & Message Feed

Hosted via GitHub Pages at `https://crappyguy.github.io/dqs-sports-ticker-ota/`.

## Endpoints
- **OTA Manifest:** `https://crappyguy.github.io/dqs-sports-ticker-ota/firmware/manifest.json`
- **Remote Message Feed:** `https://crappyguy.github.io/dqs-sports-ticker-ota/message.json`

## Sending a Remote Message (No Reflash Needed)
Edit `message.json` and commit to `main`:
```json
{
  "version": 2,
  "enabled": true,
  "header": "UNCLE DANIEL",
  "text": "GO NINERS! MERRY CHRISTMAS!",
  "color": "#FFD700",
  "duration_sec": 12
}
```
- Bump `version` whenever you change the message so it displays right away on the next 15-minute poll.
- Set `"enabled": false` to clear it.
- `duration_sec` is clamped to 5–30 seconds; when enabled, the card shows every 3 minutes without interrupting the 20s boot splash or setup screen.

## Pushing a New Firmware Update
1. Compile a new firmware with a higher `version` in `firmware/gameday-common.yaml`.
2. Replace `firmware/apollo-pulse-m1-custom-ota.bin` and update `version`, `md5`, and `sha256` in `firmware/manifest.json`.
3. Commit and push to `main`. The board checks every hour and installs automatically during its 3–5 AM local window (skipping live games, with ESP-IDF dual-partition rollback protection).

## Christmas GIF Slides (v2026.12.9+)
The board shows a two-panel Merry Christmas slide (v2026.12.10+: one family photo GIF + one Christmas pixel-art GIF, sides alternating; every 11th slide is the full-width 128x64 California Capitol Christmas tree) for 10 seconds every 75 seconds (start to start). Control it from `message.json` without reflashing:
```json
{
  "christmas_gif": true,
  "xmas_interval_s": 75,
  "xmas_duration_s": 10
}
```
- `"christmas_gif": false` stops the slides (missing key = on).
- `xmas_interval_s` is clamped to 15-3600; `xmas_duration_s` to 3-60.
- Changes apply on the next 15-minute poll.

## Name (v2026.12.11)
The board is **Uncle Daniel's Super Gigante Deportes Ticker**. Its Wi-Fi setup hotspot is the shorter **Super Gigante Deportes** plus the panel suffix (for example `Super Gigante Deportes d99bcc`), because a Wi-Fi name can be at most 32 bytes.
