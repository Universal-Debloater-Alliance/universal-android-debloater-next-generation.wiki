There is a lot of packages descriptions to improve. Some can be slightly incorrect and some are nearly nonexistent. You know what you have to do! :)

You can also add new packages : 

1) All non documented packages can be displayed by selecting the **unlisted** filter. 

2) Try to document each new package and [create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) or [create an issue](https://github.com/0x192/universal-android-debloater/issues/new/choose).

The UAD-ng list is a JSON list that can be found [here](Universal-Debloater-Alliance/universal-android-debloater-next-generation/blob/main/resources/assets/uad_lists.json).

A package is defined like this:

```json
{
    "id": "com.google.mainline.telemetry",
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
- **removal**: can be **Recommended**, **Advanced**, **Expert**, **Unsafe** ([see more](https://github.com/0x192/universal-android-debloater/wiki/FAQ#how-are-the-recommendations-chosen))

### Decompile an APK
- [Jadx](https://github.com/skylot/jadx) (recommended)
- [Apktool](https://ibotpeaches.github.io/Apktool/)
- [Bytecode Viewer](https://github.com/Konloch/bytecode-viewer)

### Useful apps

[SD Maid Apps checker feature](https://play.google.com/store/apps/details?id=eu.thedarken.sdm) can be useful to find info about the packages. 

[Stanley app](https://f-droid.org/en/packages/fr.xgouchet.packageexplorer/) or [Apps_packages_info](https://f-droid.org/en/packages/com.oF2pks.applicationsinfo/) on F-droid are also handy.

[Logcat Reader](https://f-droid.org/en/packages/com.dp.logcatapp/) to easily access device logs

### Useful online services
- [Pithus](https://beta.pithus.org/)
