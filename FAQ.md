# Frequently Asked Questions

## What does that term mean?
If you're confused about some jargon, or want to get more details about something (including the how, the why, etc...), we have [a glossary for that](Glossary)

## How are removals chosen?

> [!WARNING]
> **"Recommended" IS NOT ACTUALLY RECOMMENDED**
>
> This is a vestige of the previous project

[Moved here](Debloat-Lists#removal-definitions)

## Where are the logfiles?

UAD-ng writes logs to the user’s cache directory ([see more](https://docs.rs/dirs/latest/dirs/fn.cache_dir.html))

- **Linux**: `$XDG_CACHE_HOME/uad` or `$HOME/.cache/uad` (e.g: `/home/alice/uad/`)
- **Windows**: `Win` + `R` => `%LOCALAPPDATA%\uad` (e.g: `C:\Users\alice\AppData\Local\uad`)
- **MacOS**: `$HOME/Library/Caches/uad` (e.g: `/Users/alice/Library/Caches/uad/`)

> [!tip]
> You can easily locate the log-file from UAD-ng by pressing the `Locate the logfiles` button in the ["About" section](Usage#About-view).

> [!note]
> As of v1.3.1, logs don't include crash data ([until next release](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/pull/1569)). If you want more information about a crash, you should run UAD-ng from a terminal

***

## UAD-NG doesn't open

There are many reasons why this might happen.

0. The **Linux and Windows executables only work on 64bit x86** (AMD & Intel) CPUs. If you need to run this app on other CPUs (such as ARM), [build it from source-code](Building-from-source). If there's enough demand, we _might_ include ARM64 executables on the "Releases" page.
1. The **Linux executables require GNU-libC**. If you want binaries that work without `glibc`, you'll need to build from source . If you use any Debian-based OS (such as Ubuntu and Linux-Mint), you already have `glibc`.
2. **Ensure the file is executable**: On Windows, the anti-malware program may prevent you from running the app. On Unix (Linux and Mac), you should ensure proper permissions are set (if you followed the installation instructions correctly, don't worry about this)
3. **Check the logs**: if there are logs, then it's likely the GUI didn't render properly, or the window couldn't even open. This might be a problem with [Iced](/iced-rs/iced), [`wgpu`](/gfx-rs/wgpu), or Vulkan. You should try setting the `WGPU_BACKEND` [env-var](Glossary#env-var) to `gl` before opening UADNG, which is more likely to be compatible with your hardware, as it uses `tiny_skia` instead of the (faster) Vulkan.

[See also](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/issues/813)

***

## Why should I use this instead of other debloaters?

Comparison:
- UAD (legacy)
  - UAD-NG has a better package-list, bug-fixes, features, cleaner code, better documented code, etc...
  - The only inconvenience is that newer versions of NG use Vulkan by default, but can be configured.
- [Canta](https://github.com/samolego/Canta) & [AppManager](https://github.com/MuntashirAkon/AppManager)
  - Self-debloating is more likely to require factory-resets; because if removing an app makes the system unresponsive, you won't be able to go back to a working state (unless the removal is temporal and requires explicit input to become persistent, similar to GUIs that change screen resolution). You need an external device to recover without resetting.
  - UAD-NG allows you to apply snapshots to multiple Androids, without installing anything on them. This allows you to "centralize" debloating from one PC, which saves storage.
  - You should be aware that granting "debug access" to a PC from an Android is essentially granting that privilege to **all programs running on the PC**. So if you suspect there's malware on your PC, then **never connect** your Android to that PC! (not even for USB file-transfer!).

**Counterpoint**: apps that use [Shizuku](https://shizuku.rikka.app/) (e.g. Canta & AppMan) can do what `pm uninstall` does in Android 17+, [apps that use ADB (e.g. `UAD*`) cannot](#only-root-can-delete-system-app-for-a-particular-user)

***

## How is it possible to delete a system package without `root` permission?

TLDR: It's actually not possible.

All pre-installed APKs are in the `/system` partition. This partition is read-only, and only the [OEM](Glossary#OEM) has the right to write to it through updates (OTA and/or wired), unless you unlock the [bootloader](Glossary#Bootloader).

System apps also use another partition: the `/data` partition (also called user-space). All the users' data and cache are stored in this partition. It basically stores all the modifications you have done in the device. All the apps you install are fully stored in there, including updated system APKs.
FYI, performing a factory-reset from recovery is simply doing a wipe of `/data` and a wipe of `/cache`.

> [!note]
> You understood right. A factory reset will restore all the debloated packages!

Without the right to mount `/system` as read-write, it is thus impossible to completely delete system packages from the phone. The only thing you can do is delete its cache and all the related user data. In the end, this method doesn't save significant storage space (unless you also uninstall the updates).

***

## So what is the point if you can't delete packages from `/system`?

The good thing is you can prevent any package to be loaded in memory. That's the trick. Even after a reboot, those processes will not be waken up.
This software clears all the system bloat in `/data` and freezes these packages by *uninstalling* them for all the users. That means for the main user (`id=0`) and for any other user's profile.

***

## What's the difference between disabling and uninstalling?

More info [here](ADB-Reference)

- Disable:
  - The app can be easily re-enabled by the system and/or you. However, if you try to enable it from the Settings app, some apps will have the button greyed-out, so you'll need UAD-NG to restore those.
  - Can silently fail, causing the app to be immediately restored.
  - Safest: minimal stability impact.
  - Preserves updates, so you'll have to uninstall them manually
  - Hidden from app drawer only. Can still be seen by Settings and 3rd-party apps that request [`QUERY_ALL_PACKAGES`](https://developer.android.com/reference/android/Manifest.permission#QUERY_ALL_PACKAGES).
  - `UAD*` implicitly `clear`s the app data for you.
- Uninstall:
  - The app can only be restored by a few privileged system components. [Don't be confident](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/issues/632).
  - Unsafe: More likely to trigger instability. Some dependent apps may not realize their dependency doesn't exist, and continue trying to wake the non-existent app (see [#670](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/issues/670)). This can drain battery faster.
  - Likely to uninstall the updated APK of the selected app. [More info here](https://stackoverflow.com/a/67883752)
  - Mostly hidden: The app seems to no longer exist, but can still be listed using official Android APIs (yes, 3rd-party apps can see this)
  - (Typically) a single command: No need to `clear`, as Android does it on its own.

If you're debloating anything other than `Recommended`, you should disable rather than uninstall, as uninstalling is known to cause system stability issues.

If disabling fails try uninstalling, and vice-versa (see [#632](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/issues/632)). Both seem to consistently fail on some packs (this is device-specific).

***

## I removed an app, but it came back!

- If the package was restored immediately, then it's "protected" by the system in some way.
- If it was restored after a while, then a system-update could be the culprit.

***

## Why is the *disable mode setting* not available for my device?

Before Android 6.x (Marshmallow), `pm disable <package>` or `pm disable-user --user <user> <package>` can't be used without root permission.

***

## "Only root can delete system app for a particular user"

See these posts:
- [#1436: "Uninstall" doesn't work on Android 17](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/issues/1436)
- [#1440: Android 17 restricts uninstalling "system" apps that live on the read-only partition](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/discussions/1440)

***

## What are the ADB commands used by UAD-NG?

> [!note]
> We recommend reading the logs, or [the actual source code](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/blob/main/crates/uad-core/src/sync.rs)

### Android 6+

Uninstall: `pm uninstall --user <user> <package>`

Restore: `cmd package install-existing --user <user> <package>`

Disable: `pm disable-user --user <user> <package>` + `pm am force-stop --user <user> <package>` + `pm clear --user <user> <package>`

Enable: `pm enable <package>`

### Android 5.x (Lollipop)

Uninstall: `pm hide <package>` + `pm clear <package>`

Restore: `pm unhide <package>`

### Android 4.4 (KitKat)

Uninstall: `pm block <package>` + `pm clear <package>`

Restore: `pm unblock <package>`

### Older

Uninstall: `pm block <package>` + `pm clear <package>`

***

## Is this software safe?

Yes, but only in the sense that you can't brick your phone. You *shouldn't* encounter boot-loop but... We can't guarantee it 100%.

We try to list all the packages we came across. Even those you should not delete. Those are classified in the **unsafe** list. This way, you know the purpose of each package.

You can, for instance, freeze Play Store and Google Play Services (not recommended if you need WhatsApp, Discord, etc...). If you mostly use [apps from F-Droid](https://f-droid.org/en/packages/), de-googling shouldn't cause too much trouble.

> [!tip]
> If you want to "Un-Google" without major consequences, then you might be interested in [GmsCore](https://github.com/microg/GmsCore) or [GrapheneOS](https://en.wikipedia.org/wiki/GrapheneOS) with [sandboxed GMS](https://grapheneos.org/features#sandboxed-google-play),

If you plan to replace stock apps (Gallery, Videos etc...), then you might like [Fossify](https://github.com/FossifyOrg/)

See also [this collection](https://github.com/mayfrost/guides/blob/master/ALTERNATIVES.md) for more alternatives and replacements (for Android, Linux, Windows, etc...)

***

## When I filter by OEM, there's nothing

Chinese OEMs (especially Xiaomi and Huawei) have been "recycling" the IDs of AOSP packages for their own (modified & closed-source) apps. So filter by "AOSP" instead.

***

## There is no debloat list for my phone's brand. Can you add it?

If we don't have the device, we can't do anything... but you do! and it will be very nice if you can do it! :smiley:

We'd gladly add your list into this software!

See the [How to contribute section](How-to-contribute)

***

## I've removed multiple apps, and have encountered problems

The 1st thing to do is **read the descriptions** of your recently-removed packs, and restore the ones that might be related to the broken feature.

If that fails, you should do a [binary search](https://en.wikipedia.org/wiki/Binary_search), similar to how [`git bisect`](https://git-scm.com/docs/git-bisect) works:
1. Restore half of the apps you've uninstalled recently.
	- If issue persists, restore the _other_ half and (optionally) _re-uninstall_ current half.
	- If issue is fixed, re-uninstall half of the apps within the half you've just restored (quarter of total)
2. Repeat until you've found the app you need

This method has some caveats:
- If the issue is caused by *multiple* apps being dependencies, it'll be hard to find which ones you should restore, as your selection may not be sorted
- In the worst case, there might be **multiple layers** of dependencies: where multiple apps are responsible for the same feature, and each app has multiple recursive dependencies

You could try a **linear-search after** a binary-search. That way, you can narrow the set of packs to a small group, then uninstall/restore one-by-one until you find the smallest set

***

## Help! My phone is stuck in a bootloop

Common steps to perform a full reset:

1. Hold power and vol-down keys
2. Wait for vibration
3. Immediately (upon vibration), hold vol up key
4. Proceed and perform a "clear data"

If that doesn't work, search on your web-search-engine of choice for "recovery mode \<insert your device model or brand\>"

***

## How does UAD-NG compare to ADB AppControl?

- **Open-source:** UAD-NG is fully open-source, allowing anyone to inspect, contribute to, or modify the code. In contrast, [ADB AppControl](https://adbappcontrol.com/) is not open source.
- **Package descriptions:** UAD-NG provides detailed, community-driven descriptions for packages, helping users make informed decisions. ADB AppControl does not provide package descriptions and relies on a single maintainer for updates and information.
- **Cost:** UAD-NG is completely free to use. ADB AppControl is not fully free—some features require payment or a license.

For more information about ADB AppControl, visit [adbappcontrol.com](https://adbappcontrol.com/).
