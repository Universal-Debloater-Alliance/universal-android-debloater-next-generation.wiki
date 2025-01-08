- **Read the [FAQ](FAQ)!**
- **Do a proper backup of your data! You can never be too careful!**
- Enable debug-connections from the _Developer Settings_. [See here](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/wiki/How-to-contribute#extracting-packages) for how to connect via USB cable (wired) or WiFi (wireless). `UAD*` already runs `adb devices`, so you can skip that.
- From the Settings app (on your Android), disconnect/remove/log-out any OEM accounts (when you delete an OEM-account package, it could lock you out of your phone, because it can't associate your identity anymore)
- Install ADB (see the instructions by clicking on your OS below). Official [download here](https://developer.android.com/tools/releases/platform-tools#downloads). For alternative instructions, see [this XDA-article](https://www.xda-developers.com/install-adb-windows-macos-linux/#how-to-set-up-adb-on-your-computer).
  <p>
  <details>
  <summary>LINUX</summary>

  - Install the Android Platform Tools (either `android-tools` or `adb`) with your package manager of choice.
  
  </details>
  </p>

  <p>
  <details>
  <summary>MAC OS</summary>

  - Install [Homebrew](https://brew.sh/)
  - Install _Android platform tools_

    ```sh
    brew install android-platform-tools
    ```

  </details>
  </p>

  <p>
  <details>
  <summary>WINDOWS</summary>

  - Download [android platform tools](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)
    and unzip it somewhere.
  - [Add the android platform tools to your PATH](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/)
    **OR** make sure to launch UAD-ng from the same directory.

  - [Install USB drivers for your device](https://developer.android.com/studio/run/oem-usb#Drivers)
  - Check your device is detected:

    ```sh
     adb devices
    ```

  </details>
  </p>

- Download the latest release of UAD-ng for your Operating System [here](https://github.com/Universal-Debloater-Alliance/universal-android-debloater/releases). ~Take the `opengl` version only if the default version (with a Vulkan backend) doesn't launch.~ Newer releases are Vulkan-only, but [we'll revert that change](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/issues/645).

**NOTES:**

- For Linux users, if UAD-ng doesn't run: make sure it has the necessary permissions (check `stat -c%A uad-ng-*linux`). It requires execution permissions.
To add execution permissions, perform the following:
```sh
chmod +x uad-ng-*linux
```
- Chinese phone users may need to use the AOSP list to remove some stock
apps because those Chinese manufacturers (especially Xiaomi and Huawei) have been
using the name of AOSP packages for their own (modified & closed-source) apps.
- You will have to run this software whenever your OEM pushes
an update to your phone as some _uninstalled_ system apps could be reinstalled.
