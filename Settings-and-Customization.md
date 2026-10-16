# Settings & Customization

Choose Ivory, Nocturne or the system theme; editorial or system typography; accent, density and supported layout preferences. Android font scaling and reduced-motion settings remain relevant. Appearance reset must preserve profile identity, musical favorites, repertoire, drafts, history and badges.

Language supports Czech, English and system selection. User titles, notes, nicknames and original catalogue names are not translated.

Developing 0.9.2 places explicit metered-media consent in Data & Storage. It is off by default. Unmetered Wi-Fi permits small portrait downloads automatically. Optional composer biographies/large portraits are requested on their composer page and may be removed there. Cached images work offline. Cache clearing affects downloaded responses/media, not critical journal tables. Downloaded content is separate from practice data.

Backup exports portable journal/profile/settings data. Developing 0.9.2 uses format 3/schema 7 and retains import compatibility with format 1/schema 4–5 and format 2/schema 6. Older app versions cannot import a new format-3 backup. Keep your original backups. Restore validates data separately and requires explicit replacement confirmation. Recovery exports differ from portable backups. Session and per-piece CSV exports are separate to avoid double-counting.

Google identity is **blocked**, not functional in this build. Local profiles remain fully usable. Configuration requirements are prepared in `docs/GOOGLE-IDENTITY-SETUP.md` for the upcoming source update. The owner must configure a Google Cloud OAuth consent screen, an Android client for com.opus.piano with the existing signing SHA-1, and the corresponding real Web client ID for Credential Manager. No client secret belongs in an APK. See [official Credential Manager guidance](https://developer.android.com/identity/sign-in/credential-manager-siwg). No cloud synchronization or account-connected status card is promised.

About retains the seven-tap Bach's Secret activation. 0.9.2 redesigns the existing thirteen-note keyboard and adds a separate logo-long-press terminal easter egg. Neither requires downloaded artwork.

[Home](Home) · [FAQ](FAQ-and-Troubleshooting)
