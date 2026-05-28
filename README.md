# StreamVideoDownloader
Windows 11 desktop app to download streaming videos from web pages, including **YouTube** and **LinkedIn** posts. Built with WPF (.NET 8) and [yt-dlp](https://github.com/yt-dlp/yt-dlp).

## Features

- Paste a page URL (or use **Paste** from the clipboard)
- **Analyze** finds videos on the page
- **Audio only — save as MP3** extracts sound and converts to MP3 (requires ffmpeg; downloaded automatically on first MP3 download if not already on PATH)
- **Download now** or **Schedule** (up to 5 scheduled items)
- Up to **5 simultaneous** active downloads
- Choose a **download folder** — saved in `%AppData%\StreamVideoDownloader\settings.json` for next launch
- **Pause** / **Resume** (uses yt-dlp `--continue` on partial files)
- Queue statuses: Scheduled, Downloading, Paused, Done (and Failed on errors)
- **Clear done** removes finished items from the list only (files stay on disk)
- **Remove** stops and removes a queue item
- Progress: percentage bar when total size is known; otherwise downloaded amount (KB/MB/GB)

## Requirements

- Windows 10/11
- [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0)
- Internet access (first run downloads `yt-dlp.exe` into `%AppData%\StreamVideoDownloader\tools\`; first MP3 download may also download `ffmpeg.exe` there unless ffmpeg is already on your PATH)

## Build and run

```powershell
cd c:\TestProjects\StreamVideoDownloader
dotnet build
dotnet run --project StreamVideoDownloader
```

## Notes

- **LinkedIn** and some sites may require you to be logged in; if a download fails, try exporting cookies for yt-dlp (see yt-dlp documentation).
- Only download content you have the right to save.
- `yt-dlp` is updated automatically on first launch from the official GitHub release.
