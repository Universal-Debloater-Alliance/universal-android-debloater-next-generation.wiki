There is a lot of packages descriptions to improve. Some can be slightly incorrect and some are nearly nonexistent. You know what you have to do! :)

You can also add new packages :

1) All non-documented packages can be displayed by selecting the **unlisted** filter.

2) Try to document each new package and [create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) (please [read this](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/blob/main/CONTRIBUTING.md) first) or [create an issue](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/issues/new/choose).

The UAD-ng list is a JSON (we're [reconsidering that](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/discussions/608)) that can be found [here](Universal-Debloater-Alliance/universal-android-debloater-next-generation/blob/main/resources/assets/uad_lists.json) (for now) and [here](https://github.com/Universal-Debloater-Alliance/universal-android-preinstalled-lists) (future).

A package is defined like this:

```json
"com.google.mainline.telemetry": {
    "list": "Google",
    "description": "First line of the a description\nThis is a new line",
    "dependencies": null,
    "neededBy": null,
    "labels": null,
    "removal": "Unsafe"
},
```
- **list**: can be **Google**, **Misc** (miscellaneous), **Oem** (manufacturer), **Aosp**, **Pending**, **Carrier** (isp).
- **removal**: can be **Recommended**, **Advanced**, **Expert**, **Unsafe** ([more info](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/wiki/FAQ))
- **dependencies** & **neededBy** ("reverse-deps", might be removed because it's redundant): Define relationships between packs. They're not intended to be an exhaustive set. Only the **absolutely-required** deps are listed. Unlike a "typical" package-manager, UAD-ng [**doesn't auto-remove** dependent packs](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/discussions/608#discussioncomment-10731497) when their deps are removed (this might change in the future).
- **labels**: Will be removed in a future version, especially when [description search](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/issues/184) is implemented.

### Decompile an APK

- [Jadx](https://github.com/skylot/jadx) (recommended)
- [Apktool](https://ibotpeaches.github.io/Apktool/)
- [Bytecode Viewer](https://github.com/Konloch/bytecode-viewer)

### Extracting packages

> [!tip]
> We're considering (not confirmed) to add a feature (to UAD-NG) to fetch (`pull`) packages easily. In the meantime, you can use [this tool made by a user](https://github.com/ScharadaValcta/provide-apk-to-uad_ng) (thanks!).
> 
> You can also [run this script on Termux](https://gist.github.com/Rudxain/66d308f7de54facf378f37adee49b624), to copy APKs without ADB. You can also use it via ADB, but you have to `adb push` it, then run it on the Android using `adb shell` (this is not the full command, it won't work).

#### Connecting your device (using a cable)

1. [Download ADB from here](https://developer.android.com/tools/releases/platform-tools#downloads), unzip it then open a terminal in the ADB folder. Alternatively, you could install it using your OS package-manager (`apt`, `winget`, `brew`, etc...) which has the benefit of being in your `PATH`.
1. [Enable USB debugging](https://developer.android.com/tools/adb#Enabling) and connect your device to the PC (order-insensitive).
1. In the terminal you previously opened, enter `adb devices` (This ensures the ADB server is running. If you know it is, no need for that)
1. Now accept the pop-up on your device. If your device is old, there's no confirmation prompt, as security standards were bad in "the old days".

#### Connecting your device (using Wireless ADB)

- [Android 11+](https://developer.android.com/tools/adb#wireless-android11-command-line)
- [Android 10-](https://developer.android.com/tools/adb#wireless)

#### Listing packages (using a cable)

1. To list all the packages on the phone type `adb shell pm list packages`
1. Let's say there's a package you need to extract, type `adb shell pm path com.test`
1. You'll get something like `package:/odm/overlay/test.apk`
1. You delete the `package:` part and copy the rest, so for example `/odm/overlay/test.apk`
1. Now you take the APK from the device by `adb pull /odm/overlay/test.apk`
1. Finally, you have the APK file on your PC (in the folder where you opened your terminal)

#### Listing packages (using Wireless ADB)

**Note:** if you only connected to one device there's no need to keep using `-s [IP address]`

1. To list all the packages on the phone type `adb -s 192.168.1.10 shell pm list packages`
1. Let's say there's a package you need to extract, type `adb -s 192.168.1.10 shell pm path com.test`
1. You'll get something like `package:/odm/overlay/test.apk`
1. You delete the `package:` part and copy the rest, so for example `/odm/overlay/test.apk`
1. Now you take the APK from the device by `adb -s 192.168.1.10 pull /odm/overlay/test.apk`
1. Finally, you have the APK file on your PC (in the folder where you opened your terminal)

### Useful apps

- [SD Maid v2](https://github.com/d4rken-org/sdmaid-se) "Apps checker" feature can be useful to find info about the packages
- [App-Manager](https://github.com/MuntashirAkon/AppManager), can also list many details about apps
- [`logcat` reader](https://github.com/darshanparajuli/LogcatReader) or [LogFox](https://f-droid.org/en/packages/com.f0x1d.logfox), to see parsed system logs

### Useful online services

- [Pithus](https://beta.pithus.org/)
