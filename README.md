# Native AOD Enabler (Galaxy A-Series)

Enables Samsung's native Always On Display on Galaxy A-series phones with an AMOLED display, with AOD wallpaper and screen protection.

- Works on Galaxy A-series models (SM-A*) with an AMOLED panel.
- Built for One UI 9. It installs on other firmware, but AOD may not start there.
- Systemless: it does not touch your system partitions, and uninstalling restores everything.
- Requires KernelSU. Magisk is not supported.

## Install

1. Set up KernelSU and confirm root works.
2. Download the latest zip from [Releases](https://github.com/joeauraa/a-series-native-aod/releases).
3. In KernelSU open Modules, tap Install from storage, and pick the zip.
4. Reboot.

If AOD still does not turn on after the reboot, clear the AOD app data once and reboot again:

```
su -c "pm clear com.samsung.android.app.aodservice"
```

Also check that AOD is set to show always rather than tap to show: Settings > Lock screen and security > Always On Display > Show always.

## Updates

The module checks this repository for new versions, so after the first manual install KernelSU shows an Update button whenever a new release is out. You do not need to reinstall by hand.

## Notes

- Keep the stock Samsung ClockPack app installed and enabled.
- If your panel is not AMOLED, AOD may not work. The installer warns you when it detects that.
- Install only one AOD module at a time. Disable or remove older AOD modules before installing this one.
- The first install has to be manual. Automatic updates only cover releases after it.

## Credits

Made by Joeauraa.
