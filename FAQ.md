# FAQ

## How are removals chosen?

- `Recommended` -- Any package that's safe to uninstall ([this will change](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/issues/583)), and/or apps available through whatever app-store is built-in (G Play, Samsung Galaxy Store, etc...). Despite being "safe to remove", you should review them anyways, as different people have different needs and preferences.
- `Advanced` -- Breaks obscure or minor parts of functionality, or apps that aren't easily enabled/installed through Settings/Google Play. This category is also used for apps that are useful (default keyboard/gallery/launcher/music app.) but that can easily be replaced by a better alternative. This removal-type [might be merged with `Expert` in the future](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/issues/583#issuecomment-2291902585).
- `Expert` -- Breaks widespread and/or important functionality, but nothing important to the basic operation of the operating system. Removing an `Expert` package *should not* bootloop the device (unless mentioned in the description) but we can't guarantee it 100%.
- `Unsafe` -- Can break vital parts of the operating system. Removing an `Unsafe` package have an extremely high risk of boot-looping your device.

## Where are the logfiles?

UAD write logs to the user’s cache directory ([see more](https://docs.rs/dirs/latest/dirs/fn.cache_dir.html))

- **Linux**: `$XDG_CACHE_HOME/uad` or `$HOME/.cache/uad` (e.g: `/home/alice/uad/`)
- **Windows**: `Win` + `R` => `%LOCALAPPDATA%\uad` (e.g: `C:\Users\alice\AppData\Local\uad`)
- **MacOS**: `$HOME/Library/Caches/uad` (e.g: `/Users/alice/Library/Caches/uad/`)

> [!tip]
> You can easily locate the log-files from UAD-ng by pressing the `Locate the logfiles` button in the `About` section.

> [!note]
> The disadvantage of log-files is that they don't include crash data. If you want more information about a crash, you should run UAD-NG from a terminal

***

## UAD-NG doesn't open

There are many reasons why this might happen.

0. Ensure the file is executable: On Windows, the anti-malware program may prevent you from running the app. On Unix (Linux and Mac), you should ensure proper permissions are set (if you followed the installation instructions correctly, don't worry about this)
1. Check the logs: if there are logs, then it's likely the GUI didn't render properly, or the window couldn't even open. This might be a problem with Iced, `wgpu`, or Vulkan. You should try setting the `WGPU_BACKEND` environment-variable to `gl` before opening UADNG, which is more likely to be compatible with your hardware, as it uses `tiny_skia` instead of the (faster) Vulkan.

[See also](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/issues/813)

***

## Why should I use this instead of other debloaters?

Comparison:
- UAD (legacy)
  - UAD-NG has a better package-list, bug-fixes, features, cleaner code, better documented code, etc...
  - The only inconvenience is that newer versions of NG use Vulkan by default, but can be configured.
- [Canta](https://github.com/samolego/Canta) & [AppMan](https://github.com/MuntashirAkon/AppManager)
  - Self-debloating is more likely to require factory-resets; because if removing an app makes the system unresponsive, you won't be able to go back to a working state (unless the removal is temporal and requires explicit input to become persistent, similar to GUIs that change screen resolution). You need an external device to recover without resetting.
  - UAD-NG allows you to apply snapshots to multiple Androids, without installing anything on them. This allows you "centralize" debloating from one PC, which saves storage.
  - You should be aware that granting "debug access" to a PC from an Android is essentially granting that privilege to **all programs running on the PC**. So if you suspect there's malware on your PC, then **never connect** your Android to that PC! (not even for USB file-transfer!).

***

## How is it possible to delete a system package without `root` permission?

TLDR: It's actually not possible.

All pre-installed APKs are in the `/system` partition, by the device manufacturer (OEM). This partition is read-only, and only the manufacturer has the right to write to it through updates (OTA and/or wired), unless you OEM-unlock your device, which then allows you to unlock the bootloader.

> [!tip]
> You don't _need_ `root`, as `fastboot` mode (with unlocked bootloader) allows you to edit the entire file-system, or even format the storage with a different file-system.
>
> Be warned: unlocking the bootloader **will factory-reset**. Android does this for security reasons.
>
> `root` is just convenient, because it gives you runtime privileges, at the cost of being very unsafe!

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

## Why is the *disable mode setting* not available for my device?

Before Android 6.x (Marshmallow), `pm disable <package>` or `pm disable-user --user <user> <package>` can't be used without root permission.

***

## What are the ADB commands used by UAD-NG?

> [!note]
> We recommend reading the logs, or [the actual source code](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/blob/main/src/core/sync.rs), as this documentation can quickly become outdated.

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

Yes, but only in the sense that you can't brick your phone. You *shouldn't* encounter bootloop but... We can't guarantee it 100%.

We try to list all the packages we came across. Even those you should not delete. Those are classified in the **unsafe** list. This way, you know the purpose of each package.

You can, for instance, freeze Play Store and Google Play Services (not recommended if you need WhatsApp, Discord, etc...). If you mostly use [apps from F-Droid](https://f-droid.org/en/packages/), de-googling shouldn't cause too much trouble.

> [!tip]
> If you want to "Un-Google" without major consequences, then you might be interested in [GmsCore](https://github.com/microg/GmsCore)

If you plan to replace stock apps (Gallery, Videos etc...) by other apps, we'd like to propose the install of FOSS replacement, stay tuned.

***

## There is no debloat list for my phone's brand. Can you add it?

If I don't have the phone on hand, I can't do anything... but you do! and it will be very nice if you can do it ! :smiley:

We'd gladly add your list into this software!

See the [How to contribute section](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/wiki/How-to-contribute)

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