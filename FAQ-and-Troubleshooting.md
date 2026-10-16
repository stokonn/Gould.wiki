# FAQ & Troubleshooting

**Can I use Goldberg without Google?** Yes. Local profiles and practice do not require an account. The 0.9.2 Google integration is under verification; the owner reports successful Google authentication on a Samsung Galaxy A55, performed manually by the owner. Avatar import, nickname preservation, authenticated restart, account switching and sign-out remain unverified.

**Does Google mean cloud backup?** No. No practice synchronization is implemented. Export portable backups yourself.

**Android refuses an update.** Check package, version code and actual signing compatibility. Keep the installed app and backup; never uninstall solely to bypass an unknown signing mismatch.

**An unfinished session cannot be recovered.** Keep the app/data intact, retry, then export the unchanged recovery payload where possible. Do not start a new session by deleting files. The 0.9.2 workflow archives the original before a confirmed fresh session; archive failure prevents replacement. Recovery never restarts capture by itself.

**Images are missing.** A placeholder may mean no reusable licensed image is available, no connection exists, or metered-media permission is off. Existing cached portraits remain usable offline. Download optional composer content explicitly, and see Settings for consent/storage controls.

**The quotation did not download.** The exactly-ten bundled verified library remains available offline. Selection is stable for the local calendar day. No anonymous replacement quote is invented.

**My new backup will not import into an old app.** Format 3/schema 7 is for 0.9.2 and later. Older formats remain readable by the new version; older app readers do not support the new format. Keep previous backups.

**Was the owner's phone tested?** No. Physical-phone operations are prohibited. Emulator checks, when completed, are recorded separately with actual screenshots/test results.

**Where is development tracked?** The permanent [Goldberg Development Project](https://github.com/users/stokonn/projects/2) is private and accessible to authorized accounts. Public Issues and milestones live in [the repository](https://github.com/stokonn/Goldberg/issues). The Wiki is published separately from the Android release. Google identity runtime verification remains pending, and a documentation update is not a claim that 0.9.2 has been released.

[Home](Home) · [Getting Started](Getting-Started)
