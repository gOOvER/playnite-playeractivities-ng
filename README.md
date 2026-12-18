# PlayerActivitiesNG for Playnite

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/gOOvER/playnite-playeractivities-ng?style=flat-square)](https://github.com/gOOvER/playnite-playeractivities-ng/releases)
[![Website](https://img.shields.io/badge/playnite.goover.dev-Showcase%20%26%20Downloads-ea8024?style=flat-square&logo=googlechrome&logoColor=white)](https://playnite.goover.dev)
[![Playnite 10+](https://img.shields.io/badge/Playnite-10%2B-blue?style=flat-square)](https://playnite.link)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-F16061?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/goover)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://dsc.gg/goover)
[![Crowdin](https://badges.crowdin.net/playnite-extensions/localized.svg)](https://crowdin.com/project/playnite-extensions)

> **PlayerActivitiesNG** is an advanced extension for the [Playnite](https://playnite.link/ "Playnite - video game library manager") video game library manager that creates detailed player activity statistics, tracks gameplay history, and integrates friend activity across gaming platforms (Steam, GOG, EA App).
>
> Originally created as [playnite-playeractivities-plugin](https://github.com/Lacro59/playnite-playeractivities-plugin) by Lacro59, now modernized, secured, and actively maintained as **PlayerActivitiesNG** by [gOOvER](https://github.com/gOOvER).

🌐 **Official Showcase & Direct Downloads**: [https://playnite.goover.dev/](https://playnite.goover.dev/)  
[GitHub Repository](https://github.com/gOOvER/playnite-playeractivities-ng) | [Issue Tracker](https://github.com/gOOvER/playnite-playeractivities-ng/issues) | [Discord](https://dsc.gg/goover)

---

## 📸 Screenshots

| Main Dashboard | Plugin Settings | Store Integration |
|:---:|:---:|:---:|
| ![Main Dashboard](screenshots/plugin_main_1.jpg) | ![Settings 1](screenshots/plugin_settings_1.jpg) | ![Settings 2](screenshots/plugin_settings_2.jpg) |

---

## 🌟 Key Improvements in PlayerActivitiesNG 1.2.0

- **Responsive & Asynchronous UI**:
  - Eliminated UI thread-blocking startup delays by switching legacy friends migration to background async tasks.
  - Replaced synchronous `Thread.Sleep` during game shutdown with non-blocking delays.
  - Query and group activity statistics specifically for the selected game instead of repeatedly scanning the entire library database.
- **Modern SDK-Style Project**: Built with modern .NET SDK targeting `.NET Framework 4.6.2` with C# 10 language features.
- **Store & API Hardening**:
  - Hardened SteamKit2 integration with invariant culture float parsing and safe dictionary lookups to avoid `KeyNotFoundException`.
  - Added null guards and defensive parsing for EA App and Epic APIs.
  - Protected web download handlers against circular redirect loops.
- **Resource Leak Fixes**: Fixed Win32 OS file handle leak in path resolution.
- **Process Security**: Enforced URI scheme validation before launching external links.

---

## ✨ Features

- **Activity Tracking**: Track playtime sessions, timestamps, and game milestones.
- **Friends Activity Integration**:
  - Steam Friends activity and status.
  - GOG Galaxy friends integration.
  - EA App friends data.
- **Plugin Ecosystem Support**:
  - **SuccessStory**: Displays unlocked achievement activities and milestones.
  - **ScreenshotsVisualizer**: Links screenshots to gameplay session timelines.
  - **HowLongToBeat**: Displays beaten status and completion benchmarks.
- **Rich Timelines & Filters**: Comprehensive filter controls to sort and navigate your player activity history.

---

## 📥 Installation

1. Download the latest `playnite-playeractivities-plugin_*.pext` package from [Releases](https://github.com/gOOvER/playnite-playeractivities-ng/releases) or [playnite.goover.dev](https://playnite.goover.dev/).
2. In Playnite, drag and drop the `.pext` file into the main window (or use **Main Menu > Add-ons > Install from file...**).
3. Restart Playnite when prompted.

---

## 🌐 Translations

You can help translate PlayerActivitiesNG into other languages on [Crowdin](https://crowdin.com/project/playnite-extensions).

---

## ☕ Support & Donate

If you enjoy PlayerActivitiesNG and want to support its ongoing development, feel free to support on Ko-fi:

[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://dsc.gg/goover)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20gOOvER-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/goover)

Direct link: [https://ko-fi.com/goover](https://ko-fi.com/goover)

---

## 📄 License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.