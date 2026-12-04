# oathbound-mod

Hosting for the Oathbound Fabric mod auto-updater.

`version.json` is the file the mod checks on launch. If the version there is newer than the installed mod, it downloads the jar at `download_url` and checks it against `sha256` before swapping it in.
