# CHDMounter

Mount CHD (Compressed Hunks of Data) CD/DVD images as virtual read-only drives on Windows.
CHDMounter supports 37 console/format modes and ships in two flavours: a **Dokan** build and a
**WinFsp** build.

![CHDMounter main window](images/screenshot.png)

## Highlights

- Mount `.chd` images as read-only virtual drives
- 37 console/format modes (PlayStation, Sega, Xbox, CD-i, 3DO, PC Engine, and generic CUE/ISO/BIN modes)
- Virtual CUE/BIN/ISO/WAV export for emulators and burning tools
- SingleFile ISO passthrough for xemu and RPCS3
- Command-line interface for scripting and frontend integration
- WPF dark-theme UI with settings persistence and real-time logs
- x64 and ARM64 builds

## Documentation

| Page | Description |
|------|-------------|
| [Installation](installation) | Drivers, .NET runtime and release bundles |
| [Getting Started](getting-started) | Your first mount in a few clicks |
| [Usage](usage) | GUI walkthrough |
| [Command Line](command-line) | Flags, aliases and examples |
| [Console Types](console-types) | Full alias reference |
| [How It Works](how-it-works) | CHD reading, sector mapping and filesystem parsing |
| [Dokan vs WinFsp](dokan-vs-winfsp) | Choosing a driver |
| [Troubleshooting](troubleshooting) | Common problems and fixes |
| [FAQ](faq) | Frequently asked questions |
| [Changelog](changelog) | Release notes |
| [License](license) | GPLv3 |

## Requirements at a glance

- Windows 10 or later (x64 or ARM64)
- [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Dokan](https://github.com/dokan-dev/dokany/releases) **or** [WinFsp](https://github.com/winfsp/winfsp/releases)

See [Installation](installation) for details.
