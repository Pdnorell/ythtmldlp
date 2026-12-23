# yt-dlp Command Builder

A web page that writes [yt-dlp](https://github.com/yt-dlp/yt-dlp) commands for you. Paste a video link, pick what you want, then copy the command into your terminal. It's made for music teachers who need listening recordings, projector videos and short clips, and who don't write code.

![The page, showing its 5 numbered steps](docs/screenshot.png)

## How to use it

1. Download `yt-dlp_Command_Builder.html` and open it in your browser.
2. Follow the 5 steps on the page.

Steps 1 and 2 are only needed the first time on each computer. Your files show up in a `YTDLP` folder on your Desktop.

The page itself doesn't download any videos. It only writes the command. yt-dlp does the work on your computer.

## What setup does

Setup needs no installer and no admin rights. It downloads these programs into a folder named `yt-dlp` in your user folder:

| Program | What it's for | Where it comes from |
| --- | --- | --- |
| yt-dlp | Downloads the video or audio | [yt-dlp releases](https://github.com/yt-dlp/yt-dlp/releases) |
| ffmpeg and ffprobe | Convert, trim and merge files | Windows: [yt-dlp FFmpeg builds](https://github.com/yt-dlp/FFmpeg-Builds). Mac: [Martin Riedl's builds](https://ffmpeg.martin-riedl.de) |
| Deno | yt-dlp needs it for YouTube | [Deno releases](https://github.com/denoland/deno/releases) |

It also writes a small settings file, `yt-dlp.conf`, in the same folder. That file tells yt-dlp where the other programs are and where to save your downloads.

**To update:** run setup again.

**To remove it:** delete the `yt-dlp` folder in your user folder. Your downloads in `YTDLP` on the Desktop aren't touched.

## School and work computers

Many districts block programs that IT hasn't approved. If you see "This program is blocked by group policy", use a personal computer and move the finished files over with OneDrive or a USB drive. Please don't try to get around the block.

## What's been tested

| Computer | Status |
| --- | --- |
| Windows (PowerShell) | Works |
| Windows (Command Prompt) | Not tested on a real computer yet |
| Mac | Not tested on a real computer yet |

The page has a section called "If something goes wrong" that covers the common error messages.

## Changing the page

Everything is in one file, `yt-dlp_Command_Builder.html`. There's nothing to build. Edit it in VS Code, save, and refresh your browser. The code has comments. Search for these names to find each part:

| Search for | What it controls |
| --- | --- |
| `const PRESETS` | The quick pick buttons |
| `const SETUP` | The setup commands for each computer |
| `const PROGRAM` | How each computer starts yt-dlp |
| `function build` | How your choices become a command |
| `If something goes wrong` | The help messages |

If you change the layout, replace `docs/screenshot.png` too.

## Using it fairly

Only download what you have the right to use. YouTube's terms limit downloading. Copyrighted recordings are for your own teaching, not for reposting.
