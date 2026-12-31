# Changelog

[简体中文](CHANGELOG.md) | [English](CHANGELOG.en-US.md)

## 1.18.0 (2026-12-31)

### Highlights and fan badges

- Open Highlights and fan badges in the top chat menu to see highlighted messages from Douyu, Bilibili, Huya and Douyin.
- The chat panel shows highlights for the platform’s default duration. Video bubbles are off by default and initially capped at 60 seconds when enabled. Click a bubble for details. Dismissing it on video keeps the panel entry.
- Choose badges separately for the panel and scrolling chat. Show only badges for the current room or set a minimum badge level for regular messages on each platform.

### Find recently watched streams

- Choose Recently watched next to Online. Switch back to Custom order to restore your list. Automatic reconnects leave the order unchanged.
- New tips cover resizing, moving and refreshing tiles and listening to several streams at once. Press / for mouse and keyboard shortcuts.
- The online list shifts less when you switch monitoring schemes or add rooms.

### Playback and windows

- Refresh retries in one room are less likely to block others. You can retry Huya playback manually after automatic retries stop.
- Use color metadata on supported SDR streams to reduce washed-out or tinted video on some devices.
- Adjusted buffering and read-ahead during Douyu stream renewal. Fixed playback component loading in some installation paths containing special characters.
- Improved error handling when loading Huya follows and closing account or replay windows.

### Data and diagnostics

- Your recent viewing order stays on this device. Anonymous summaries now cover highlights, badges, sorting, shortcuts and video color. They exclude chat content and viewing order.
- Reduced the fields in some anonymous reports and added local playback, rendering and memory diagnostics.

### After updating

- If you run into problems, select Send feedback in Settings. To go back to 1.17.1, back up your settings first, then download the installer from the official releases page and run it manually.
