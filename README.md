# 360 OVERLAY — update channel

This repository is **only the update channel** for the 360 OVERLAY app. It holds the
Windows installer and a small `latest.json` manifest.

**There is no source code here.** The app's code stays in a private repository; only the
finished, signed installer is published here so the installed app can update itself.

On startup (and from Settings → App updates) the app checks the latest release here and
offers to download and install a newer version — no manual reinstall. Updates are signed;
the app installs only updates signed with the matching key.

Made by Freestyle Studio.
