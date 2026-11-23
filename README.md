# Metrolist Scoop bucket

[Scoop](https://scoop.sh) bucket for the [Metrolist](https://github.com/MetrolistGroup/Metrolist) desktop app on Windows x64 and ARM64.

```powershell
scoop bucket add metrolist https://github.com/MetrolistGroup/scoop-bucket
scoop install metrolist/metrolist
```

Scoop installs the portable ZIP from the latest stable release and adds a Start Menu shortcut. Update with `scoop update metrolist` and remove with `scoop uninstall metrolist`. Your Metrolist profile stays in your user folder after uninstalling. Login needs the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).

The in-app updater only installs over the Windows installer, so a Scoop copy shows available updates but leaves installing them to Scoop.

## How it updates

Metrolist's release workflow calls `.github/workflows/update.yml` right after it publishes a stable release, and you can run it by hand to retry. It runs Scoop's `checkver` against the latest stable release, takes the checksums from that release's `SHA256SUMS`, installs the new manifest on a Windows runner and pushes it with a deploy key only if the install works. `test.yml` checks that autoupdate reproduces the committed manifest and installs and uninstalls it.

Report problems with the app in the [Metrolist repository](https://github.com/MetrolistGroup/Metrolist/issues).
