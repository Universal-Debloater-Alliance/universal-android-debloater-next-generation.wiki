- ℹ️ **Read the [FAQ](FAQ)!**
- 💾 **Do a proper backup** of your data! You can never be too careful!
-  **Install ADB:**
    - 🐧 Linux: Install Android Platform Tools (either [`android-tools`](https://repology.org/project/android-tools/packages) or [`adb`](https://repology.org/project/adb/packages)) with your package-manager of choice
    - 🍎💻 MacOS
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
            - Add its installation-directory to your `PATH` [env-var](Glossary#env-var) (convenient). If you use Linux/Mac, then you should do that in a login profile (see [Bash](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html) or [Zsh](https://zsh.sourceforge.io/Doc/Release/Files.html#Startup_002fShutdown-Files) startup files) by adding a line such as `export PATH="$HOME/Downloads/platform-tools:$PATH"`.
            - Move UAD-ng to the installation-folder (lazy)
- [Download UAD-ng here](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/releases/latest). See [compatibility info here](FAQ#uad-ng-doesnt-open).
- For Linux & Mac, ensure the file has e**x**ecution permission. You can do it via the OS GUI, or this command (assuming your shell is in the same folder as the file):
```sh
chmod +x uad-ng-*
```
- [Allow **USB debug**](https://developer.android.com/tools/adb#Enabling). `UAD*` already runs `adb devices`, so you can skip that. Alternatively, you can connect **🛜 wirelessly** by running some `adb` commands; click on the relevant Android version:
    - [11 or later](https://developer.android.com/tools/adb#wireless-android11-command-line)
    - [10 or older](https://developer.android.com/tools/adb#wireless)
- ℹ️ **Read the [usage manual](Usage)**
