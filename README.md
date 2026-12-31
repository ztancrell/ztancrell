![Banner](imgs/channels4_banner.jpg)

Mostly Linux stuff. I like Openbox and a minimal desktop, so I stayed on X11 instead of moving to Wayland. Then I figured I could use AI to find bugs and security flaws in XLibre, Openbox and the rest of my stack, and patch them myself. Projects that accept AI-assisted patches get the fix. The rest get a report once I've confirmed the flaw.

I also hack on Darling so macOS apps run on Linux, and reverse engineer old PC games into readable C++.

Each project below has a tag (entries under New are not tagged yet):
- *By hand*: I wrote it myself.
- *AI-assisted*: I direct, test and ship; AI helps with the work.
- *By hand, AI-improved*: I wrote it by hand, then used AI to improve it.

## Resume
[**View my resume**](https://ztancrell.github.io/resume/) ([source](https://github.com/ztancrell/resume)), or copy the link:

```
https://ztancrell.github.io/resume/
```

## Highlights
- **19 merged upstream PRs**, mostly in XLibre and Darling: X server, kernel layer and system libraries ([table below](#upstream)).
- **My own X11 desktop stack:** [homestead](https://github.com/ztancrell/homestead), my patched XLibre server, drivers, window manager and panel, built from source and running daily on Artix.
- **[The 70-Watt Ceiling](https://ztancrell.github.io/mbp16-power-findings/):** why a 2019 16" MacBook Pro cuts power in games under Boot Camp, and what fixes it.
- **[FNV ENB Cleaner](https://www.nexusmods.com/newvegas/mods/82106):** a PowerShell tool I wrote by hand, with 3k unique downloads.

## Upstream
**19 merged PRs**, plus one sync merge, in [XLibre](https://github.com/X11Libre/xserver), [VibeDarling](https://github.com/VibeDarling) (an active fork of [Darling](https://github.com/darlinghq/darling)), [darling-lol](https://github.com/lucannez64/darling-lol) and [MS2Godot](https://github.com/riyukuro/MS2Godot).

| Project | What I fixed | PRs |
|---|---|---|
| XLibre xserver | Log messages get a real `syslog()` priority | [#4023](https://github.com/X11Libre/xserver/pull/4023) merged; backports to 25.0, 25.1 and 25.2 ([#4463](https://github.com/X11Libre/xserver/pull/4463), [#4465](https://github.com/X11Libre/xserver/pull/4465), [#4464](https://github.com/X11Libre/xserver/pull/4464)) merged |
| XLibre xserver | Present: vblank aborts go to the screen that owns the CRTC | [#4229](https://github.com/X11Libre/xserver/pull/4229) merged; backports to 25.0, 25.1 and 25.2 ([#4244](https://github.com/X11Libre/xserver/pull/4244), [#4243](https://github.com/X11Libre/xserver/pull/4243), [#4242](https://github.com/X11Libre/xserver/pull/4242)) merged |
| XLibre xserver | Byte-swapped clients get correctly swapped `DevicePropertyNotify` events | [#4024](https://github.com/X11Libre/xserver/pull/4024) merged |
| darling | `exp10` and `exp10f` no longer call themselves forever | [#1093](https://github.com/VibeDarling/darling/pull/1093) merged; [#1250](https://github.com/VibeDarling/darling/pull/1250) sync merge |
| darling-xnu | `os_unfair_lock` lock/unlock are no longer empty | [#62](https://github.com/VibeDarling/darling-xnu/pull/62) merged |
| darling-Libsystem | After `fork()`, the child resets the kqueue layer before the app's handlers run | [#3](https://github.com/VibeDarling/darling-Libsystem/pull/3) merged |
| darling-Libinfo | Each DNS query gets its own resolver state | [#1](https://github.com/VibeDarling/darling-Libinfo/pull/1) merged |
| darling-lol | League client: sign-in and file-dialog crashes, region codes, per-host hardware IDs, display size, scroller style | [5 merged](https://github.com/lucannez64/darling-lol/pulls?q=is%3Apr+is%3Amerged+author%3Aztancrell) |
| CachyOS scx-manager | Warn when `scx_tickless` is applied without `nohz_full` | [#32](https://github.com/CachyOS/scx-manager/pull/32) open |
| CachyOS-PKGBUILDS | `scx-manager-git` builds with the stable Rust toolchain | [#2122](https://github.com/CachyOS/CachyOS-PKGBUILDS/pull/2122) open |
| MS2Godot | Shimmer: the near test reads the watcher's own transform | [#117](https://github.com/riyukuro/MS2Godot/pull/117) merged |
| Maple2 | Walking NPCs no longer play their walk animation at movement speed | [#700](https://github.com/MS2Community/Maple2/pull/700) open |

## Skills
- **Wrote by hand:** ![AutoHotkey](https://img.shields.io/badge/AutoHotkey-green?logo=autohotkey&style=flat-square) ![PowerShell](https://img.shields.io/badge/PowerShell-blue?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIzIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiIGQ9Ik00IDVsOCA3LTggN00xMyAxOWg4Ii8+PC9zdmc+&style=flat-square) ![Bash](https://img.shields.io/badge/Bash-grey?logo=gnubash&style=flat-square) ![CSS](https://img.shields.io/badge/CSS-orange?logo=css&style=flat-square) ![C++](https://img.shields.io/badge/C++-black?logo=cplusplus&style=flat-square) ![Python](https://img.shields.io/badge/Python-blue?logo=python&style=flat-square) ![C#](https://img.shields.io/badge/C%23-purple?logo=dotnet&style=flat-square) ![Java](https://img.shields.io/badge/Java-red?logo=openjdk&style=flat-square)
- **Worked in with AI (I direct, test and ship):** ![C](https://img.shields.io/badge/C-grey?logo=c&style=flat-square) ![Rust](https://img.shields.io/badge/Rust-black?logo=rust&style=flat-square) ![Objective-C](https://img.shields.io/badge/Objective--C-blue?logo=apple&style=flat-square) ![Java](https://img.shields.io/badge/Java-red?logo=openjdk&style=flat-square) ![Perl](https://img.shields.io/badge/Perl-blue?logo=perl&style=flat-square) ![Lua](https://img.shields.io/badge/Lua-darkblue?logo=lua&style=flat-square)
- **Tools:** ![Linux](https://img.shields.io/badge/Linux-orange?logo=linux&style=flat-square) ![Windows](https://img.shields.io/badge/Windows-blue?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0wIDBoMTF2MTFIMHpNMTMgMGgxMXYxMUgxM3pNMCAxM2gxMXYxMUgwek0xMyAxM2gxMXYxMUgxM3oiLz48L3N2Zz4=&style=flat-square) ![macOS](https://img.shields.io/badge/macOS-black?logo=apple&style=flat-square) ![Git](https://img.shields.io/badge/Git-red?logo=git&style=flat-square) ![X11](https://img.shields.io/badge/X11-grey?logo=xdotorg&style=flat-square) ![AI-assisted](https://img.shields.io/badge/AI--assisted-blueviolet?style=flat-square)

<details>
<summary><b>All projects</b></summary>

## Projects

### Linux & desktop
- [**homestead**](https://github.com/ztancrell/homestead) `Shell` *AI-assisted*: my patched X11 desktop stack, built from source and running daily on Artix Linux (OpenRC).
  - [**xserver**](https://github.com/ztancrell/xserver) `C` *AI-assisted*: my fork of the [XLibre](https://github.com/X11Libre/xserver) X server (see [Upstream](#upstream)).
    - [**xf86-input-libinput**](https://github.com/ztancrell/xf86-input-libinput) `C` *AI-assisted*: its libinput input driver.
    - [**xf86-video-amdgpu**](https://github.com/ztancrell/xf86-video-amdgpu) `C` *AI-assisted*: its AMDGPU video driver.
  - [**openbox-patchwork**](https://github.com/ztancrell/openbox-patchwork) `C` *AI-assisted*: an Openbox fork focused on stability, compatibility and hardening.
  - [**fastcompmgr**](https://github.com/ztancrell/fastcompmgr) `C` *AI-assisted*: my fork of a fast compositor for X11.
  - [**tint2**](https://github.com/ztancrell/tint2) `C` *AI-assisted*: my spin of the [tint2](https://gitlab.com/o9000/tint2) panel.
- [**zpt-artix**](https://github.com/ztancrell/zpt-artix) `Shell` *AI-assisted*: my own Artix (OpenRC) setup: a local pacman repo with CachyOS gaming improvements, OpenRC scripts and my homestead X stack.
- [**scx-manager**](https://github.com/ztancrell/scx-manager) `C++/CMake` *AI-assisted*: my fork of [CachyOS's scx-manager](https://github.com/CachyOS/scx-manager), a GUI for managing sched-ext CPU schedulers (see [Upstream](#upstream)).
- **dotfiles** `Shell` *AI-assisted*: my dotfiles. Private for now.
- [**DNS-TLS Relay**](https://github.com/ztancrell/dns-tls-relay) `Python/Bash` *AI-assisted*: a fork of [DOWRIGHTTV's DNS-TLS Relay](https://github.com/DOWRIGHTTV/dns-tls-relay) that adds color output and a setup script.
- [**dns-tls-relay-assistant**](https://github.com/ztancrell/dns-tls-relay-assistant) `Shell` *by hand, AI-improved*: a script that makes DOWRIGHTTV's DNS-TLS Relay (a privacy proxy) easy to set up and run.

### Multi-PC & Boot Camp
- [**synergy-tools**](https://github.com/ztancrell/synergy-tools) `Rust` *AI-assisted*: adds what [Synergy 3](https://symless.com/synergy) lacks: streams audio from one PC to another and sends files between them. Pairing is a one-time 8-digit code, and traffic is encrypted.
- [**gamebooster-rs**](https://github.com/ztancrell/gamebooster-rs) `Rust/C` *AI-assisted*: a small Windows game booster for Battlefield 6 under Boot Camp. `boost` applies well-known tweaks, `restore` undoes them, and each tweak is explained so you can try it by hand.
- [**The 70-Watt Ceiling**](https://ztancrell.github.io/mbp16-power-findings/) `HTML` *AI-assisted*: findings on why a 2019 16" MacBook Pro under Boot Camp cuts CPU and GPU power a few minutes into a game, and what fixes it. [Source](https://github.com/ztancrell/mbp16-power-findings).
- [**project-falcon**](https://github.com/ztancrell/project-falcon) `Python` *AI-assisted*: my fork of [icywire/project-falcon](https://github.com/icywire/project-falcon), up-to-date AMD Radeon drivers for Macs.

### macOS on Linux (Darling)
- [**darling**](https://github.com/ztancrell/darling) `C/Objective-C` *AI-assisted*: my fork of [VibeDarling](https://github.com/VibeDarling)'s Darwin/macOS emulation layer (see [Upstream](#upstream)).
  - [**darling-xnu**](https://github.com/ztancrell/darling-xnu) `C` *AI-assisted*: its kernel layer (see [Upstream](#upstream)).
  - [**darling-Libsystem**](https://github.com/ztancrell/darling-Libsystem) `C` *AI-assisted*: its system library (see [Upstream](#upstream)).
  - [**darling-Libinfo**](https://github.com/ztancrell/darling-Libinfo) `C` *AI-assisted*: its user and DNS lookup library (see [Upstream](#upstream)).
  - [**darling-lol**](https://github.com/ztancrell/darling-lol) `Python` *AI-assisted*: fork of [lucannez64/darling-lol](https://github.com/lucannez64/darling-lol) for running the macOS League client on Linux (see [Upstream](#upstream)).

### Reverse engineering
- [**ghidra-rs**](https://github.com/ztancrell/ghidra-rs) `Java` *AI-assisted*: replacing [Ghidra](https://github.com/NationalSecurityAgency/ghidra)'s Java codebase with Rust, piece by piece, as a headless reverse engineering tool. Early days: most of the code is still upstream Java.
- **optiplex-760-firmware** `ASL` *AI-assisted*: reverse engineering notes on the Dell OptiPlex 760 (2008) BIOS: what modern Linux supports on it, why its fans are invisible to Linux, and what the BIOS hides. Private, since the dumps are Dell's code.

### Security
<sub>Private for now.</sub>
- **ac-sandbox** `Python/C` *AI-assisted*: an attestable Wine game sandbox, a prototype user-mode alternative to kernel anti-cheat.

### Browser & privacy
- [**AuroraFX**](https://github.com/ztancrell/AuroraFX) `CSS` *by hand, AI-improved*: a customChrome.css mod for the [zapsCoolPhotonTheme](https://github.com/zapSNH/zapsCoolPhotonTheme) Firefox theme.
- [**filterlists**](https://github.com/ztancrell/filterlists) `uBO filters` *by hand, AI-improved*: uBlock Origin filters that whitelist ads on DuckDuckGo, Startpage and Swisscows to support them.
- [**youtube-minimal**](https://github.com/ztancrell/youtube-minimal) `uBO filters` *AI-assisted*: a uBlock Origin filter list that strips YouTube down to a minimal, lightweight page.

### Game mods
- [**FNV ENB Cleaner**](https://www.nexusmods.com/newvegas/mods/82106) `PowerShell` *by hand*: removes [enbseries](http://enbdev.com/download.html) files from a Fallout: New Vegas install.

### Game decomps, rewrites & ports
<sub>Private for now. Each needs your own copy of the game.</sub>
- **Mercenaries 2: Rearmed** `C++` *AI-assisted*: fan decompilation of Mercenaries 2: World in Flames (PC), rewritten in readable C++ and loaded as a mod runtime plugin.
- **vkMercs: Mercenaries 1 Reimagined** `C++` *AI-assisted*: unofficial PC port of the Xbox/PS2-only Mercenaries: Playground of Destruction, with a new Vulkan renderer and expanded sandbox.
- **hatred-decomp** `C++` *AI-assisted*: Hatred's game code, recovered from the native Linux build and rewritten as readable C++. The aim is OpenHatred, a Godot port running on your own copy's assets.
  - **true-fp-hatred** `C++` *AI-assisted*: unofficial first-person mod for Hatred (native Linux, UE4), loaded with `LD_PRELOAD`. Puts the camera at the hero's eyes; F6 switches back to top-down.

### MapleStory 2
- [**MS2Godot**](https://github.com/ztancrell/MS2Godot) `C#` *AI-assisted*: my fork of [riyukuro/MS2Godot](https://github.com/riyukuro/MS2Godot): a Godot 4 / C# client for MapleStory 2 private servers. Bring your own game data; parity target is the restored MS2Recomp client.
- [**Maple2**](https://github.com/ztancrell/Maple2) `C#` *AI-assisted*: my fork of [MS2Community/Maple2](https://github.com/MS2Community/Maple2): a server emulator for MapleStory 2.

<!-- NEW:START -->
### New
- [**UnrealEngine**](https://github.com/ztancrell/UnrealEngine) `C++`: my fork of [UnrealEngine/UnrealEngine](https://github.com/UnrealEngine/UnrealEngine): Unreal Engine source code. By downloading or using Unreal Engine, you are agreeing to be bound by the Unreal Engine EULA (LICENSE.txt or https://www.unrealengine.com/eula). Depending on how you use it, you may be obligated to pay Epic royalty payments, seat subscription fees, or a combination.
<!-- NEW:END -->

### Windows & gaming
- [**ModelM-WinKeyFix**](https://github.com/ztancrell/ModelM-WinKeyFix) `AutoHotkey` *by hand, AI-improved*: gives Model M keyboards a Windows key.
- [**MinecraftAHK**](https://github.com/ztancrell/MinecraftAHK) `AutoHotkey` *by hand, AI-improved*: scripts for automating Minecraft.
- [**SSLGearGrabber**](https://github.com/ztancrell/SSLGearGrabber) `AutoHotkey` *by hand, AI-improved*: automated gear collection for ShellShock Live.

### Fun & old projects
- [**BugHunt**](https://github.com/ztancrell/BugHunt) `Java` *by hand, AI-improved*: a top-down bug shooter in Java Swing, in the spirit of Left 4k Dead. Heavily work in progress.
- [**NoAfkGTA**](https://github.com/ztancrell/NoAfkGTA) `AutoHotkey` *by hand, AI-improved*: prevents AFK status in GTA Online.
- [**JavaArgGen**](https://github.com/ztancrell/JavaArgGen) `Java` *by hand, AI-improved*: a desktop app that generates Java launch arguments for Minecraft.
- [**computercraft-mining-script**](https://github.com/ztancrell/computercraft-mining-script) `Lua` *AI-assisted*: a ComputerCraft script that has a Minecraft turtle mine 3x3 tunnels.

</details>

## Recently active
<!-- ACTIVE:START -->
- [**zpt-artix**](https://github.com/ztancrell/zpt-artix): 2026-12-31
- [**homestead**](https://github.com/ztancrell/homestead): 2026-12-31
- [**tint2**](https://github.com/ztancrell/tint2): 2026-12-31
- [**openbox-patchwork**](https://github.com/ztancrell/openbox-patchwork): 2026-12-31
- [**BugHunt**](https://github.com/ztancrell/BugHunt): 2026-12-31
<!-- ACTIVE:END -->

## Contact
<a href="&#109;&#97;&#105;&#108;&#116;&#111;&#58;&#122;&#x74;&#97;&#110;&#x63;&#x72;&#x65;&#x6c;&#108;&#x40;&#116;&#x75;&#x74;&#x61;&#x6d;&#x61;&#105;&#x6c;&#x2e;&#x63;&#111;&#x6d;">&#122;&#116;&#x61;&#110;&#x63;&#x72;&#x65;&#x6c;&#x6c;&#x40;&#x74;&#117;&#x74;&#x61;&#109;&#x61;&#x69;&#x6c;&#46;&#x63;&#x6f;&#x6d;</a>

---

## License

The contents of this profile repository are released under the [GNU General Public License v3.0 (GPL-3.0)](LICENSE). Each project has its own license; see its repository.

## Crypto
[View my crypto addresses](CRYPTO.md)

---

<div align="center">

© 2024–2026 Zach Tancrell<br>
**Free software, free as in freedom!**

</div>
