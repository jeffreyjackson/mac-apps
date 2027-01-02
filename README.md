# Open-Source macOS Apps

A curated list of open-source macOS apps and Mac-focused command line tools.

Feel free to contribute: [issues](https://github.com/jeffreyjackson/mac-apps/issues) or [pull requests](https://github.com/jeffreyjackson/mac-apps/pulls). Read [CONTRIBUTING.md](CONTRIBUTING.md) before adding an entry.

Entries marked `(archived)` are read-only upstream but still worth knowing about.

## Contents

- [macOS Apps](#macos-apps)
  - [AI and LLM](#ai-and-llm)
  - [Communication](#communication)
  - [Text Editors and IDEs](#text-editors-and-ides)
  - [Web Browsers](#web-browsers)
  - [Media (audio, video, images)](#media-audio-video-images)
  - [Games](#games)
  - [Window Management and Input](#window-management-and-input)
  - [Developer Tools](#developer-tools)
  - [Package Managers](#package-managers)
  - [System Utilities](#system-utilities)
  - [Productivity](#productivity)
  - [Menu Bar Apps](#menu-bar-apps)
  - [Screensavers and Wallpapers](#screensavers-and-wallpapers)
- [Apple Sample Projects](#apple-sample-projects)
- [Apple Open Source](#apple-open-source)
- [See also](#see-also)
- [License](#license)

## macOS Apps

### AI and LLM

- [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) - Desktop collaboration hub and local SQLite MCP server connecting AI coding agents across macOS sessions.
- [Agentshade](https://github.com/CoachSteff/agentshade) - Idle screen that maps your running Claude Code, Codex and other AI agent sessions and shows what each is doing.
- [AI Footprint](https://github.com/stanczykwyatt/ai-footprint) - Shows what AI coding tools leave on your Mac: disk usage, background processes, MCP servers and login items.
- [AIQuotaBar](https://github.com/yagcioglutoprak/AIQuotaBar) - Live Claude, ChatGPT, Cursor and GitHub Copilot usage limits in the menu bar, with reset countdowns and alerts.
- [Alook](https://github.com/alookai/alook) - Shared desktop workspace where teammates collaborate in rooms with local Claude Code, Codex, and Cursor agents.
- [Assistant](https://github.com/ciro-maciel/voice-assistant) - Voice assistant for Claude Code that listens, answers by voice and transcribes speech with a local Whisper model.
- [Brow](https://github.com/efim0v/brow) - Shows Claude Code usage limits in the MacBook notch and runs parallel sessions in git worktrees.
- [CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad) - Native Rust workspace for OpenCode V2 with parallel Git worktrees, Missions, and HTTPS mobile remote access.
- [Headroom](https://github.com/patwalls/headroom) - Claude Code usage meter showing session and weekly percentages in the menu bar. (archived)
- [Jig Screen](https://github.com/HammaRidgeVentures/jig-ui-macos) - Idle screen that shows which Claude Code sessions are blocked on you, working or done.
- [Knovum](https://github.com/madebyzan/knovum) - Local knowledge base where AI answers cite the page, paragraph, or timestamp they came from.
- [KyttoMCP](https://github.com/heyitsjakub/KyttoMCP) - Control panel for MCP servers across Claude Desktop, Claude Code, Cursor, VS Code and Codex.
- [Lunavect](https://github.com/lovach/Lunavect) - Claude Code and Codex companion showing session status and usage limits with reset times.
- [Notchi](https://github.com/cyrus-cai/notchi) - Local-first personal AI assistant in the Mac notch and menu bar, with chat, web search and connected apps. 
- [Off Grid AI Desktop](https://github.com/off-grid-ai/OGAD) - Private AI assistant that runs local models for chat, image generation and file search on your Mac.
- [PromptBar](https://github.com/peterdsp/PromptBar) - Access multiple AI chats from the menu bar without opening a browser.
- [Sena Prompt Pet](https://github.com/tomato-hug/sena-prompt-pet) - Press ⌥E to turn a rough draft into a structured prompt in place, with a desktop pet that plays piano as you type.
- [sideby](https://github.com/Adonis0123/sideby) - Runs multiple Claude Code and Codex accounts side by side with a menu bar quota monitor.
- [Tintpad](https://github.com/sorkila/tintpad) - Hotkey launcher that opens a terminal at the right repo with a coding agent already running.
- [UsageBeacon](https://github.com/David-Cohen974/usage-beacon) - Tracks Claude, Codex, and Cursor usage budgets in the macOS menu bar.
- [VoxtMini](https://github.com/hehehai/VoxtMini) - Native macOS voice dictation app that runs locally on Apple Silicon and adapts text to app context.

### Communication

- [Adium](https://github.com/adium/adium) - Instant messaging client.
- [Bitpost](https://github.com/VoluntaryLabs/Bitpost) - Bitmessage client.
- [CallReady](https://github.com/theluckystrike/barframe-apps/tree/main/apps/CallReady) - Shows your next calendar call, restores your preferred microphone and mutes it with one shortcut.
- [Caprine](https://github.com/sindresorhus/caprine) - Facebook Messenger desktop app.
- [Colloquy](https://github.com/colloquy/colloquy) - IRC client for macOS and iOS.
- [Dejalu](https://github.com/dinhvh/dejalu) - Email client.
- [fb-mac-messenger](https://github.com/rsms/fb-mac-messenger) - Mac wrapper for Facebook Messenger.
- [Goofy](https://github.com/danielbuechele/goofy) - Facebook Messenger client for macOS.
- [Hyperbox](https://github.com/daedlock/hyperbox) - Email and calendar client written in Rust with a Qt/QML interface.
- [LimeChat](https://github.com/psychs/limechat) - IRC client for macOS.
- [M](https://github.com/Mynigma/M) - Email client with device-to-device encryption for messages between M users.
- [OwnTalk](https://github.com/nks-hub/nks-nextcloud-talk) - Nextcloud Talk client for chat and calls, with accounts on several servers.
- [Spool](https://github.com/wes/spool) - Keyboard-driven IMAP email client written in Rust on gpui.
- [WhatsMac](https://github.com/stonesam92/ChitChat) - Native Mac app wrapper for WhatsApp Web.

### Text Editors and IDEs

- [Atom](https://github.com/atom/atom) - Hackable cross-platform text editor built on Electron. (archived)
- [Brackets](https://github.com/adobe/brackets) - Cross-platform code editor for the web, written in JavaScript, HTML and CSS. (archived)
- [CotEditor](https://github.com/coteditor/CotEditor) - Lightweight plain-text editor for macOS.
- [FocusWriter](https://github.com/gottcode/focuswriter) - Cross-platform fullscreen word processor written in C++ and Qt.
- [MacDown](https://github.com/MacDownApp/macdown) - Markdown editor.
- [MacPad](https://github.com/nks-hub/nks-macpad) - Tabbed text editor with draft recovery.
- [Markoff](https://github.com/kaishin/markoff) - Lightweight Markdown (CommonMark) previewer for macOS.
- [Marp](https://github.com/yhatt/marp) - Markdown presentation writer built on Electron. (archived)
- [nvALT](https://github.com/ttscoff/nv) - MultiMarkdown fork of Notational Velocity, a mouseless note-taking app.
- [SOCode](https://github.com/socodehq/socode) - Native IDE for working with coding agents such as Claude Code and Codex.
- [Textida](https://github.com/nks-hub/textida) - Text editor that opens files larger than RAM by reading them in pages.
- [TextMate](https://github.com/textmate/textmate) - Graphical text editor for macOS.
- [Visual Studio Code](https://github.com/Microsoft/vscode) - Cross-platform code editor built on Electron.
- [VSCodium](https://github.com/VSCodium/vscodium) - Visual Studio Code without Microsoft branding, telemetry or licensing.

### Web Browsers

- [Brave Browser](https://github.com/brave/brave-browser) - Web browser built on Chromium with a focus on privacy.
- [Cam](https://github.com/cam-browser/cam-browser) - Native Swift browser for macOS 26 with Liquid Glass windows and ad blocking.
- [Firefox](https://github.com/mozilla-firefox/firefox) - Cross-platform web browser.
- [Helium](https://github.com/JadenGeller/Helium) - Floating browser window that stays on top of other apps. (archived)
- [Stedding](https://github.com/ysalitrynskyi/stedding-browser) - Arc-style Chromium browser with Spaces, pinned tabs and sidebar folders.
- [TenFourFox](https://github.com/classilla/tenfourfox) - Firefox fork maintaining support for PowerPC Macs on Mac OS X 10.4 and 10.5.
- [Yalqen](https://github.com/YSamed/yalqen) - Keyboard-first Chromium browser for developers with vertical tabs, a command bar and ad blocking.

### Media (audio, video, images)

- [AMR](https://github.com/1orgar/amr) - Bit-perfect Apple Music server with auto DAC sample-rate sync, 64-bit DSP and remote control.
- [Audacity](https://github.com/audacity/audacity) - Cross-platform multi-track audio editor and recorder.
- [Aureon](https://github.com/retrohog/Aureon) - Bit-perfect music player that shows the signal path from the file to your DAC.
- [AudioSmith](https://github.com/hehehai/AudioSmith) - Turns text and books into speech with models that run locally on Apple silicon.
- [Carol](https://github.com/AnaghSharma/Carol) - Minimal lyrics app that lives in the menu bar, built with SwiftUI.
- [Castbar](https://github.com/itssarthak/castbar) - Control Chromecast, Google Home and Nest speakers from the menu bar.
- [Catch](https://github.com/mipstian/catch) - Menu bar app that downloads torrents from RSS feeds (broadcatching).
- [CineNotch](https://github.com/NikOneZ1/cinenotch) - Docks Safari and Chrome Picture in Picture into the MacBook notch so the video isn't over your work.
- [Clementine](https://github.com/clementine-player/Clementine) - Cross-platform music player and library organizer written in C++ and Qt.
- [ClipArray](https://github.com/ixiehao/ClipArray) - Video storyboard tool with smart frame selection, a manual timeline and PNG/JPG export.
- [Comet Editor](https://github.com/boracomet/Comet-Editor) - Native SwiftUI toolkit for converting and editing images, video and PDFs.
- [Fader](https://github.com/pantafive/fader) - Menu bar mixer that sets the volume and output device for each app separately.
- [Floppeek](https://github.com/gfazioli/floppeek) - Quick Look previews and Finder thumbnails for Amiga disk images, IFF pictures and 8SVX sounds.
- [Gifs](https://github.com/orta/gifs) - Mac app for finding GIFs. (archived)
- [HandBrake](https://github.com/HandBrake/HandBrake) - Cross-platform video transcoder.
- [ImageAlpha](https://github.com/kornelski/ImageAlpha) - Mac GUI for pngquant, pngnq and posterizer. (archived)
- [ItsPaint](https://github.com/joshlin2201/itspaint) - MS Paint for the Mac, written in Swift.
- [Kap](https://github.com/wulkano/kap) - Screen recorder built with web technology.
- [Kyuva](https://github.com/kiku-jw/kyuva) - Teleprompter that scrolls a script in a floating window near the camera.
- [LocalSR](https://github.com/HerRei/local-upscale) - Upscales photos and videos and removes noise, blur and JPEG artifacts with on-device models, using the Neural Engine.
- [LumaView](https://github.com/ixiehao/LumaView) - Folder-based image viewer with EXIF information and multipage PDF support.
- [Lyrimuse](https://github.com/Yudaotor/lyrimuse) - Word-synced lyrics for Apple Music, Spotify and 28 more players, shown on the desktop or in the menu bar.
- [mac2imgur](https://github.com/mileswd/mac2imgur) - Upload screenshots and images to Imgur.
- [MP4Flow](https://github.com/ixiehao/MP4Flow) - FFmpeg front end for batch MP4 conversion, trimming, cropping, rotation and merging; needs FFmpeg installed.
- [OhMyShot](https://github.com/MMFoundation/OhMyShot) - Menu bar screenshot and screen recording tool with annotation and on-device OCR.
- [Petunia](https://github.com/TuguiDragos/Petunia) - Unofficial YouTube Music player with synced lyrics and video.
- [Radiola](https://github.com/SokoloffA/radiola) - Lightweight Internet radio player for macOS.
- [Screenshots](https://github.com/ciro-maciel/screenshots) - Area, window and scrolling capture, text recognition, MP4 and GIF recording and annotation.
- [Seashore](https://github.com/robaho/seashore) - Image editor based on parts of GIMP, built entirely in Cocoa.
- [Shotnix](https://github.com/OMARVII/Shotnix) - Screenshots, screen recordings and a video editor with scrolling capture, annotation and text recognition.
- [Simple Comic](https://github.com/arauchfuss/Simple-Comic) - Comic viewer.
- [Snow Shot](https://github.com/mg-chao/snow-shot) - Screen capture and recording tool that lets you pin screenshots above other windows.
- [SomaFM miniplayer](https://github.com/ealeksandrov/SomaFM-miniplayer) - Unofficial player for minimal background playback of SomaFM channels.
- [Soundcleod](https://github.com/salomvary/soundcleod) - Standalone macOS browser for SoundCloud. (archived)
- [Timbre](https://github.com/aonetimeusername/timbre) - Menu bar app that tunes everything the Mac plays separately for its built-in speakers, headphones and external speakers.
- [Tonecap](https://github.com/stanczykwyatt/tonecap) - Design your keyboard's sound, synthesized with no recordings, and hear it as you type.
- [VanishCam](https://github.com/Virtualriotc/Vanish-cam) - Offline virtual camera that replaces you with a 3D smoke cloud on Zoom, Teams, or Meet using hand gestures.
- [VLC](https://github.com/videolan/vlc) - Cross-platform media player and streaming server written in C, C++ and Objective-C.
- [Volumist](https://github.com/jpdominguez/volumist) - Menu bar mixer that sets volume, output and EQ per app and lowers other apps during calls.

### Games

- [GreenMahjong](https://github.com/danbeck/green-mahjong) - Solitaire mahjong game with several themes and layouts.
- [OpenEmu](https://github.com/OpenEmu/OpenEmu) - Multi-system video game emulator.
- [Screentendo](https://github.com/AaronRandall/Screentendo) - Turn your screen into a playable level of Mario.
- [Snk](https://github.com/sfsam/Snk) - Snake with a twist, written in Swift.
- [stockfish-mac](https://github.com/daylen/stockfish-mac) - Chess app for the Mac built on the Stockfish engine.
- [SWizardNeo](https://github.com/SSStingg/SWizardNeo) - Open-source macOS app to transfer files and install games on a Nintendo Switch.

### Window Management and Input

- [Command Reopen](https://github.com/Feng6611/mac-command-reopen) - Restores an app's minimized or closed windows through the native Cmd+Tab switcher.
- [DockFlow](https://github.com/minosssh1/DockFlow) - Minimizes and restores windows through Dock icon clicks.
- [Dockit](https://github.com/xicheng148/Dockit) - Dock any window to the edge of the screen.
- [Keyty](https://github.com/keytyapp/Keyty) - Shows your keyboard and mouse input as an on-screen overlay for demos and livestreams.
- [LayoutKeeper](https://github.com/tumingke0/LayoutKeeper) - Saves window layouts per external monitor and restores them when the monitor is plugged in again.
- [MacGesture](https://github.com/MacGesture/MacGesture) - Global mouse gestures for macOS.
- [Plonk](https://github.com/ostapondo/Plonk) - Window manager with custom zones, workspaces, keep-awake, screenshots and agent control.
- [Riffle](https://github.com/dorukyksl/riffle) - Window switcher that finds any window on any desktop, with live previews and typo-tolerant search.
- [Selkie](https://github.com/Yvsleyen00941/Selkie) - Turns the edges of the trackpad into volume and brightness sliders while you hold a key.
- [Show Desktop](https://github.com/stanczykwyatt/show-desktop) - Hide every window with one click or shortcut, then bring them all back where they were.
- [SlowQuitApps](https://github.com/dteoh/SlowQuitApps) - Adds a global delay to Command-Q to stop accidental app quits.
- [Spectacle](https://github.com/eczarny/spectacle) - Organize your windows without using a mouse. (archived)
- [Thrum](https://github.com/aonetimeusername/thrum) - Adds haptic feedback to the MacBook trackpad as you scroll, pinch and swipe.
- [TripleClick](https://github.com/wilu222/tripleclick) - Turns a three-finger trackpad click into a middle click.
- [TypePilot](https://github.com/Adonis0123/typepilot) - Automatically switches macOS input sources per app and browser context.
- [Who Stole My Focus](https://github.com/stanczykwyatt/who-stole-my-focus) - Finds out which app keeps taking focus from your work, and when.
- [Windows](https://github.com/ciro-maciel/windows) - Snaps windows to halves, full screen, center or custom sizes by shortcut or by dragging to a screen edge.

### Developer Tools

- [AkiTTY](https://github.com/defai-digital/akitty) - Mac terminal that lets you detach from running shells and reattach locally or over SSH to a Linux host.
- [App Reviews](https://github.com/knutigro/AppReviews) - Keeps track of user reviews for your iPhone apps.
- [Breaker](https://github.com/wata/Breaker) - Watches your launchd jobs, cron jobs, Folder Actions and SwiftBar plugins and notifies you when one breaks.
- [Cactus](https://github.com/eudicots/Cactus) - Static site generator for designers in Python, with a lightweight GUI app for macOS.
- [CCMenu](https://github.com/ccmenu/ccmenu) - Monitors continuous integration servers from the menu bar.
- [Changes](https://github.com/maoyama/Changes) - GUI Git client for macOS with AI assist.
- [CocoaPods App](https://github.com/CocoaPods/CocoaPods-app) - Full-featured standalone installation of CocoaPods. (archived)
- [CocoaRestClient](https://github.com/mmattozzi/cocoa-rest-client) - Native app for testing HTTP/REST endpoints.
- [Color Picker Pro](https://github.com/oscardelben/Color-Picker-Pro) - Color detection tool for designers and developers.
- [Device Hub Pro](https://github.com/gitemre/device-hub-pro) - Mirror, control and test Android emulators and phones, iOS simulators and iPhones side by side.
- [Devtop](https://github.com/islandboymv/devtop) - Activity monitor for developers that shows which project, dev server or container is behind each port.
- [Gitika](https://github.com/pantafive/gitika) - GitHub and GitLab notifications that still need you, in the menu bar, with wake-ups for Claude Code and Codex.
- [GitUp](https://github.com/git-up/GitUp) - Simple but powerful Git client for macOS.
- [Hex Fiend](https://github.com/HexFiend/HexFiend) - Fast hex editor for macOS.
- [iro](https://github.com/ripeworks/iro) - Color picker menu bar app.
- [Jekyll](https://github.com/jekyll/jekyll) - Blog-aware static site generator in Ruby.
- [MactsAsBeacon](https://github.com/timd/MactsAsBeacon) - Turns a Bluetooth LE-equipped Mac into an iBeacon.
- [Muxflow](https://github.com/gal064/muxflow) - Remote-first tmux IDE for running coding agents on local and SSH hosts.
- [Oh My Android](https://github.com/ateymoori/oh-my-android) - Control panel for the Android Emulator and real phones over adb, with a built-in MCP server.
- [Pasteboard Viewer](https://github.com/sindresorhus/Pasteboard-Viewer) - Inspect your system pasteboard.
- [Pods Updater](https://github.com/kizitonwose/PodsUpdater) - Manage dependency releases in your Podfile.
- [Realm Browser](https://github.com/realm/realm-browser-osx) - Open and modify Realm database files. (archived)
- [Resign](https://github.com/LigeiaRowena/Resign) - Resign IPA files.
- [rfig](https://github.com/tamia6/rfig) - Command completion menus and directory-scoped history suggestions for zsh, Bash and Fish.
- [Rockxy](https://github.com/RockxyApp/Rockxy) - HTTP debugging proxy for intercepting HTTPS, inspecting APIs, mocking responses and debugging WebSocket traffic.
- [ScrollCadence](https://github.com/coderpan/ScrollCadence) - CLI and AppKit diagnostic tool for measuring macOS 60 Hz / 120 Hz scroll-event cadence and handler latency.
- [SecretBar](https://github.com/secretbar/secretbar) - Keeps API keys in the Secure Enclave and injects them into commands behind Touch ID.
- [Touch Bar Simulator](https://github.com/sindresorhus/touch-bar-simulator) - Use the Touch Bar on any Mac. (archived)
- [Tracexy](https://github.com/RockxyApp/Tracexy) - Local-first network analysis of live traffic and PCAP captures as app-aware sessions.
- [Unused](https://github.com/jeffhodnett/Unused) - Checks Xcode projects for unused resources.
- [VisualJSON](https://github.com/youknowone/VisualJSON) - JSON pretty-viewer for macOS.
- [vsux](https://github.com/shadowDragons/vsux) - Native macOS workspace with split terminals, files, Git, and Markdown preview.
- [Whatis](https://github.com/Cole-Godfrey/whatis-mac) - Says what the value you select in any app means, like a Unix time, cron schedule or exit code.
- [WWDC](https://github.com/insidegui/WWDC) - Unofficial WWDC app for macOS.

### Package Managers

- [Cakebrew](https://github.com/brunophilipe/Cakebrew) - GUI for managing Homebrew formulae.
- [Fink](https://github.com/fink) - Package manager for macOS, written in Perl.
- [Homebrew](https://github.com/Homebrew) - The missing package manager for macOS, written in Ruby.
- [MacPorts](https://github.com/macports) - Ports system for macOS, written in Tcl.

### System Utilities

- [Abendrot](https://github.com/matthewrball/abendrot) - Screen warmer that cuts nighttime blue light on every display.
- [Americano](https://github.com/LZhenHong/Americano) - Simple caffeinate wrapper that lives in the menu bar.
- [ApolloShell](https://github.com/Silvertree2010/ApolloShell) - Desktop shell for macOS 26 with a sidebar dock, launcher, dashboard and control centre.
- [AppDuo](https://github.com/tamia6/AppDuo) - App cloner with separate data directories and custom names and icons.
- [AudioAnchor](https://github.com/wata/AudioAnchor) - Keeps sound output on the device you choose and switches it back when macOS moves it.
- [Awake](https://github.com/xiaozi/awake-app) - Prevents your Mac from sleeping, inspired by Caffeine.
- [Boost](https://github.com/Kernel-Hunter/boost) - Memory and disk menu bar app with memory pressure history, idle app pausing, cache cleanup and an uninstaller.
- [Breathing Room](https://github.com/bucabay/breathing-room-app) - Open-source macOS storage and maintenance app with reviewable cleanup plans.
- [Burn](https://sourceforge.net/projects/burn-osx/) - Burn data, audio, video and disk images to disc.
- [ClamDown](https://github.com/delef/ClamDown) - Keeps a MacBook awake and cool with the lid closed, so coding agents and long tasks keep running.
- [Cleaner](https://github.com/ciro-maciel/cleaner) - Disk cleaner with public JSON rules, an uninstaller, a disk map and a 7-day quarantine.
- [Cockpit](https://github.com/Yvsleyen00941/Cockpit) - HUD and menu bar dashboard for glanceable system monitoring.
- [Cyberdog](https://github.com/pickywawa/cyberdog) - SSH/SFTP client with a terminal, server health dashboard and FTP, S3 and WebDAV support, built with Electron.
- [Cyberduck](https://github.com/iterate-ch/cyberduck) - Cross-platform browser for FTP, SFTP, WebDAV and cloud storage, written in Java and C#.
- [dshb](https://github.com/beltex/dshb) - Terminal system monitor written in Swift.
- [Dusty](https://github.com/yagcioglutoprak/dusty) - Menu bar disk cleaner with an allowlist-only deletion engine.
- [Ember](https://github.com/Yvsleyen00941/Ember) - Shows which app is heating up your Mac or filling its memory with a brief glow on that app's window.
- [Eul](https://github.com/gao-sun/eul) - System monitoring app for macOS.
- [Fanny](https://github.com/DanielStormApps/Fanny) - Shows fan speeds and CPU and GPU temperatures in the menu bar and in widgets.
- [Featherbar](https://github.com/nim444/featherbar) - Featherweight menu bar system monitor showing CPU, RAM, power and temperature.
- [FileZilla](https://filezilla-project.org/) - Cross-platform FTP and SFTP client written in C++ and wxWidgets.
- [Fresher](https://github.com/AlexSergey/fresher) - Disk cleaner for developers that explains each category and its danger level before anything goes to the Trash.
- [Glass](https://github.com/Ntarasiuk/glass) - Remote desktop for your Mac from any browser, including iPad and iPhone, with about 20 ms of delay.
- [GrandPerspective](https://sourceforge.net/projects/grandperspectiv/) - Disk usage visualisation for macOS.
- [IconCraft](https://github.com/gshipman223/IconCraft) - Give any Mac app a new name and icon in Finder, the Dock and Launchpad without modifying the app.
- [Kage](https://gitlab.com/YKupriyanov/Kage) - Menu bar shield that blocks macOS telemetry, encrypts DNS, and freezes suspicious network processes.
- [KeepingYouAwake](https://github.com/newmarcel/KeepingYouAwake) - Prevents your Mac from going to sleep.
- [Kilobat CLI](https://github.com/seifip/kilobat-cli) - Network monitoring and diagnostics from the terminal, with a local MCP server.
- [Lockpaw](https://github.com/sorkila/lockpaw) - Menu bar screen guard that locks and unlocks with a hotkey.
- [MacNotch](https://github.com/aashrithchittamuru/MacNotch) - Turns the MacBook notch into a Dynamic Island for music, timers, AirPods battery and live activities.
- [MacSweep](https://github.com/nihal4/macsweep) - Disk cleaner and app uninstaller that only deletes inside a fixed allowlist of cache folders.
- [MenuMeters](https://github.com/yujitach/MenuMeters) - CPU, memory, disk and network monitors in the menu bar.
- [Mirrorcord](https://github.com/az-13/mirrorcord) - Shows a USB-connected iPhone in a window and lets you control it from the Mac.
- [Monolingual](https://github.com/IngmarStein/Monolingual) - Removes unneeded language localization files to free up disk space.
- [MyXterm](https://github.com/adramelech/MyXterm) - Cross-platform SSH, SFTP, RDP and VNC client with a session manager and serial support.
- [Papack](https://github.com/SSStingg/Papack) - Moves Mac apps and their data to an external drive and cleans up junk and orphaned data.
- [Papiro](https://github.com/jpdominguez/papiro) - Makes the screen look like paper with a tint, grayscale and grain, on a schedule.
- [Peel](https://github.com/TuguiDragos/Peel) - Uninstalls Mac apps along with every file they leave behind.
- [PlugNPlayMac](https://github.com/Piero24/PlugNPlayMac) - Script that automates tasks when a device is connected to your Mac.
- [Pulse](https://github.com/emgeorrk/pulse) - Menu bar system monitor with live CPU, memory, temperature, fan, network, disk, power and battery stats.
- [RamDock](https://github.com/simonsruggi/RamDock) - RAM and CPU usage in the menu bar, with a process list for quitting or force quitting processes.
- [Safelight](https://github.com/mopfaff/Safelight) - Schedules the color filter, brightness and Light/Dark appearance, fading the screen to red at night.
- [Shady](https://github.com/mattgemmell/Shady) - Menu bar app to dim your Mac's screen.
- [Shatl](https://github.com/mamontov-design/Shatl) - Native BitTorrent client for macOS built with SwiftUI.
- [Shieldxy](https://github.com/RockxyApp/Shieldxy) - Auditable application firewall and connection monitor.
- [SpaceMap](https://github.com/renkagod/spacemap) - Disk usage analyzer that draws your disk as a zoomable treemap while the scan runs.
- [Swivel](https://github.com/jonathanlotan/Swivel) - Convert, resize, compress and OCR files from a radial wheel while dragging them, all offline.
- [tag](https://github.com/jdberry/tag) - Command line tool to manipulate and query Finder tags on files.
- [Tape](https://github.com/Yvsleyen00941/Tape) - Stock ticker for macOS in the empty corner beside the Dock: one listing at a time, in its logo's colour.
- [TidyByte](https://github.com/YORDINDIA/tidybyte) - Cleans junk, finds duplicates, uninstalls apps with leftovers to the Trash; includes a system monitor.
- [TimeMachineEjector](https://github.com/wata/TimeMachineEjector) - Ejects your Time Machine disk after a backup and mounts it again when the next one is due.
- [Tunnelblick](https://github.com/Tunnelblick/Tunnelblick) - Graphical user interface for OpenVPN.
- [Unblock Eject](https://github.com/stanczykwyatt/unblock-eject) - Shows which apps are keeping a disk from ejecting, quits them and ejects.
- [WiFi Lens](https://github.com/ShiinaLabs/wifi-lens) - Native macOS Wi-Fi analyzer for nearby networks, channels, and connection checks.

### Productivity
- [Needle](https://github.com/Yvsleyen00941/Needle) - What's playing in the corner beside the Dock on macOS.

- [Annotator](https://github.com/dorlugasigal/annotator) - Draw arrows, boxes, highlights, spotlight, zoom and blur over any app during demos and lessons.
- [BibDesk](https://sourceforge.net/projects/bibdesk/) - Bibliographic reference manager for macOS.
- [Calibre](https://github.com/kovidgoyal/calibre) - Cross-platform e-book manager and converter written in Python and C++.
- [Clippy](https://github.com/yarasaa/Clippy) - Card-based clipboard manager with content-aware previews, AI transformations and a screenshot editor.
- [ClipStash Pro](https://github.com/kiku-jw/ClipStash) - Search local clipboard history and save selected excerpts as Markdown.
- [CoinManager](https://github.com/D-32/CoinManager) - Coinbase client for macOS.
- [Cockpit](https://github.com/Yvsleyen00941/Cockpit) - Native macOS workspace dashboard and daily heads-up display with a 24h dial and triage signals.
- [Copy 2FA](https://github.com/stanczykwyatt/copy-2fa) - Copies your newest 2FA code from Mail or Messages with one shortcut, plus a Touch ID authenticator.
- [Cybokron Dock Groups](https://github.com/ercanatay/cybokron-dock-groups) - Groups apps and websites and opens, hides or closes a whole group from a popup over the Dock.
- [EasySeal](https://github.com/youyinian288/EasySeal-ios-opensource) - Offline electronic seal designer, physical stamp cutout tool, and PDF stamper with cross-page seals.
- [Frit](https://github.com/theluckystrike/frit) - Glaze recipe book for potters that reworks recipes when a material changes and tracks fired test tiles.
- [Glim](https://github.com/glimapp/glim) - File viewer for Markdown, PDFs, images, JSON, CSV and source code, built with Rust.
- [GraphSketcher](https://github.com/graphsketcher/GraphSketcher) - Graph drawing and data plotting app from the Omni Group.
- [Hup](https://github.com/Yvsleyen00941/Hup) - Study buddy that climbs onto your browser when a feed like TikTok is in front, and closes the tab if you stay.
- [Koru](https://github.com/koruworks/mono) - Local-first workspace for notes, documents and files with peer-to-peer sync, written in Rust.
- [Ledge](https://github.com/egemertbalcik/Ledge) - Turns the MacBook notch into a status area for now playing, a timer, your next meeting, weather and notes.
- [LibreOffice](https://github.com/LibreOffice/core) - Cross-platform office suite written in C++, Java and Python.
- [Memo Export](https://github.com/stanczykwyatt/memo-export) - Exports your Voice Memos transcripts as Markdown with the audio, timestamped and Obsidian-friendly.
- [neatly](https://github.com/alpozaydin/neatly) - AI file renamer that names downloads, screenshots and photos by their content, on-device.
- [Oralo](https://github.com/CH563/oralo) - Teleprompter that follows your voice on-device and holds your place when you pause.
- [OwnNotes](https://github.com/nks-hub/ownnotes) - Nextcloud Notes client that keeps notes offline and syncs them as Markdown files.
- [PDF Archiver](https://github.com/PDF-Archiver/PDF-Archiver) - Tag and archive PDF documents.
- [Podcast Export](https://github.com/stanczykwyatt/podcast-export) - Exports your Apple Podcasts subscriptions as OPML and your listening history as notes and a spreadsheet.
- [QGIS](https://github.com/qgis/QGIS) - Cross-platform geographic information system written in C++, Python and Qt.
- [Quicksilver](https://github.com/quicksilver/Quicksilver) - Keyboard-driven launcher and productivity tool for macOS.
- [Quickwords](https://github.com/quickwords/quickwords) - Text snippets that expand as you type and run tedious tasks.
- [Reading List Export](https://github.com/stanczykwyatt/reading-list-export) - Exports your Safari Reading List as Markdown, a bookmarks file and an Instapaper-style CSV.
- [Rem](https://github.com/kykim/rem) - Command-line tool to access the Reminders database.
- [ReMynd](https://remyndai.com) - macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.
- [Right Folder](https://github.com/stanczykwyatt/right-folder) - Shows open Finder folders, recent folders and favorites beside every Open and Save dialog.
- [Rime](https://github.com/Yvsleyen00941/Rime) - Distraction-free PDF reader that freezes everything outside the page into frosted ice.
- [SelfControl](https://github.com/SelfControlApp/selfcontrol) - Blocks distracting websites for a set period of time.
- [Sigil](https://github.com/Sigil-Ebook/Sigil) - Cross-platform EPUB e-book editor written in C++ and Qt.
- [Skim](https://sourceforge.net/projects/skim-app/) - PDFKit-based PDF reader and annotator for macOS.
- [Speech to Text](https://github.com/ciro-maciel/speech-to-text) - Press a shortcut, speak, and the text is pasted at the cursor, transcribed locally with whisper.cpp.
- [StandLock](https://github.com/yagizdo/StandLock) - Stand-up break enforcer with a full-screen overlay and three discipline levels.
- [Stash](https://github.com/ppearson/Stash) - Personal finance application for macOS.
- [Stenografista](https://github.com/pantafive/stenografista) - Records calls, then transcribes them, tells speakers apart and writes a summary, all on your Mac.
- [Text to Speech](https://github.com/ciro-maciel/text-to-speech) - Reads selected text aloud with a local Piper voice or an online voice, in a small floating player.
- [TimeScribe](https://github.com/WINBIGFOX/TimeScribe) - Offline working time tracker for macOS and Windows.
- [Torto](https://github.com/TortoTech/torto) - Ebook reader with a Focus Mode that brings one block at a time into view and dims surrounding text.
- [TypeAloud](https://github.com/hellotaotao/typealoud) - Hold-to-talk dictation into any app, transcribed on-device with Qwen3-ASR, including mixed Chinese and English.
- [Veil](https://github.com/Yvsleyen00941/Veil) - Focus app that freezes the whole screen over, except the one or two apps you're working in.
- [Vienna](https://github.com/ViennaRSS/vienna-rss) - RSS and Atom feed reader.
- [Yap](https://github.com/FrigadeHQ/yap) - On-device voice dictation: press a hotkey, talk, and the text is pasted where you were typing.

### Menu Bar Apps

- [AnyBar](https://github.com/tonsky/AnyBar) - Menu bar status indicator you can control from scripts.
- [app-menu](https://github.com/barseghyanartur/app-menu) - The missing Applications menu for macOS.
- [CapyBar](https://github.com/stepn1k/CapyBar) - Hide chosen menu bar icons on macOS 27, including ones behind the notch, and open them from a panel.
- [Holeberry](https://github.com/pedrovieira/Holeberry) - Monitor and control your Pi-hole instances from the menu bar.
- [Menew](https://github.com/Quost/menew) - Clipboard history, command palette, window layouts, screenshots, system monitor and meeting minutes in one menu bar app, with on-device AI.
- [MRRDock](https://github.com/simonsruggi/MRRDock) - MRR from Stripe, RevenueCat, Paddle, Lemon Squeezy, Polar and Gumroad added up in the menu bar.
- [Next Departures](https://github.com/stanczykwyatt/next-departures) - Live next departures for your bus and train stops in the menu bar.
- [OverflowBar](https://github.com/EvanProgramming/OverflowBar) - Moves selected menu bar icons to a second row that opens each app’s own menu.
- [Plainsay](https://github.com/conrader/plainsay) - Native Swift/AppKit menu bar dictation app for Apple silicon Macs (macOS 14+) running WhisperKit or FluidAudio Parakeet locally, with optional Cloud mode.
- [StockDock](https://github.com/simonsruggi/StockDock) - Stocks, ETFs, crypto and portfolio P&L in the menu bar, with real-time prices and alerts.

### Screensavers and Wallpapers

- [Clock.saver](https://github.com/soffes/Clock.saver) - Simple clock screensaver.
- [Dayshade](https://github.com/CoachSteff/dayshade) - Wallpaper that follows the sun, with your own logo and one-click hiding of desktop icons.
- [Frostline](https://github.com/Yvsleyen00941/Frostline) - Snow that piles up on top of your windows, with a little red snowplow that comes by to clear it.
- [Notes Backdrop](https://github.com/william-ricchiuti/notes-backdrop) - Live desktop wallpaper drawn from your notes folder link graph.
- [Octosaver](https://github.com/DK1DA/Octosaver) - Screensaver showing GitHub Octocats.
- [Velvane](https://github.com/aonetimeusername/velvane) - Live wallpaper for the Mac, with clocks, text and pictures you can place on the desktop.
- [Wallpapers](https://github.com/orta/Wallpapers) - Mac app for downloading wallpapers.

## Apple Sample Projects

[Apple Sample Projects](https://developer.apple.com/documentation/samplecode)

## Apple Open Source

[Apple Open Source](https://opensource.apple.com/)

## See also

- [mac-frameworks](https://github.com/jeffreyjackson/mac-frameworks) - Companion list of open-source macOS frameworks.

## License

Released under [CC0 1.0 Universal](LICENSE). By contributing, you agree to release your contribution under the same terms.
