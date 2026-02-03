A powerful, user-friendly desktop application for downloading YouTube videos and audio. Built with Python, PyQt5, and yt-dlp, it offers a "Premium" experience with a dark mode UI, batch processing, and embedded dependencies for standalone usage.

![YouTube Downloader](assets/icon.ico)

## Features

- **Batch Downloading**: Download multiple videos at once by pasting links (one per line).
- **Format Options**:
  - **MP4**: 480p resolution (optimized for compatibility and speed).
  - **MP3**: 128kbps audio (automatic extraction and conversion).
- **Dark Mode UI**: Sleek and modern interface using `qdarkstyle`.
- **Custom Download Path**: Choose exactly where your files are saved.
- **Standalone Executable**: Runs on Windows without requiring Python installed (FFmpeg included).
- **Auto-Updater**: Automatically updates the `yt-dlp` core engine on startup (when running from source).

## Installation

### Option 1: Standalone Executable (Windows)
No installation required. Just unzip and run.
1. Download the latest release.
2. Extract the folder.
3. Run `YoutubeDownloaderPremium.exe`.

## Built With

- [Python 3](https://www.python.org/)
- [PyQt5](https://pypi.org/project/PyQt5/) - GUI Framework
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) - Media Downloading Engine
- [FFmpeg](https://ffmpeg.org/) - Multimedia Processing

## License

This project is open source and available under the [MIT License](LICENSE).
