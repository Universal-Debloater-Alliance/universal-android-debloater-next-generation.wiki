- ℹ️ **Read the [FAQ](FAQ)!**
- 💾 **Do a proper backup** of your data! You can never be too careful!
-  **Install ADB:**
    - 🐧 Linux: Install Android Platform Tools (either [`android-tools`](https://repology.org/project/android-tools/packages) or [`adb`](https://repology.org/project/adb/packages)) with your package-manager of choice
    - 💻 MacOS
        1. [Install Homebrew](https://brew.sh/)
        2. Open the terminal app then run this command:
        ```sh
        brew install android-platform-tools
        ```
    - 🪟 Windows
        1. [Install WinGet](/microsoft/winget-cli) (alternatively, you can use [Scoop](/ScoopInstaller/Scoop) or [Choco](/chocolatey/choco), but the cmd is different)
        2. Open a terminal (such as PowerShell) then run this command (copy-paste then press <kbd>ENTER</kbd>):
        ```ps1
        winget install --id Google.PlatformTools
        ```
        3. [Install USB drivers for your device](https://developer.android.com/studio/run/oem-usb#Drivers). If there are no connection problems, then the driver is already installed.
    - Manually. It'll never auto-update, and you won't get [shell-completions](https://en.wikipedia.org/wiki/Command-line_completion). Steps:
        1. [Download](https://developer.android.com/tools/releases/platform-tools#downloads)
        2. Make it available. You can either:
            - Add the installation-directory to your `PATH` environment-variable (convenient)
            - Move UAD-ng to the installation-folder (lazy)
- [Download UAD-ng here](https://github.com/Universal-Debloater-Alliance/universal-android-debloater/releases/latest)
- ⚙️ From the Settings app (on your Android), you should disconnect/remove/log-out any OEM accounts (when you delete an OEM-account package, it could lock you out of your phone, because it can't associate your identity anymore)
- [Allow **USB debug**](https://developer.android.com/tools/adb#Enabling). `UAD*` already runs `adb devices`, so you can skip that. Alternatively, you can connect **🛜 wirelessly** by running some `adb` commands; click on the relevant Android version:
    - [11 or later](https://developer.android.com/tools/adb#wireless-android11-command-line)
    - [10 or older](https://developer.android.com/tools/adb#wireless)
- ℹ️ **Read the [usage manual](Usage)**

**NOTES:**
- For Linux & Mac users, if UAD-ng doesn't run, ensure it has e**x**ecution permission:
```sh
chmod +x uad-ng-*
```
- Chinese phone users may need to use the AOSP list (instead of "OEM") to remove some stock apps,
because those Chinese manufacturers (especially Xiaomi and Huawei) have been using the IDs of AOSP packages for their own (modified & closed-source) apps.
- You might have to run this software whenever you install an OEM system-update to your phone, as some _uninstalled_ apps could be reinstalled.
