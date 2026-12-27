# DownloadLoft Downloads

A download manager for Windows. DownloadLoft splits each file into several parts to download it faster, picks up where it stopped, and takes over downloads from Chrome and Edge. A small button on videos and pictures saves them with one click.

[Download the latest Windows installer](https://github.com/joy1431012/DownloadLoft-Downloads/releases/latest)

![DownloadLoft with three downloads running](images/downloadloft-light.png)

![DownloadLoft in dark mode](images/downloadloft-dark.png)

## Install and use

1. Open **Releases** and download the setup EXE or ZIP. If you downloaded the ZIP, choose **Extract All** first.
2. On Windows 10 or 11 x64, run the setup EXE. Administrator permission is not needed.
3. Open **DownloadLoft**, choose **Connect browser** and follow the steps shown there. You do this once in each browser:
   - Open `chrome://extensions` in Chrome, or `edge://extensions` in Edge.
   - Turn on **Developer mode**.
   - Choose **Load unpacked** and pick the folder that DownloadLoft shows you.
4. Click any download in your browser, or paste a link into DownloadLoft.

### Coming from FetchShelf

DownloadLoft was called FetchShelf before version 1.6.0. The setup replaces it and keeps your download list, settings and unfinished downloads. In your browser, remove the FetchShelf extension, then add the new one as above.

## What it does

- **Faster downloads:** starts with 8 connections per file and adds more, up to 32, while that makes the download faster.
- **Pause and resume:** continues after a lost connection, a restart or a power cut, when the server supports it.
- **Browser downloads:** ZIP, EXE, PDF and other files from Chrome and Edge go to DownloadLoft.
- **Videos:** a button at the side of the video lists the available qualities, plus MP3 and M4A sound. It works on many video sites and with many players built into web pages.
- **Pictures:** point at a picture to save it, in its larger size when the page offers one.
- **Telegram Web:** save videos and pictures from `web.telegram.org`. Files you download there are sorted too.
- **Sorting:** files go to Video, Music, Programs, Compressed, Documents, Images and Other inside your Downloads folder.
- **Popup:** a small window shows everything you started from the browser, with speed and time left.
- **Looks:** light and dark.

![The download popup](images/downloadloft-popup.png)

## Known limits

- Copy-protected (DRM) video, such as Netflix, cannot be downloaded.
- Some videos need you to be signed in to the site in your browser. Use the button on the video there, not a pasted link.
- Telegram channels that turn off saving are respected. Keep the Telegram tab open until a video finishes. The Telegram desktop app is not supported.
- Links that start with `ftp://` are not supported. FTP servers that open as an `http://` web page work.
- Firefox is not supported yet.
- When a video site changes, downloads from it may stop working for a while. DownloadLoft updates its video support by itself.

Download only what you have the right to save, and follow the rules of the site it comes from.

## Privacy

DownloadLoft has no account and collects no usage data. Your files come straight from the site to your PC.

When you start a download from the browser, the extension passes that site's cookies to the app on your PC, so files that need a sign-in can be downloaded. They are used only for that download. DownloadLoft keeps them encrypted with your Windows account until the download finishes or you remove it, and the video tool uses a temporary copy on your PC while it works.

The app also contacts GitHub to get and update its video support.

## Unknown publisher warning

Windows SmartScreen may display **Unknown publisher** because the installer is unsigned. Compare the downloaded file to the [SHA-256 checksums](SHA256SUMS.txt) before running it.

To uninstall, open **Settings > Apps > Installed apps**, choose **DownloadLoft**, and select **Uninstall**. Then remove the DownloadLoft extension from your browser.

## License

DownloadLoft is free to use. Copying, modifying, renaming or reselling it is not allowed. See [LICENSE.txt](LICENSE.txt).

Video support uses yt-dlp, FFmpeg and Deno. They are not part of the installer: DownloadLoft downloads them from their official releases, about 150 MB, the first time it starts. See [third-party notices](THIRD-PARTY.txt).
