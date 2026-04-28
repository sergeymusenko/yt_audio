# yt_audio — YouTube Audio Downloader & Splitter

A **Python** command-line and GUI tool for downloading audio from YouTube as high-quality MP3.  
If the video description contains a tracklist, the audio is automatically split into individual MP3 tracks with proper ID3 tags.

Two versions are available:
- **CLI** — `yt_audio_cli` — command-line interface
- **GUI** — `yt_audio` — graphical interface built with Qt

---

## Features

- Downloads best available audio using **yt-dlp**
- Converts to MP3 via **ffmpeg** (libmp3lame VBR)
- Parses tracklist from video description and splits into tracks
- Writes ID3 tags: title, artist, album, track number
- Real-time progress bar in both CLI and GUI
- Optional `cookies.txt` support for age-restricted or private videos
- Works on **Linux**, **macOS**, and **Windows**

---

## Dependencies

### Python libraries

| Library | Purpose | Install |
|---------|---------|---------|
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | YouTube downloading engine | `pip install yt-dlp` |
| [PyQt6](https://pypi.org/project/PyQt6/) | GUI — Qt6 bindings (recommended) | `pip install PyQt6` |
| [PyQt5](https://pypi.org/project/PyQt5/) | GUI — Qt5 bindings (fallback) | `pip install PyQt5` |
| [PySide6](https://pypi.org/project/PySide6/) | GUI — Qt6 bindings (fallback) | `pip install PySide6` |
| [PySide2](https://pypi.org/project/PySide2/) | GUI — Qt5 bindings (fallback) | `pip install PySide2` |

> Any one of the above Qt libraries is sufficient. PyQt6 is tried first.

### System tools

| Tool | Purpose |
|------|---------|
| [ffmpeg](https://ffmpeg.org/) | Audio conversion and splitting |

---

## Installation

### Ubuntu / Debian

```bash
# 1. Install system dependencies
sudo apt update
sudo apt install python3 python3-pip ffmpeg

# 2. Clone the repository
git clone https://github.com/YOUR_USERNAME/yt_audio.git
cd yt_audio

# 3. Install Python dependencies
pip install -r requirements.txt
# or manually:
pip install yt-dlp
```

**Run CLI:**
```bash
python3 yt_audio_cli https://youtu.be/VIDEO_ID
```

**Run GUI:**
```bash
python3 yt_audio
```

---

### Windows

1. **Install Python 3.10+** from [python.org](https://www.python.org/downloads/)  
   Make sure to check **"Add Python to PATH"** during installation.

2. **Install ffmpeg:**
   - Download from [ffmpeg.org](https://ffmpeg.org/download.html) (Windows builds)
   - Extract the archive and copy `ffmpeg.exe` to a folder, e.g. `C:\ffmpeg\bin`
   - Add `C:\ffmpeg\bin` to your system PATH:  
     *System Properties → Advanced → Environment Variables → Path → New*

3. **Clone or download the repository:**
   ```cmd
   git clone https://github.com/YOUR_USERNAME/yt_audio.git
   cd yt_audio
   ```

4. **Install Python dependencies:**
   ```cmd
   pip install -r requirements.txt
   ```

**Run CLI:**
```cmd
python yt_audio_cli https://youtu.be/VIDEO_ID
```

**Run GUI:**
```cmd
python yt_audio
```

---

## Usage

### CLI

```
python yt_audio_cli <URL> [output_dir] [--cookies cookies.txt]
```

| Argument | Description |
|---------|-------------|
| `URL` | YouTube video or playlist URL |
| `output_dir` | Output folder (default: current directory) |
| `--cookies` | Path to Netscape-format cookies file |

**Examples:**
```bash
# Download to current directory
python yt_audio_cli https://youtu.be/xxxx

# Specify output folder
python yt_audio_cli https://youtu.be/xxxx ~/Music

# Use cookies for restricted content
python yt_audio_cli https://youtu.be/xxxx --cookies cookies.txt
```

### GUI

1. Run `python yt_audio`
2. Paste a YouTube URL into the input field
3. Press **Start** or hit **Enter**
4. Press **Stop** or **Esc** to cancel

Output files are saved to `~/Music/yt_audio` (or `~/Downloads/yt_audio` as fallback).

---

## Cookies (optional)

To download age-restricted or private videos, export cookies from your browser using a browser extension like [Get cookies.txt LOCALLY](https://chromewebstore.google.com/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc) and save the file as `cookies.txt` in the project directory.

---

## Project structure

```
yt_audio/
├── yt_audio      # GUI version (Qt)
├── yt_audio_cli  # CLI version
├── requirements.txt
├── .gitignore
└── README.md
```

---

## License

MIT © 2026 [Sergey V Musenko](mailto:sergey@musenko.com)
