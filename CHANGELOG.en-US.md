# Changelog

[简体中文](CHANGELOG.md) | [English](CHANGELOG.en-US.md)

## 1.17.1 (2026-12-17)

### Toolbar improvements

- The toolbar shows as many buttons as the tile width allows.
- Move, Quality, Refresh and Volume stay visible even on small tiles.
- Select More actions to expand the full toolbar.
- To keep the full toolbar visible, turn off Auto-compact toolbar in Settings → Playback.
- Fixed an issue where all toolbar buttons could disappear after resizing the window or changing the layout.
- Fixed an issue where the toolbar stayed compact after the tile grew wide enough to show all controls.

### Playback stability

- Automatic line selection on Huya now follows the latest priorities supplied by Huya to reduce stalls on poorly performing lines.
- Improved detection of repeated stalls on Douyu, Huya, Bilibili and Douyin.
- When line selection is set to Automatic and playback stalls repeatedly, the app tries another available line at the same quality.
- If you select a line manually, the app keeps your choice.

### Other improvements

- Clicking the quality button while its menu is open on hover no longer reopens the menu.
- Reduced unnecessary background checks for pending anonymous statistics.
