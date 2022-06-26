# Troubleshooting

Below you'll find common problems and ways to troubleshoot them.

## ❗ I'm running into an unknown issue and/or want to access the logs.

HarvestMonster stores is logs in standard log directories on your computer. Start by sending your `renderer.log` as it will provide the most context:

* On Windows: `%USERPROFILE%\AppData\Roaming\harvest-monster\logs\renderer.log`
* On Mac: `~/Library/Logs/harvest-monster/renderer.log`
* On Linux: `~/.config/harvest-monster/logs/renderer.log`

## ❗ My app is not launching, or is launching with a blank window.

This is likely due to a bad cache. Uninstalling and reinstalling the application should correct it, but if it does not please try deleting the application cache manually:

* On **Windows**: `C:\Users\<user>\AppData\Roaming\harvest-monster`
* On **Mac**: `/Users/<user>/Library/Application Support/harvest-monster`
* On **Linux**: `/home/<user>/.config/harvest-monster`