> [!CAUTION]
> **Fork Network Notice (Update — Official Repo Is Public Again):** This repository was originally forked from [zhinea/tinydroid](https://github.com/zhinea/tinydroid). When the original creator temporarily made the upstream repository private, GitHub permanently detached the old fork network and reassigned its `forked from` root to another fork (`sgelas/tinydroid`). Even though **[zhinea/tinydroid](https://github.com/zhinea/tinydroid) is now public again**, pre-existing forks remain stuck on that detached fork network—this does not indicate any intentional change of ownership or origin.
>
> - **Get Official Upstream & Re-Star:** Always use **[zhinea/tinydroid](https://github.com/zhinea/tinydroid)** for official source code and releases, and consider giving it a ⭐ **star** again (privatizing a GitHub repository clears its previous stars). If you want a fork properly connected to the official upstream, **re-fork directly from [zhinea/tinydroid](https://github.com/zhinea/tinydroid)**—either by deleting your old detached fork first, or by forking under a new name (such as [wahyusa/tinydroid-fork](https://github.com/wahyusa/tinydroid-fork)).
> - **Security Warning:** Do **not** clone or run unverified or potentially malicious forks listed in the detached fork network ([network graph](https://github.com/wahyusa/tinydroid/network) · [network members](https://github.com/wahyusa/tinydroid/network/members)).
> - **Why `wahyusa/tinydroid` Remains:** This repository is kept solely so this notice stays visible inside the detached fork network. Aside from `README.md`, all source code remains untouched from `zhinea/tinydroid` commit `03dd0358`.

<p align="center">
  <img src="assets/banner.svg" alt="Tinydroid: an entire Android emulator in 50 MB of RAM" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-2747FF" alt="License: Apache 2.0"></a>
  <img src="https://img.shields.io/badge/runs%20on-Windows%20%C2%B7%20Linux%20%C2%B7%20browser-2747FF" alt="Runs on Windows, Linux and in the browser">
  <img src="https://img.shields.io/badge/Android-11%20(API%2030)-2747FF" alt="Android 11, API 30">
</p>

**The same app on the same Android™ 11: 2,962 MB of RAM in Android Studio's emulator, 6 MB in Tinydroid.**

Tinydroid runs Android apps without running a phone. There is no emulated computer, no kernel to boot and nothing to switch on in the BIOS. Start it, drag an APK into the window, and use the app.

So it is not an emulator. It is a compatibility layer, like [Wine](https://www.winehq.org), but for Android apps.

| [Markor](https://f-droid.org/packages/net.gsantner.markor/) open on Android 11 | Android Studio's emulator | Tinydroid |
|---|---|---|
| Memory | 2,962 MB | 6 MB |
| On the disk | 3.2 GB | 120 MB |
| Virtualization | needed to be fast | not needed |

An app that somebody is using takes more than one that waits: 25 MB on average over 84 open-source apps, Android included. [How this was measured](docs/usage.md#measurements)

It is experimental. Most of the open-source apps we tried work, some do not: see [what works](#what-works).

## Get it

**Windows** (64-bit, Windows 10 1803 or newer): download the ZIP from [Releases](https://github.com/zhinea/tinydroid/releases), unpack it, run `tinydroid-v<version>.exe` and drag an APK into the window. The program is not signed, so Windows may ask once whether you trust it.

**Linux** (x86-64): unpack the `.tar.xz` from the same place or [build it](docs/building.md), then

    ./tinydroid --serve 8080 --net

and open http://localhost:8080.

**Browser**: the same runtime as WebAssembly, slower, without a JIT. See [building.md](docs/building.md).

## For app developers

    adb connect localhost:5555
    adb install app-debug.apk
    adb logcat

Android Studio, Gradle, Flutter and React Native find the device like any other. On Linux, start it with `--adb` for that. `logcat`, `am instrument`, `run-as`, `forward` and `reverse` work, and your app reaches the computer as `10.0.2.2`, as in the official emulator. Only a debugger (JDWP) is missing so far. [More about adb](docs/usage.md#developing-with-adb)

## How it fits into 50 MB

Emulators run a whole phone: a kernel, its drivers, some hundred processes. Tinydroid leaves the phone away and keeps what apps see of it.

- **One process.** The framework of AOSP 11 runs on an own virtual machine for DEX code with a JIT, next to the app.
- **ARM64 libraries** are translated to x86-64 while they run. There is no guest kernel: their system calls are answered by Tinydroid.
- **System services**, windows, text, OpenGL ES and video decoders are written anew in Rust and Java, and take memory only when an app uses them.
- **Memory that nobody touches** is packed after a moment and unpacked when it is needed again.

The details are in [an architecture document](docs/architecture.md).

## One device per computer

Tinydroid is made for trying and developing apps, so it cannot be used to run a farm of phones. This is part of the source code, not a setting:

- A computer runs one Tinydroid. Starting it again shows the window that is already open.
- `adb` and scripts can tap, type and read the views only in apps that you are developing (debuggable ones).
- It has no replacement for Google's services, no root, and says honestly that it is Tinydroid. Apps that insist on a certified phone will not run.

## What works

Apps made with Android's own views, Jetpack Compose, Flutter, React Native, web pages inside, or C and C++. OpenGL ES 3, video in H.264 and H.265, sound, files, the clipboard, split APKs, and the network.

Not there: camera, Bluetooth, Google Play and everything that needs it, 32-bit libraries. Heavy 3D games stutter without a graphics card. Web pages inside apps need Chrome or Chromium on the computer. [All limitations](docs/usage.md#limitations)

## Contributing

An app that does not work is the most useful report there is: its name, where to get it, and the log. [CONTRIBUTING.md](CONTRIBUTING.md) says how to build, test and send a change. Tinydroid speaks English and Indonesian so far, and [another language is one text file](CONTRIBUTING.md#translating). [Documentation](docs/)

## Support

Tinydroid is free. If you want to support its development, you can do that through [GitHub Sponsors](https://github.com/sponsors/zhinea).

A report about an app that fails, or a repair, helps just as much.

## License

[Apache License 2.0](LICENSE). Android's system files and some libraries belong to others and have their own licenses, listed in [NOTICE](NOTICE).

Android is a trademark of Google LLC. Tinydroid is an independent project and has no connection with Google.
