# Changelog

[简体中文](CHANGELOG.md) | [English](CHANGELOG.en-US.md)

## 1.17.0 (2026-12-13)

### Bay Blue and small windows

- Switch between Midnight and Bay Blue under Settings → App & help → Theme. Changes take effect immediately and persist across restarts.
- Small tiles now tuck secondary toolbar buttons under More actions to keep neighboring streams visible.

### Huya accounts and chat

- Sign in to Huya in the app, search and import followed channels, send messages or repeat one with +1. Check whether your message appeared in chat.
- When signed in, the app checks the quality options available to your account first. If the session is unavailable, it tries guest playback.
- The account panel shows cached Douyu, Huya and Bilibili profiles immediately and verifies them in the background when needed.

### Stream selection and recovery

- On Douyu, Huya, Bilibili and Douyin, use Switch playback line in the quality menu when multiple lines offer the current quality. Huya guests can use it too.
- Your line selection stays in place during refreshes, quality changes and recovery. If the line becomes unavailable, choose another or switch back to Automatic.
- In Automatic mode, Douyu and Huya can try another line at the same quality after a disconnection or a sustained severe frame rate drop. Retries are limited.

### Automatic quality and volume leveling

- In Automatic mode, small tiles favor 720p and enlarged tiles favor 1080p. Single streams and full screen favor the highest available quality. Options vary by platform. Manual choices take priority.
- Volume leveling adjusts each stream separately while keeping your relative volume settings. Brief cheers or sound effects have less impact on subsequent volume.

### Other improvements

- Fixed missing avatars for some offline Huya channels.
- Improved Bilibili account verification and image loading when IPv6 connections stall.
