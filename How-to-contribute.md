There is a lot of packages descriptions to improve. Some can be slightly incorrect and some are nearly nonexistent. You know what you have to do! :)

You can also add new packages :

1) All non documented packages can be displayed by selecting the **unlisted** filter.

2) Try to document each new package and [create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) (please [read this](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/blob/main/CONTRIBUTING.md) first) or [create an issue](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/issues/new/choose).

The UAD-ng list is a JSON list that can be found [here](Universal-Debloater-Alliance/universal-android-debloater-next-generation/blob/main/resources/assets/uad_lists.json).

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

**dependencies**, **neededBy** and **labels** are fields which will most likely change in the near future (for the v0.6 or v0.7).

- **list**: can be **Google**, **Misc** (miscellaneous), **Oem** (manufacturer), **Aosp**, **Pending**, **Carrier** (isp).
- **removal**: can be **Recommended**, **Advanced**, **Expert**, **Unsafe** ([see more](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/wiki/FAQ))

### Decompile an APK

- [Jadx](https://github.com/skylot/jadx) (recommended)
- [Apktool](https://ibotpeaches.github.io/Apktool/)
- [Bytecode Viewer](https://github.com/Konloch/bytecode-viewer)

### Extracting packages

#### Connecting your device (using a cable)

1. Download ADB from [here](https://developer.android.com/tools/adb), unzip it and open a terminal in the ADB folder
1. Enable and go to developer options (Settings -> about -> 4 taps on build info) on your phone
1. Enable USB debugging
1. In the terminal you opened before type `adb devices`
1. Now accept the pop-up on your device

#### Connecting your device (using Wireless ADB)

1. Download ADB from [here](https://developer.android.com/tools/adb), unzip it and open a terminal in the ADB folder
1. Enable and go to developer options (Settings -> about -> 4 taps on build info) on your phone
1. Enable Wireless ADB debugging
1. Enable USB debugging
1. In the terminal you opened before type `adb connect IP` (IP = device IP)
1. Now accept the pop-up on your device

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

- [SD Maid Apps checker feature](https://play.google.com/store/apps/details?id=eu.thedarken.sdm) can be useful to find info about the packages.
- [Stanley app](https://f-droid.org/en/packages/fr.xgouchet.packageexplorer/) or [Apps_packages_info](https://f-droid.org/en/packages/com.oF2pks.applicationsinfo/) on F-droid are also handy.
- [Logcat Reader](https://f-droid.org/en/packages/com.dp.logcatapp/) to easily access device logs

### Useful online services

- [Pithus](https://beta.pithus.org/)
