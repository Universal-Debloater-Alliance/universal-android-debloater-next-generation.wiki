# Welcome to the wiki.

Please read the [FAQ](FAQ).

Worth reading : 

- [An Analysis of Pre-installed Android Software](https://haystack.mobi/papers/preinstalledAndroidSW_preprint.pdf)
- [Android Mobile OS Snooping By Samsung, Xiaomi, Huawei and Realme Handsets](https://www.scss.tcd.ie/Doug.Leith/Android_privacy_report.pdf)

## How to contribute

There is a lot of packages descriptions to improve. Some can be slightly incorrect and some are nearly nonexistent. You know what you have to do! :)

You can also add new packages : 

1) All non documented packages can be displayed by selecting the **unlisted** filter. 

2) Try to document each new package and [create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) or [create an issue](https://github.com/0x192/universal-android-debloater/issues/new/choose).

The UAD list is a JSON list that can be found [here](https://github.com/0x192/universal-android-debloater/blob/main/resources/assets/uad_lists.json).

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
- [Apktool](https://ibotpeaches.github.io/Apktool/)
- [Jadx](https://github.com/skylot/jadx) (what I use)
- [Bytecode Viewer](https://github.com/Konloch/bytecode-viewer)

### Useful apps

[SD Maid Apps checker feature](https://play.google.com/store/apps/details?id=eu.thedarken.sdm) can be useful to find info about the packages. 

[Stanley app](https://f-droid.org/en/packages/fr.xgouchet.packageexplorer/) or [Apps_packages_info](https://f-droid.org/en/packages/com.oF2pks.applicationsinfo/) on F-droid are also handy.

[Logcat Reader](https://f-droid.org/en/packages/com.dp.logcatapp/) to easily access device logs

### Useful online services
- [Pithus](https://beta.pithus.org/)


------------------

## Build

You need to install the [Rust](https://www.rust-lang.org/tools/install) toolchain and the [mold linker](https://github.com/rui314/mold#install)

```bash
cargo build --release
```

The default renderer is [wgpu](https://github.com/gfx-rs/wgpu), a modern renderer using Vulkan. If you want OpenGL (useful for older computer) you need to add the `glow` feature ([more info](https://github.com/grovesNL/glow)).

```bash
cargo build --features glow --release
```