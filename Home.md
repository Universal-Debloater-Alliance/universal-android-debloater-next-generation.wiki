## Summary
Whilst UAD-ng can remove system apps, it cannot detect or remove potentially malicious system services or drivers baked into the firmware of your device by various vendors; some vendor-specific apps are only UI front-ends to vendor-provided system services, and as such disabling/uninstalling those apps will not stop a service from running. Additional information can be found in package descriptions inside the Universal Android Debloater Next Generation application.

Packages are as well documented as possible to provide a better understanding of what you can delete or not. The worst issue that could happen is removing an essential system package needed during boot causing then an unfortunate bootloop. After about 5 failed system boots, the phone will automatically reboot in recovery mode, and you'll have to perform a FACTORY RESET. Make a backup first!

In any case, you **CANNOT** hard-brick your device with this software! That's the main point, right?

To get started, please read the _[FAQ](FAQ)_ and the _[Getting started](Getting-started) page_.


## Features

- 🗑️ Uninstall/Disable and Restore/Enable system packages
- 🔍 [Incremental search](https://en.wikipedia.org/wiki/Incremental_search) for package names. [Description search will be available](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/pull/977) in the next release!
- 🔄 Export/Import your selection in `uad_exported_selection.txt`
- 📷 Snapshot of pack states (Backup/Restore app removals): so that you can painlessly debloat a new phone, or restore your choices after an OTA update
- 👥 Multi-user support (e.g. apps in work profiles)
- 📱 Multi-device support: you can connect multiple phones at the same time
- ⏳ Wide version range support, [all the way back to Android 4](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/wiki/FAQ/97b0f73943e063c16d01483169924de839fd5fe7#what-are-the-adb-commands-used-by-uad-ng)!
- 📜 All your actions are [logged locally](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/wiki/FAQ/54b740d2db794b0a5b4f9295ca901944ca5def9d#where-are-the-logfiles), so you never forget what you've done
- 🎨 Themes!: 2 🌙 dark and 1 ☀️ light.
- 🖥️ OS theme sync. If you're a **GNOME** user, please [read this](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/pull/788#issuecomment-2581506644), and [complain here](https://gitlab.gnome.org/GNOME/gnome-control-center/-/issues/1948).

NB: [System apps cannot truly be uninstalled without root](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/wiki/FAQ#how-is-it-possible-to-delete-a-system-package-without-root-permission)

## Universal Debloat Lists

- GFAM (Google/Facebook/Amazon/Microsoft)
- AOSP
- Manufacturers (OEM)
- Mobile carriers
- Qualcomm / Mediatek / Miscellaneous

### Manufacturers debloat lists

- [ ] Archos
- [x] Asus
- [x] [BBK](https://en.wikipedia.org/wiki/BBK_Electronics) (iQOO, OnePlus, Oppo, Realme, Vivo)
- [ ] Blackberry
- [x] Fairphone
- [ ] Gionee
- [x] Google
- [x] Honor
- [ ] HTC
- [x] Huawei
- [x] Infinix
- [x] LG
- [x] [Lenovo](https://en.wikipedia.org/wiki/Lenovo)
- [x] [Motorola](https://en.wikipedia.org/wiki/Motorola_Mobility)
- [x] Nokia
- [x] Nubia
- [x] Nothing Phone
- [x] Samsung
- [x] Sony
- [x] Tecno
- [x] TCL
- [ ] Toshiba
- [x] Unihertz
- [x] Wiko
- [x] Xiaomi
- [x] ZTE

### Mobile carriers debloat lists

| Country | Carriers                        |
| ------- | ------------------------------- |
| France  | Altice/Orange, SFR, Free, Bouygues     |
| USA     | T-Mobile, Verizon, Sprint, AT&T |
| Germany | Telekom                         |
| UK      | EE                              |
| Italy   | TIM, Vodafone                   |


## See also

- [CRW "Bloatware" article](https://consumerrights.wiki/w/Bloatware)
- [An Analysis of Pre-installed Android Software](https://www.researchgate.net/publication/332932516_An_Analysis_of_Pre-installed_Android_Software)
- [Android Mobile OS Snooping By Samsung, Xiaomi, Huawei and Realme Handsets](https://www.scss.tcd.ie/Doug.Leith/Android_privacy_report.pdf)
