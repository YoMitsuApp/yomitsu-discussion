# YoMiTsu Discussion (`YoMitsuApp/yomitsu-discussion`) — `v5.0.0`

Community discussion hub, nested thread schema, and Discord bridge companion repository for **YoMiTsu v5.0.0 ("Midnight Neko")**.

## Highlights
- **Zero-Unreachable Backend:** Powers YoMiTsu's native `GlobalDiscussionActivity` via GitHub Discussions/Issues API (eliminating the unreachable `community.yomitsu.app` error).
- **Unlimited Nested Reply Threads:** JSON schema (`schema/discussion_schema.json`) tracks `parentId`, `replyToCommentId`, `replyToAuthor`, and `rootThreadId` for `A → B → C → D` chains.
- **Google & GitHub PKCE OAuth:** Paired with YoMiTsu's native `OAuthManager` (`yomitsu://auth/callback`).
- **Two-Way Discord Sync Ready:** In-app lounge messages render Discord-bridged replies with the `Discord` badge when Discord webhook/bot sync tokens are supplied.
- **Upstream Base:** Incorporates self-hostable community chat components based on [fluxerapp/fluxer](https://github.com/fluxerapp/fluxer) (AGPL-3.0-or-later).

## Community & Links
- **Main App:** [YoMitsuApp/YoMiTsu](https://github.com/YoMitsuApp/YoMiTsu)
- **Parsers Engine:** [YoMitsuApp/yomitsu-parsers](https://github.com/YoMitsuApp/yomitsu-parsers)
- **Telegram Community:** [Join YoMiTsu Telegram](https://t.me/+QL-ESawMITQ0M2I1)
- **Creator:** [OneShadowAK](https://oneshadowak.github.io)
