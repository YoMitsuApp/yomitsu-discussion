# YoMiTsu Discussion (`yomitsu-discussion`)

Dedicated Fluxer-inspired real-time community module and schema specification for **YoMiTsu (ヨミツ)** — inspired by [`fluxerapp/fluxer`](https://github.com/fluxerapp/fluxer).

## Architecture Overview
- **Servers / Guilds:** Official `YoMiTsu (ヨミツ)` community server + isolated user-created servers (zero hardcoded channel leakage into new groups).
- **Channels:** Categorized text, announcement, and forum channels (`# general`, `# announcements`, custom user-created channels).
- **Direct Messages & Presence:** DMs, friend/member list with online/offline presence indicators, role badges, and typing status.
- **Rich Messages:** Markdown, image attachments, emoji reactions, replies/threads, polls, and `@Series` embeds.
- **Storage:** Local SQLite/SharedPreferences cache paired with optional WebSocket relay + Google/Discord/Telegram auth.

## License
GNU General Public License v3.0 — see [LICENSE](LICENSE).
