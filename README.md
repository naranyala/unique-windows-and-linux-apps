# 🗿 Unique Desktop Apps: Windows ⇄ Linux

> A curated catalog of desktop applications and experiences that exist **only on one side** —
> no official native build on the other OS, no proper port, no mercy.
> Wine, WSL, emulation, and "totally a port, trust me" community hacks don't count.

[![Awesome](https://img.shields.io/badge/style-awesome-pink.svg)](https://github.com/sindresorhus/awesome)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-informational)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#-contributing)

**Why this list exists:** the two ecosystems evolved on separate islands, and decades of drift produced genuinely unique software on each. Some Windows tools have no real Linux twin (and vice versa) — and exploring those asymmetries is hilarious and useful.

**Legend:**

| Icon | Meaning |
|---|---|
| 🍎 | a macOS build also exists (still no Linux / no Windows) |
| 🍷 | runs okay-ish under Wine/Proton — unofficial, and unofficial = not "available" |
| ⚠️ | fast-moving target — port rumored, experimental build, or recently announced; verify before claiming |
| 🚫 | no usable fallback on the other side, period |

*Last manually verified: 2026-11. Links may rot; open a PR.*

---

## 📖 Contents

- [🪟 Windows-only (no native Linux build)](#-windows-only-no-native-linux-build)
  - [⚙️ System, Tweaks & Diagnostics](#️-system-tweaks--diagnostics)
  - [🤖 Automation & Workflows](#-automation--workflows)
  - [🔍 Search & File Management](#-search--file-management)
  - [🎨 Customization & the Windows modding underground](#-customization--the-windows-modding-underground)
  - [💾 Storage, Imaging & Recovery](#-storage-imaging--recovery)
  - [💬 Communication & Sync](#-communication--sync)
  - [🧑‍💻 Admin, Security & the Modern Core](#️-admin-security--the-modern-core)
  - [📄 Documents, Reading & PDFs](#-documents-reading--pdfs)
  - [🧨 Creative & Professional (the Nuke tier)](#-creative--professional-the-nuke-tier)
  - [🎧 Media & Entertainment](#-media--entertainment)
  - [🎮 Gaming, GPU suites & the RGB tax](#-gaming-gpu-suites--the-rgb-tax)
- [🐧 Linux-only (no native Windows build)](#-linux-only-no-native-windows-build)
  - [🪟 Tiling WMs & the ricing stack](#-tiling-wms--the-ricing-stack)
  - [🚀 Launchers, Multiplexers & Workflows](#-launchers-multiplexers--workflows)
  - [🛠️ Wayland plumbing (the new desktop kernel-space)](#️-wayland-plumbing-the-new-desktop-kernel-space)
  - [🧰 System, Storage & Power](#-system-storage--power)
  - [🎚️ Audio & the PipeWire kingdom](#️-audio--the-pipewire-kingdom)
  - [🎛️ Hardware control Linux got for free](#️-hardware-control-linux-got-for-free)
  - [⌨️ Input methods & accessibility](#️-input-methods--accessibility)
  - [📖 Reading, Documents & Reference](#-reading-documents--reference)
  - [💬 Communication, the honest asymmetry](#-communication-the-honest-asymmetry)
  - [🎮 Linux gaming command center](#-linux-gaming-command-center)
  - [📦 Package Management & Sandboxing](#-package-management--sandboxing)
  - [🌱 GNOME / GTK app ecosystem](#-gnome--gtk-app-ecosystem)
- [🌉 The Android bridge (both sides made it, only one side kept it)](#-the-android-bridge-both-sides-made-it-only-one-side-kept-it)
- [⚖️ Side-by-side crosswalk](#️-side-by-side-crosswalk)
- [🔀 Fuzzy cases & gotchas](#-fuzzy-cases--gotchas)
- [🤝 Contributing](#-contributing)

---

# 🪟 Windows-only (no native Linux build)

## ⚙️ System, Tweaks & Diagnostics

- **[PowerToys](https://learn.microsoft.com/windows/powertoys/)** — FancyZones, PowerToys Run, Mouse utilities, Awake, Peek… a beloved Swiss-army knife Microsoft clearly cares about. The single strongest argument in "Windows has great software" debates. 🚫
- **[Sysinternals Suite](https://learn.microsoft.com/sysinternals/)** — Process Explorer, Process Monitor, Autoruns… the forbidden knowledge of Windows internals, since the 90s. 🚫
- **[Process Lasso](https://bitsum.com/)** — an autopilot for process priority & CPU affinity; rules that keep your foreground app fast while background jobs crawl. 🚫
- **[HWiNFO](https://www.hwinfo.com/)** / **[CPU-Z](https://www.cpuid.com/softwares/cpu-z.html)** / **[GPU-Z](https://www.techpowerup.com/gpuz/)** — the hardware-nerd trifecta. Linux exposes every sensor for free — this *depth of per-core reporting* it does not. 🚫
- **[AIDA64](https://www.aida64.com/)** — full system inventory, sensor panel, cache & memory benchmarks, stability tests; the IT-department fossil that still delivers. 🍎 (mobile apps too)
- **[CrystalDiskInfo](https://crystalmark.info/en/software/crystaldiskinfo/)** / **[CrystalDiskMark](https://crystalmark.info/en/software/crystaldiskmark/)** — SMART health + disk benchmarking with anime-cute branding nobody expects.
- **[Victoria](https://hdd.by/victoria/)** — hardcore HDD surface-scanning & remapping for disk whisperers; 20 years of folklore in one .exe. 🚫
- **[Display Driver Uninstaller (DDU)](https://www.wagnardsoft.com/)** — "blow away every GPU driver fragment in Safe Mode" — the ritual every GPU upgrade follows. 🚫
- **[BCUninstaller](https://github.com/Klocman/Bulk-Crap-Uninstaller)** — open-source bulk uninstaller that eats OEM bloatware for breakfast. 🚫
- **[O&O ShutUp10++](https://www.oo-software.com/en/shutup10)** — telemetry switchboard for Windows: hundreds of toggleable, grouped privacy controls with recommended profiles. 🚫
- **[Winaero Tweaker](https://winaero.com/winaero-tweaker/)** — 200+ registry tweaks (classic context menus, taskbar behaviors) that Microsoft keeps hiding behind `regedit`. 🚫
- **[LockHunter](https://lockhunter.com/)** — "what process is locking this file?" — and kill it. A very NTFS-grade problem, paid for with a Windows-grade tool. 🚫
- **[f.lux](https://justgetflux.com/)** — color-temperature pioneer (Linux built its own twins: Redshift/Gammastep — but f.lux itself never shipped a Linux build). 🍎

## 🤖 Automation & Workflows

- **[AutoHotkey](https://www.autohotkey.com/)** — the GOAT of desktop scripting: hotkeys, remaps, macros, GUIs, one-liners bordering on mind control. Nearly 25 years old and still *nothing* anywhere matches its ergonomics. 🚫
- **[AutoIt](https://www.autoitscript.com/site/autoit/)** — AHK's slightly grumpier sibling: the automation language behind half of enterprise QA scripting since the 2000s. 🚫
- **[ShareX](https://getsharex.com/)** — screenshot/screen-record with a 45-step pipeline: capture → OCR → upload to S3 → shorten URL → copy link → toast. 🚫
- **[Ditto](https://ditto-cp.sourceforge.io/)** — clipboard manager with SQLite history and P2P clipboard sync. *(Linux side: CopyQ is cross-platform, so it doesn't make the "unique" cut — but Ditto ships no native Linux either.)*
- **[Listary](https://www.listary.com/)** — launcher that famously groks *file dialogs* from inside any app; the esports brain of mid-2000s Windows users. 🚫
- **[Flow Launcher](https://www.flowlauncher.com/)** — plugin-ecosystem launcher, modern successor to Wox. 🚫
- **[Fluent Search](https://fluentsearch.net/)** — search launcher that sees *everything*: files, apps, screens (OCR of your current window!), tasks — with modifier-shortcut chaining. A hidden gem. 🚫
- **[DesktopOK](https://www.softwareok.com/?seite=Freeware/DesktopOK)** — save/restore desktop icon layouts across monitor changes; tiny, eternal, weirdly essential. 🚫

## 🔍 Search & File Management

- **[Everything](https://www.voidtools.com/)** — indexes an entire NTFS volume *instantly* (via the MFT) and finds any filename as you type. One of the two greatest "how is this free?" utilities ever made. 🚫
- **[EverythingToolbar](https://github.com/stnkl/EverythingToolbar)** — embeds Everything into the taskbar/search box. The sweet spot of the Everything fandom. 🚫
- **[Directory Opus](https://www.gpsoft.com.au/)** — dual-pane, multi-tab file manager that can *fully replace* Explorer, refined since Amiga days. 🚫
- **[Total Commander](https://www.ghisler.com/)** — 30 years old, absurdly powerful, keyboard-first. Also on Android/iOS; no Linux or native macOS. 🚫
- **[XYplorer](https://www.xyplorer.com/)** — file manager with a *scripting language* and constant updates for 25 years; the connoisseur's choice. 🚫
- **[dnGrep](https://github.com/dnGrep/dnGrep)** / **[Agent Ransack](https://www.mythicsoft.com/agentransack/)** — GUI grep over file *contents* (regex, preview, filters). Windows has a content-search culture Linux mostly does in the terminal. 🚫
- **[Bulk Rename Utility](https://www.bulkrenameutility.co.uk/)** — GUI rename engine with regex, counters, EXIF dates… and an interface only a 2002 engineer could love. 🚫
- **Duplicate scene** — **[Duplicate Cleaner](https://www.duplicatecleaner.com/)**: dedupe by content *and audio fingerprint*. *(Linux's Czkawka is the twin — see [crosswalk](#️-side-by-side-crosswalk).)* 🚫

## 🎨 Customization & the Windows modding underground

*The scene that treats stock Windows as a base to surgically rebuild.*

- **[Windhawk](https://windhawk.net/)** — a *mod store for Windows itself*: community C++ mods that patch Explorer, taskbar and clock behavior. The closest thing Windows has to a patch ecosystem. 🚫
- **[ExplorerPatcher](https://github.com/valleyofdoom/ExplorerPatcher)** — drag Windows 10's taskbar/Start into Windows 11; one of the community's biggest "undo the redesign" efforts. 🚫
- **[StartAllBack](https://www.startallback.com/)** — fully restores the classic shell on Win11 with style sets; a low-key commercial hit. 🚫
- **[RetroBar](https://github.com/dremin/RetroBar)** — resurrect the Windows 95/XP taskbar *inside* modern Windows. Pure joy. 🚫
- **[TranslucentTB](https://github.com/TranslucentTB/TranslucentTB)** — taskbar transparency even when Windows' own options refuse; a pre-baked ricing starter kit. 🚫
- **[TaskbarX](https://github.com/ChrisAnd1998/TaskbarX)** — center, float and animate taskbar icons — the "dock on Windows" era in one small app. 🚫
- **[WinPaletter](https://github.com/Abdelrhman-AK/WinPaletter)** — deep theming: registry-level colors, classic window borders, boot screen edits. 🚫
- **[Twinkle Tray](https://twinkletray.com/)** — brightness control for *all monitors* (DDC/CI) from a tray icon, with schedules; Linux got comparable tooling only recently. 🚫
- **[WindowTop](https://github.com/gileli121/WindowTop)** — pin any window on top, make it translucent, shrink it into a PiP overlay. 🚫
- **[AltDrag](https://stefansundin.github.io/altdrag/)** — drag/resize windows from anywhere with Alt+click; Linux WMs have done this natively since forever, Windows needed a mod. 🍷
- **[Rainmeter](https://www.rainmeter.net/)** — desktop widgets with a whole skin language: system monitors, launchers, JARVIS anime copilots. The *entire* Windows-rice scene in one download. 🚫
- **[Wallpaper Engine](https://www.wallpaperengine.io/)** — interactive/animated wallpapers with 1M+ Steam Workshop entries; the pinnacle of Steam desktop culture (see [gotchas](#-fuzzy-cases--gotchas) for the KDE hack). 🍷
- **[DisplayFusion](https://www.displayfusion.com/)** — multi-monitor mastery: taskbars per screen, window profiles, custom triggers, wallpaper sets. 🚫
- **[Stardock](https://www.stardock.com/)** (Start11, WindowBlinds, Fences, Groupy, [DeskScapes](https://www.stardock.com/products/deskscapes/)) — a company that has lived for 30 years off the gap between "Windows stock" and "Windows as you want it." 🚫
- **[Klakk](https://tryklakk.com/en/windows/)** — adds mechanical key sounds as you type on a laptop keyboard. Three-day trial, then a one-time purchase. 🍎
- **[AutoDarkMode](https://github.com/AutoDarkMode/Windows-Auto-Night-Mode)** — the community's answer to "why won't Windows just switch themes at sunset?" — so polished it went mainstream. 🚫
- **The `.scr` screensaver format** — a Windows-only artifact: a whole format, marketplace and nostalgia scene (living pipes!) that Linux never had. 🚫

## 💾 Storage, Imaging & Recovery

- **[Rufus](https://rufus.ie)** — the gold-standard bootable-USB tool by pbatard. `dd` gets you close, but Windows-To-Go and advanced persistence options don't exist anywhere else. 🍷
- **[Macrium Reflect](https://www.macrium.com/)** — the imaging/backup gold standard that IT admins swear by; sector-level restore flows Windows-only. 🍎 (& rescue media on Linux)
- **[WinToUSB / Hasleo tools](https://www.easyuefi.com/wintousb/)** — full Windows-To-Go creation; Rufus's heavyweight sibling. 🚫
- **[DMDE](https://dmde.com/)** / **[Recuva](https://www.ccleaner.com/recuva)** — undelete and file-carving tooling, elite-tier on NTFS. 🚫
- **[WizTree](https://antibody-software.com/wiztree/)** / **[WinDirStat](https://windirstat.net/)** / **[SpaceSniffer](http://www.uderzo.it/main_products/space_sniffer/)** — disk-hog visualization (WizTree reads the NTFS MFT directly and is unreasonably fast). 🚫
- **The optical-burning museum** — **[ImgBurn](http://www.imgburn.com/)** / **[CDBurnerXP](https://cdburnerxp.se/)**: a whole culture of ISO/sector-burning utilities the rest of the desktop world simply dissolved. 🚫

## 💬 Communication & Sync

- **[Microsoft Teams](https://www.microsoft.com/microsoft-teams/group-chat-software)** — the corporate default; the "new Teams" ships for Windows/macOS, not Linux (unofficial Electron clients fill the hole). 🍎
- **[Viber Desktop](https://www.viber.com/en/download/)** — hundreds of millions of users, absolutely no Linux client. A classic lock-in story. 🚫
- **[Phone Link](https://www.microsoft.com/windows/sync-your-phone)** — Microsoft's SMS/notification/photo bridge to your Android. *(KDE Connect crossed platforms; this one never did)* 🚫
- **[OneDrive](https://www.microsoft.com/microsoft-365/onedrive/onedrive-for-business)** — an official client. On Linux: rclone scripts and third-party paid apps only. 🍎
- **[Internet Download Manager (IDM)](https://www.internetdownloadmanager.com/)** — the 25-year download-manager king with browser integration and segment-accelerated downloads; never left Windows. 🚫
- **[Mailbird](https://www.getmailbird.com/)** / **[eM Client](https://www.emclient.com/)** — the Windows-native email-client scene (macOS too, for eM Client). 🍎 (eM Client only) 🚫

## 🧑‍💻 Admin, Security & the Modern Core

- **[winget](https://learn.microsoft.com/windows/package-manager/winget/)** — Windows finally got a CLI package manager, and it's still the ecosystem's youngest citizen.
- **[Windows Terminal](https://learn.microsoft.com/windows/terminal/)** — tabs, panes, GPU text, profiles: a modern terminal app that exists solely on Windows. 🍎
- **[SSMS](https://learn.microsoft.com/sql/ssms/download-sql-server-management-studio-ssms)** — SQL Server Management Studio; a whole management GUI an entire industry lives inside. 🍎
- **[Ninite](https://ninite.com/)** — check checkboxes, get a silent installer for 100+ apps. The 2000s web aesthetic *is* the feature. 🚫
- **[KeePass 2.x](https://keepass.info/)** — the classic password manager is Windows-bound (.NET Framework); its cross-platform twin KeePassXC is the one that traveled. 🍷
- **[WinMerge](https://winmerge.org/)** — the classic GUI diff/merge for Windows. *(Meld is cross, so the Linux side never locked this one away.)*
- **[Windows Sandbox](https://learn.microsoft.com/windows/security/application-security/application-isolation/windows-sandbox/)** — a disposable OS instance built into Pro, launched from a Start-menu click. 🚫
- **[Sandboxie-Plus](https://github.com/sandboxie-plus/Sandboxie)** — run any .exe inside a jailed filesystem/process overlay; decades old, open source, still maintained. 🚫
- **PowerShell's Windows-only ecosystem** (snap-ins, WMI modules) — the *language* is cross now; a decade of deep tooling is not.

## 📄 Documents, Reading & PDFs

- **[SumatraPDF](https://www.sumatrapdfreader.org/)** — the beloved ultra-fast PDF/ePub/Comic reader; arguably Windows' most-loved reading app, never ported. 🚫
- **[PDF-XChange Editor](https://www.tracker-software.com/product/pdf-xchange-editor)** — mark-up powerhouse for PDF annotation nerds. 🍷
- **[Scrivener](https://www.literatureandlatte.com/scrivener)** — the long-form writing tool novelists live in. 🍎 🚫

## 🧨 Creative & Professional (the Nuke tier)

*The heavyweights that quietly decide which OS people keep a partition for. All 🚫 unless a macOS note applies.*

- **[Adobe Creative Cloud](https://www.adobe.com/creativecloud.html)** (Photoshop, Illustrator, Premiere…) — the industry itself; the gravitational pull behind half the Windows/macOS workstations on Earth. 🍎
- **Microsoft 365 desktop** (Word/Excel/PowerPoint) — Excel's Power Query + PowerPivot + VBA stack remains unreproducible anywhere; the web app and LibreOffice are comfort blankets. 🍎
- **[Autodesk trio](https://www.autodesk.com/)** (AutoCAD, Revit, 3ds Max) — Revit and 3ds Max barely exist outside Windows; AutoCAD tolerates macOS grudgingly. The AEC industry is chained to Windows because of these. 🚫
- **[SolidWorks](https://www.solidworks.com/)** — mechanical engineering's default language; Windows-only, period. 🚫
- **[Affinity Suite](https://affinity.serif.com/)** (Photo, Designer, Publisher) — the "Adobe escape hatch." Turns out the escape hatch requires Windows/macOS. 🍎 *(⚠️ Linux version has been teased for years — still never shipped)*
- **[CorelDRAW](https://www.coreldraw.com/)** — 35+ years strong; sign makers sleep inside it. 🍎
- **VEGAS Pro** — the NLE that survived a thousand corporate mergers. 🚫
- **DAW cluster** (Ableton Live, FL Studio, Studio One, Pro Tools) — four flagship DAWs, zero Linux builds. Add the surrounding **VST plugin economy** — thousands of commercial plugins shipping zero Linux installers — and you get the single strongest gravity well in this catalog. 🍎 *(⚠️ Image-Line has teased a native FL Studio Linux port for years — never shipped)*
- **[PaintTool SAI](https://www.systemax.jp/en/sai/)** — a tiny paint app that did more with 2 GB of RAM than modern GPU-shaded monsters; the ancestral home of anime art. 🚫
- **[Paint.NET](https://www.getpaint.net/)** — "Photoshop but it opens in 2 seconds." 🍷
- **[Notepad++](https://notepad-plus-plus.org/)** — the most-installed editor on Earth. 🍷 *(an unofficial Wine-packaged Snap exists; natively, Kate and Geany are the twins)*

## 🎧 Media & Entertainment

- **[MPC-HC](https://github.com/clsid2/mpc-hc/)** / **[PotPlayer](https://potplayer.daum.net/)** — DirectShow-era video players with endless filter chains (madVR etc.). The very Windows way to watch video. 🍷 (mpv is the spiritual twin)
- **[MusicBee](https://www.getmusicbee.com/)** — a music library manager that is secretly three apps in one, free. ⚠️ *(no native Linux build; long-requested)*
- **[foobar2000](https://www.foobar2000.org/)** — legendary modular audio player; the component ecosystem is what makes it un-copyable. ⚠️ *(v2 ships macOS; the decades of plugins come only with Windows)*
- **[Plexamp](https://plex.tv/plexamp)** — the enthusiast's music streamer for your own library. 🍎 (mobile apps too; no Linux desktop build)
- **[MediaMonkey](https://www.mediamonkey.com/)** — mainframe-grade media library manager. 🚫

## 🎮 Gaming, GPU suites & the RGB tax

- **Xbox app / PC Game Pass** — arguably the best catalog in gaming; no Linux client. The true weapon keeping dual-boot alive. 🚫
- **[GOG Galaxy 2.0](https://www.gog.com/galaxy)** — the game-library *aggregator* promise. 🍎 🚫
- **Battle.net / EA App / Ubisoft Connect / Epic Games Store** — every single one: no native Linux build. Proton runs the *games*; the launchers stay Windows. 🚫
- **[MSI Afterburner](https://www.msi.com/Landing/afterburner)** — the universal GPU overclocking standard, plus the RTSS frame limiter/overlay; 15 years strong. 🚫
- **GPU vendor suites** — **[NVIDIA App](https://www.nvidia.com/en-us/software/nvidia-app/)**, **AMD Adrenalin**, **Intel Graphics Command Center**: driver updates, per-game profiles, recorders in one console. Linux gets `nvidia-settings` and smaller panels instead — the full experience never crosses. 🚫
- **The RGB tax** — **[Razer Synapse](https://www.razer.com/synapse)** / **[Corsair iCUE](https://www.corsair.com/us/en/icue)** / **[SteelSeries GG](https://steelseries.com/gg)**: every peripheral vendor ships a Windows-only mega-suite. *(OpenRGB is the cross-platform rebellion — see [crosswalk](#️-side-by-side-crosswalk).)* 🚫
- **[FanControl](https://getfancontrol.com/)** — absurdly complete fan-curve manager. *(CoolerControl is its Linux twin — see [crosswalk](#️-side-by-side-crosswalk).)* 🚫
- **[WeMod](https://wemod.com/)** — game trainers/cheats manager; Windows-only by design. 🚫
- **[Roblox Studio](https://www.roblox.com/create)** — the most-used game engine on Earth by user count. Windows-only; ironic given its audience runs everything. 🍎

---

# 🐧 Linux-only (no native Windows build)

## 🪟 Tiling WMs & the ricing stack

*This section isn't "apps" — it's an entire desktop philosophy with zero Windows equivalent (FancyZones is the toy-grade version).*

- **[Hyprland](https://hyprland.org/)** — Wayland compositor with animations so slick that people install Linux *for it*. 🚫
- **[i3](https://i3wm.org/)** / **[Sway](https://swaywm.org/)** / **[dwm](https://dwm.suckless.org/)** / **[river](https://codeberg.org/river/river)** / **[niri](https://github.com/YaLTeR/niri)** — the tiling spectrum, from "config file is the UI" to "scrollable columns of windows."
- **[Conky](https://github.com/brndnmtthws/conky)** — scriptable system monitor drawn straight onto your desktop; predates some of its users. 🚫
- **[Waybar](https://github.com/Alexays/Waybar)** / **[Polybar](https://polybar.github.io/)** / **[Eww](https://github.com/elkowar/eww)** — status bars & widgets as first-class ricing real estate (in Eww you *write the UI language* of your bar). 🚫
- **[Ags](https://github.com/aylur/ags)** / **[Quickshell](https://quickshell.outfoxxed.me/)** — full desktop *shells* written in JavaScript/QML; rice at the framework level, build your own bar + widget + launcher in one file. 🚫
- **[picom](https://github.com/yshui/picom)** — the compositor that adds shadows, blur and transparency; a decade-plus of pixel-shader craftsmanship. 🚫
- **[GNOME Shell Extensions](https://extensions.gnome.org/)** / **KDE Plasma Widgets + KRunner** — the desktop *itself* is scriptable; no comparable extension store exists for Windows (Windhawk is the puny cousin — see [crosswalk](#️-side-by-side-crosswalk)). 🚫

## 🚀 Launchers, Multiplexers & Workflows

- **[rofi](https://github.com/davatorium/rofi)** / **[fuzzel](https://codeberg.org/dnkl/fuzzel)** / **[dmenu](https://tools.suckless.org/dmenu/)** — launchers woven into the WM, pipe-friendly, scriptable. 🚫
- **[Ulauncher](https://ulauncher.io/)** / **[Albert](https://albertlauncher.github.io/)** — Spotlight clones with plugin ecosystems, Linux flavor. 🚫
- **[tmux](https://github.com/tmux/tmux)** / **[Zellij](https://zellij.dev/)** — terminal multiplexers: sessions that survive death itself, split panes, SSH teleports. There is *no Windows-native tmux*. 🚫
- **[xdotool](https://github.com/jordansissel/xdotool)** / **[ydotool](https://github.com/ReimuNotMoe/ydotool)** / **[wtype](https://github.com/atx/wtype)** — synthetic keyboard/mouse injection primitives; AHK's "assembly of automation." 🚫
- **[Guake](http://guake-project.org/)** / **[Yakuake](https://apps.kde.org/yakuake/)** / **[Tilix](https://gnunn1.github.io/tilix-web/)** — the dropdown/Quake terminal dynasty (Windows Terminal later cloned it; the originals are Linux-only). 🚫
- **[dunst](https://dunst-project.org/)** / **[mako](https://github.com/emersion/mako)** — scriptable notification daemons whose output *is* your workflow. 🚫

## 🛠️ Wayland plumbing (the new desktop kernel-space)

*A toolkit layer Windows has no analog for — compositing, capture and locking rebuilt as composable utilities.*

- **[grim](https://git.sr.ht/~emersion/grim) + [slurp](https://git.sr.ht/~emersion/slurp)** — screenshot a region or window via CLI selection tool. Screenshot infrastructure as *pipeable commands*. 🚫
- **[swappy](https://github.com/jtheoof/swappy)** — instant annotate/blur editor for those grim captures. 🚫
- **[wl-clipboard](https://github.com/bugaevc/wl-clipboard)** (`wl-copy`/`wl-paste`) — your clipboard as a Unix pipe. `cat report.md | wl-copy` ends the debate. 🚫
- **[wf-recorder](https://github.com/ammen99/wf-recorder)** — efficient Wayland screen recording straight to video, from the command line. 🚫
- **[GPU Screen Recorder](https://flathub.org/apps/com.dec05eba.gpu_screen_recorder)** — ShadowPlay-class replay-buffer recording that only encodes when something happens; landed on Steam like a native game. 🚫
- **[Kooha](https://github.com/SeaDve/Kooha)** — screen recorder with the austerity of a meditation app. 🚫
- **[swaylock](https://github.com/swaywm/swaylock)** / **[hyprlock](https://github.com/hyprwm/hyprlock)** + **[hypridle](https://github.com/hyprwm/hypridle)** (+ [wlogout](https://github.com/ArtsyMacaw/w_logout)) — lock & session management as config files, blur and clock included. 🚫
- **[hyprpaper](https://github.com/hyprwm/hyprpaper)** / **[swww](https://github.com/LGFae/swww)** — wallpaper daemons (swww does animated GIFs — the poor man's Wallpaper Engine core). 🚫
- **[foot](https://codeberg.org/dnkl/foot)** — a Wayland-native terminal so fast and minimal it became the reference for the whole foot-fam subculture. 🚫

## 🧰 System, Storage & Power

- **[GParted](https://gparted.org/)** — the partitioning legend; Windows' Disk Management quietly weeps into the void. 🍷 *(its Live ISO handles Windows disks too — the irony is free)*
- **[Timeshift](https://github.com/teejee2008/timeshift)** — system snapshots with boot-time restore menus; the seatbelt of distrohopping. 🚫
- **[Snapper](https://github.com/openSUSE/snapper)** + btrfs — snapshot diffs against your past self as a *core OS feature*. 🚫
- **[BorgBackup](https://www.borgbackup.org/)** + **[Vorta](https://vorta.borgbase.com/)** / **[Pika Backup](https://apps.gnome.org/PikaBackup/)** — deduplicating, encrypted, mountable backup archives; the Borg-verse of backup culture (Windows' defaults are vendor SaaS instead). 🍎 (Vorta & Pika also build for macOS) 🚫
- **[Czkawka](https://github.com/qarmin/czkawka)** — absurdly fast duplicate finder (content, audio, similar images via neural nets), Rust-built. ⚠️ *(recently grew Windows builds — borderline, pride intact)*
- **[TLP](https://linrunner.de/tlp/)** / **[auto-cpufreq](https://github.com/AdnanHodzic/auto-cpufreq)** — laptop power tuning whose documentation has better prose than most novels. 🚫
- **[powertop](https://github.com/fenrus75/powertop)** — Intel's power-audit tool that tells you exactly which device is drinking your battery. 🚫
- **[sysstat (sar/iostat)](https://github.com/sysstat/sysstat)** / **[iotop](https://github.com/Tomas-M/iotop)** — UNIX performance forensics going back decades. 🚫
- **[rsync](https://rsync.samba.org/)** — Windows ships robocopy; the world ships rsync. Still the Shakespeare of file synchronization. 🍷

## 🎚️ Audio & the PipeWire kingdom

*The category where Linux quietly overtook Windows.*

- **[PipeWire patchbays](https://pipewire.org/)** — [qpwgraph](https://gitlab.freedesktop.org/rncbc/qpwgraph) / [Helvum](https://gitlab.freedesktop.org/pipewire/helvum): a drag-and-drop audio routing graph across every app. Windows charges money for this (VoiceMeeter, VB-Cable); Linux distros ship it. 🚫
- **[EasyEffects](https://github.com/wwmm/easyeffects)** — per-app EQ/compressor/limiter chains, convolver with impulse-response files — your browser's output goes through studio DSP. 🚫
- **[NoiseTorch](https://github.com/lawl/NoiseTorch)** — real-time RNNoise microphone suppression, loaded system-wide with one click. The silent hero of every remote call. 🚫

## 🎛️ Hardware control Linux got for free

- **[LACT](https://github.com/ilya-zlobintsev/LACT)** — GPU control panel (clocks, fans, power limit, VBIOS info) for AMD/NVIDIA/Intel. Afterburner never crossed over. 🚫
- **[CoolerControl](https://gitlab.com/coolercontrol/coolercontrol/)** — fan curves for CPU, GPUs and liquid coolers across vendors. *(twin of FanControl above — each refuses to cross the aisle)* 🚫
- **[Solaar](https://github.com/pwr-Solaar/Solaar)** — Logitech Unifying receiver management: pairing, battery, firmware. Better at it than Logi Options+. 🚫
- **[Piper](https://github.com/libratbag/piper)** ([libratbag](https://github.com/libratbag/libratbag)) — open-source button/DPI profiles for gaming mice — a rebuke to per-vendor bloatware. 🚫
- **[OpenRGB](https://openrgb.org/)** — control *all* your RGB across brands in one neutral app — the rebellion against the [RGB tax](#-gaming-gpu-suites--the-rgb-tax) above.
- **[brightnessctl](https://github.com/Hummer12007/brightnessctl)** / **[ddcutil](https://www.ddcutil.com/)** — laptop backlight and external-monitor brightness/power as plain CLI commands. *(Twinkle Tray is the Windows counterpart)* 🚫
- **[Touchégg](https://github.com/JoseExposito/touchegg)** — multi-touch gestures bound to window actions; your trackpad learns meaning. 🚫
- **[Variety](https://github.com/varietywalls/variety)** — wallpaper switching as a hobby: auto-change, Reddit/wallhaven sources, dark/light matching — the unkillable ancestor of Wallpaper Engine. 🚫

## ⌨️ Input methods & accessibility

- **[fcitx5](https://github.com/fcitx/fcitx5)** / **[IBus](https://github.com/ibus/ibus)** — the CJK/multi-language input dynasty: engine + add-on architecture that Windows' built-in IMEs never matched in flexibility. 🚫
- **[Orca](https://help.gnome.org/users/orca/stable/)** — the screen reader of the Linux desktop, built into GNOME. Accessibility as a native, first-class citizen. 🚫
- **[GNOME Tweaks](https://gitlab.gnome.org/GNOME/gnome-tweaks)** — the *other* settings panel: fonts, titlebars, animations, extensions management. 🚫

## 📖 Reading, Documents & Reference

- **[Papers](https://apps.gnome.org/Papers/)** — GNOME's new PDF reader (Evince's successor), with a design language journals will copy in five years. 🚫
- **[Foliate](https://github.com/johnfactotum/foliate)** — the ebook reader that made Kindle hardware look retro (epub, mobi, annotations, OPDS). 🚫
- **[Zathura](https://git.pwmt.org/pwmt/zathura)** — Vi-keys PDF/PostScript reader; document viewing as a keyboard dance. 🚫
- *Asymmetry note: this domain is Windows-tilted overall — see [Communication](#-communication-the-honest-asymmetry) below.*

## 💬 Communication, the honest asymmetry

*This axis mostly locks Linux **out**, not the other way: Teams, Viber and QQ keep their native homes on Windows/macOS. Linux's real "unique app" here is a philosophy:*

- **[Fractal](https://apps.gnome.org/Fractal/)** — GNOME's Matrix client; the flagship of the "protocol over app" counterattack. 🚫
- **[Nheko](https://github.com/Nheko-Reborn/nheko)** — a native-feeling Matrix client with E2EE that plays *nicely with everything*. ⚠️ *(CI builds unofficial Windows binaries)*
- **Federated, open-protocol messengers** (Matrix/XMPP) as a desktop culture: several native clients, zero Windows-side equivalents that take federation seriously.

## 🎮 Linux gaming command center

- **[Lutris](https://lutris.net/)** — one launcher for everything: native games, emulators, GOG/Epic/Ubisoft imports and hundreds of community "install scripts." 🚫
- **[Bottles](https://usebottles.com/)** — manage Wine prefixes like a civilized person: environment presets, dependency installers, versioned runners. 🚫
- **[Gamescope](https://github.com/ValveSoftware/gamescope)** — Valve's micro-compositor: the tech beneath the Steam Deck, ready to wrap any game on your desktop. 🚫
- **[GOverlay](https://github.com/benjamimgois/goverlay)** — config front-end for MangoHud overlays and controller mapping, ricing your frame counter. 🚫
- **[ProtonUp-Qt](https://github.com/DavidoTek/ProtonUp-Qt)** — keeps your Proton/Wine/DXVK builds current across Steam, Lutris and SteamTinkerLaunch. 🚫

## 📦 Package Management & Sandboxing

- **apt / pacman / dnf + the AUR** ([yay](https://github.com/Jguer/yay), [paru](https://github.com/Morganamilo/paru)) — *every package, one command.* winget/scoop exist, but nothing matches an AUR of ~50,000 community-maintained PKGBUILDs.
- **[Nix / Nixpkgs + Home Manager](https://nixos.org/)** — declarative, reproducible, atomic package management as a religion. 🍎 *(works on macOS too; no native Windows)* 🚫
- **AppImage** — single-file portable apps that *integrate themselves into menus* (Windows had portable .exe for decades but never the integration). 🍷
- **[Flatseal](https://github.com/tchx84/Flatseal)** — GUI permissions manager for Flatpaks: UAC, but with an actual config surface. 🚫
- **[Firejail](https://firejail.wordpress.com/)** / **[Bubblewrap](https://github.com/containers/bubblewrap)** — sandbox every .desktop with one flag. 🚫
- **[Distrobox](https://github.com/89luca89/distrobox)** — any distro's userland inside your host, integrated seamlessly. 🚫

## 🌱 GNOME / GTK app ecosystem

*Polished, opinionated, integration-obsessed apps that are built Linux-first and usually stay that way.*

- **[NewsFlash](https://gitlab.com/news_flash/news_flash_gtk)** — an RSS reader that embarrasses most paid competitors. 🚫
- **[Tuba](https://tuba.pages.freedesktop.org/tuba/)** — a Mastodon client as a chiseled GTK object. 🚫
- **[Fragments](https://apps.gnome.org/Fragments/)** — BitTorrent with the polish of a paid app. 🚫
- **[Celluloid](https://celluloid-player.github.io/)** — mpv, wearing a nice suit. 🚫
- **[Loupe](https://apps.gnome.org/Loupe/)** / **[Decibels](https://apps.gnome.org/Decibels/)** — GNOME's new-generation core apps; a whole design generation you can't carry across. 🚫

---

# 🌉 The Android bridge (both sides made it, only one side kept it)

*Both OSes wanted Android apps on the desktop. One story ended; the other didn't.*

- **Windows flavor — the emulator industry:** **[BlueStacks](https://www.bluestacks.com/)**, **[LDPlayer](https://www.ldplayer.net/)**, **[MuMu Player](https://mumu.163.com/)**: polished Android emulators for gaming, with tuned inputs, multi-instance, macro recorders. 🍎 (some ship macOS) 🚫 on Linux
- **Linux flavor — the container approach:** **[Waydroid](https://waydro.id/)** — a full Android system in an LXC container, apps in *real* windows on your desktop. Windows' official answer, the Windows Subsystem for Android, was discontinued — while this one lives. 🚫

---

# ⚖️ Side-by-side crosswalk

**Windows app → closest Linux app** (sometimes diagonal, sometimes emotionally inaccurate). Rows are loosely grouped by domain so you can jump.

*Files, search & admin:*

| Windows | Linux twin | Sincerity |
|---|---|---|
| Everything | [FSearch](https://github.com/cboxdoerfer/fsearch), `locate`, Albert | No NTFS-MFT shortcut on ext4; close, not instant |
| AutoHotkey / AutoIt | xdotool + ydotool + shell scripts | Nothing reaches AHK's ergonomics |
| Ditto | CopyQ *(cross-platform — both sides win)* | 😊 |
| ShareX | Flameshot *(cross!)* + grim/slurp + GPU Screen Recorder | ShareX's pipeline workflow is unmatched |
| Total Commander / DirOpus / XYplorer | Double Commander *(cross)*, Krusader, Yazi | fine twins |
| Bulk scene / duplicate hunters | Czkawka *(recently cross → ⚠️)* | both excellent |
| dnGrep / Agent Ransack | Recoll *(ships Windows builds!)*, ripgrep in the shell | Windows kept the GUI; Linux kept the CLI |
| WinMerge | Meld *(cross!)* | diff tools never locked in |
| Bulk Rename Utility | ...pattern tools, `$` and prayers | the GUI is uniquely Windows |
| Macrium Reflect | Timeshift + Borg/Vorta | imaging-vs-snapshot philosophy split |
| WizTree / WinDirStat | ncdu / gdu / duc | Linux lacks the MFT trick; these scan trees |
| Rufus / WinToUSB | Ventoy *(cross)*, balenaEtcher, plain `dd` | Rufus's Windows-To-Go is alone |
| ImgBurn / CDBurnerXP | *(no optical-burn scene; `wodim`, museums only)* | the genre dissolved on Linux |
| Windows Sandbox | systemd-nspawn, Distrobox, firejail | Linux has more flavors; none as turnkey |
| Sandboxie | Firejail + Bubblewrap | firejail is the grumpy old twin |
| Process Monitor | strace, atop, bpftrace, fatrace | ProcMon's timeline forensics is uniquely Windows |
| KeePass 2.x | KeePassXC *(cross!)* | the classic stayed home; XC traveled |
| SSMS | DBeaver *(cross)* | DBeaver is broader; SSMS is deeper |
| winget / Windows Terminal | the distro paradigm / foot | one is a late bloomer; the other just *is* |
| Ninite | the giant distro repository | Repos *are* Ninite, built-in |
| Twinkle Tray | brightnessctl + ddcutil | same superpower, opposite packaging |
| SumatraPDF | Papers, Zathura, Foliate | Linux's readers are prettier; Sumatra is *faster* |
| Notepad++ | Kate, Geany | Fine twins; the plugin scene stays in Wine-land |

*Desktop culture & creative:*

| Windows | Linux twin | Sincerity |
|---|---|---|
| Listary / PowerToys Run / Fluent Search | rofi / fuzzel / Ulauncher | rofi runs deeper; Listary's file-dialog magic and Fluent's OCR are unique |
| Rainmeter | Conky / Eww | Windows has the prettiest configs; Linux's run deeper |
| Windhawk / ExplorerPatcher | GNOME Shell Extensions / Ags | Windows modders binary-patch; GNOME mods are sanctioned |
| Wallpaper Engine | catsout's [KDE plugin](https://github.com/catsout/wallpaper-engine-kde-plugin) + swww | Renders real WE wallpapers on Plasma; swww animates the rest |
| Paint.NET | Pinta *(cross!)* | Pinta is literally Paint.NET-inspired |
| PDF-XChange | Papers + GNOME/Okular mark-up | annotation workflows 50/50 |
| Scrivener | *(nothing close)* | authors keep one OS booted for it |
| VST plugin economy | Yabridge *(bridge, not native)* | the great unfinished port 🍷 |
| MusicBee / foobar2000 | Strawberry, Quod Libet, deadbeef, mpd | plugins-vs-libraries: a 50/50 draw |
| Plexamp | mpd + clients | nobody's really won yet |
| MPC-HC / PotPlayer | mpv *(cross!)* | mpv is the player; the filter-chain *culture* stayed |
| Windows Terminal Quake mode | Guake / Yakuake | the originals are heavier or hipper |

*Hardware, gaming & the vendor world:*

| Windows | Linux twin | Sincerity |
|---|---|---|
| MSI Afterburner / NVIDIA App / Adrenalin | LACT + MangoHud + nvtop | Linux wins on AMD; NVIDIA parity is partial |
| FanControl | CoolerControl | true twins; both refuse to cross |
| Razer Synapse / iCUE / GG | Piper, Solaar, OpenRGB *(cross!)* | OpenRGB is the rebellion, not the twin |
| BlueStacks / LDPlayer | Waydroid | Windows emulates harder; Linux containers truer |
| Xbox Game Pass | *(nothing)* | 🚫 |

*Communication & cloud-life:*

| Windows | Linux twin | Sincerity |
|---|---|---|
| Microsoft Teams | teams-for-linux *(unofficial Electron)* | the workaround tax, monthly |
| Viber / QQ | *(nothing)* | 🚫 pure lock-in |
| Phone Link | KDE Connect *(cross!)* | KDE Connect crossed; Phone Link never did |
| OneDrive | rclone *(cross)*, Insync *(paid)* | unofficiality as a lifestyle |
| Mailbird / eM Client | Evolution, Betterbird, Geary | meh on both sides 😅 |
| IDM | aria2 + browser extensions | power is there; polish is not |

---

# 🔀 Fuzzy cases & gotchas

- **KDE Connect is no longer exclusive.** It ships official Windows builds — a rare port success story. Its GNOME wing GSConnect still is Linux-only. The reverse asymmetry: Microsoft's Phone Link never left Windows.
- **Wallpaper Engine on KDE.** The [catsout plugin](https://github.com/catsout/wallpaper-engine-kde-plugin) renders actual Wallpaper Engine wallpapers inside Plasma — but you need the Steam purchase, playback is rough, and the *editor* remains Windows-only. Half-unique on each side.
- **Btop, MangoHud, Flameshot, CopyQ, ripgrep-all** — famous "Linux tools" that quietly ship Windows builds. Never file them as Linux-only. *(btop even has a full native Windows port; nobody believes it either.)*
- **Czkawka** grew Windows builds recently — a rare reverse refugee; listed with ⚠️ above.
- **Cheat Engine ships an official Linux version.** Nobody believes this either. Check before adding it anywhere.
- **Heroic Games Launcher** ships Windows builds too — the "Linux launcher" label is a misnomer now.
- **KDE apps** (Okular, Kate, Gwenview…) mostly ship Windows builds of varying quality. Before filing any KDE/Qt app as Linux-exclusive, check KDE's download page first.
- **Open-source messengers rarely stay exclusive.** Gajim, Pidgin, WeeChat all ship Windows builds too — that's why the Communication section files them as context, not entries.
- **osu!**: the *stable* client is Windows-only; *osu!lazer* is cross-platform. Same game, split taxonomy — the exact reason this catalog needs rules.
- **WeChat crossed** — official native Linux builds arrived after decades of Windows-only lock-in. Viber, QQ and Teams have not followed (yet).
- **Ghostty** — the hot cross terminal… cross between Linux and macOS only; a Windows build is still pending. Don't list it as cross yet. ⚠️
- **CLIP STUDIO PAINT** has a Linux channel… via specific Japanese partner distribution only. Half-exclusive; lives here, not in the main lists.
- **WSA (Windows Subsystem for Android)** was officially discontinued — meanwhile Linux's Waydroid thrives. Fun inversion for [the Android bridge](#-the-android-bridge-both-sides-made-it-only-one-side-kept-it) above.
- **OBS, Blender, Krita, Kdenlive, VLC, mpv, Meld** — cross-platform legends. People constantly *believe* they're single-OS; that's how strong the cultural branding is.
- **Espanso** is written in Rust and ships on Windows too — but its community ecosystem lives overwhelmingly on Linux/macOS. Border-case listing.
- **"Runs great in Wine" does not equal available.** Paint.NET, MusicBee, MPC-HC and Wallpaper Engine all run decently under Wine/Proton — the catalog rule is official *native* builds only.
- **Yabridge** bridges Windows VST2/3 plugins into Linux hosts — proof of demand, not of availability. Listed in the crosswalk as 🍷.
- **SVP (SmoothVideo Project)** used to be Windows-only, then shipped a Linux version. Someone's PR here would have quietly rotted — verify such claims before submitting duplicates!

---

# 🤝 Contributing

1. **Native-only rule:** no official *polished* native build for the other OS. Wine wrappers, Snap-of-Wine, community ports, and "`apt install` works inside WSL" don't count as availability.
2. **Check first:** KDE apps, Electron apps, Rust/Tauri apps increasingly ship cross-builds silently. A five-minute check prevents today's embarrassment.
3. Prefer apps with a real userbase (or a legendary one).
4. One hook per app (≤ 2 lines), with a link.
5. ⚠️ items need a one-line note explaining *why* they're ambiguous.
6. 🍎 macOS availability is noted, not disqualifying — the axis is "no Linux build" / "no Windows build."

**Future section ideas:** "Dead but immortal" (Winamp, MilkDrop, Compiz), "Terminal-only all-stars," and "software whose existence built the other OS's community" (Wine ↔ Proton, Samba, Cygwin).
