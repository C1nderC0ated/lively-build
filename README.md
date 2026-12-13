# lively-build

Unofficial portable builds of [Lively Wallpaper](https://github.com/lively-community/lively), made from its public source code with GitHub Actions.

> **Not affiliated with or endorsed by the Lively developers.** For the official app, see [livelywallpaper.net](https://livelywallpaper.net).

## Download

Get the latest zip from **[Releases](https://github.com/C1nderC0ated/lively-build/releases/latest)**.

| Build | Source commit | Notes |
|---|---|---|
| 2.2.1.5 | [`25a0a5f`](https://github.com/lively-community/lively/commit/25a0a5f4ed1988ff42117d3a17feb321062237fe) | Last code commit in the public repo. Never released upstream. |

## Install

1. Install the [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) and the [Visual C++ 2015–2022 Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe).
2. Right-click the downloaded zip → **Properties** → tick **Unblock** → **OK**.
3. Extract it somewhere permanent, such as `C:\Tools\Lively`.
4. Run `Lively.exe`. The build isn't signed, so SmartScreen may warn: click **More info → Run anyway**.

Settings and wallpapers are stored in `%LocalAppData%\Lively Wallpaper`.

## How these builds differ from the official installer

- **No code changes.** The source is built as-is.
- **Runs on .NET 10.** Lively targets .NET 9, which reached end of support in November 2026. These builds are set to roll forward, so they run on .NET 10 when .NET 9 isn't installed.
- **Portable zip**, not an installer.
- **Sample wallpapers aren't included.** They aren't part of the source code, so the library starts empty.
- **mpv** comes from the latest [shinchiro/mpv-winbuild-cmake](https://github.com/shinchiro/mpv-winbuild-cmake) build at build time.
- **No yt-dlp.** For YouTube and stream wallpapers, put `yt-dlp.exe` in `plugins\mpv`.

## Build it yourself

1. Fork this repo, or copy [`.github/workflows/build-lively.yml`](.github/workflows/build-lively.yml) into your own.
2. Go to **Actions → Build Lively (portable x64) → Run workflow**.
3. Enter the commit you want, or keep the default.
4. Download the zip from the run's **Artifacts** section. A build takes about 5 minutes.

No Visual Studio needed: everything builds on GitHub's Windows runners.

## License

Lively Wallpaper is licensed under [GPL-3.0](https://github.com/lively-community/lively/blob/core-separation/LICENSE) by its authors. Each release includes the complete Lively source for that build. mpv is licensed under GPL, and its source is available from the mpv and shinchiro projects linked above.

Credit for Lively goes to [Dani John (rocksdanister)](https://github.com/rocksdanister) and its contributors.
