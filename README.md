# Phaistos for Windows

<!-- download:begin -->
## Download Phaistos

Each device's newest build is on its repository's Releases page, named "Phaistos <build> for <device> (<day>)" and marked the latest. The links below always give that newest build. Every file of this device's newest build is on [the Releases page](https://github.com/DevGroup2313/Phaistos-Windows/releases/latest).

| Your device | Download | How to install |
| --- | --- | --- |
| **Mac** | [Phaistos-Mac-Apple-Silicon.zip](https://github.com/DevGroup2313/Phaistos-Mac/releases/download/latest/Phaistos-Mac-Apple-Silicon.zip) (Apple silicon)<br>[Phaistos-Mac-Intel.zip](https://github.com/DevGroup2313/Phaistos-Mac/releases/download/latest/Phaistos-Mac-Intel.zip) (Intel) | Each zip is about 155 MB and needs about 1 GB free to unpack. Unzip it in Downloads (not in Applications) and drag the app to Applications. The first time, right-click it and choose Open (on macOS 15 and later: System Settings, Privacy and Security, Open Anyway). If Archive Utility says "Error 640" (macOS's code for "There isn't enough space"), free some space and try again. |
| **Windows** | [Phaistos-Setup.exe](https://github.com/DevGroup2313/Phaistos-Windows/releases/download/latest/Phaistos-Setup.exe) | Double-click it. If SmartScreen warns, choose More info, then Run anyway. It needs no administrator password. |
| **iPhone and iPad** | [Phaistos-iPhone-iPad-unsigned.ipa](https://github.com/DevGroup2313/Phaistos-IOS/releases/download/latest/Phaistos-iPhone-iPad-unsigned.ipa) | On a computer (Windows or Mac), open Sideloadly, connect the iPhone or iPad with its cable, drag the file into Sideloadly, type your Apple ID and press Start. With a free Apple ID it must be installed again this way every 7 days; your work stays. |
| **Fire tablet and Android** | [Phaistos-Android-Fire.apk](https://github.com/DevGroup2313/Phaistos-Fire-Tab/releases/download/latest/Phaistos-Android-Fire.apk) | Open it on the tablet and tap Install (allow apps from unknown sources once). A new build installs over the old one and keeps your work. |

<!-- download:end -->


These files build **Phaistos** (app id `com.yannieforest.phaistos`) as a Windows program and its installer, with its own window, icon and data folder.

- On GitHub: the build file `.github/workflows/build-windows.yml` builds it whenever these files change, and puts the installer on the Releases page.
- On the PC itself: `START_HERE.html` and `WINDOWS_README.txt` take you through the terminal build.

`phaistos.html` is the app's page. Made by Fabrica, from Phaistos's own page.
