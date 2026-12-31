# Download PixelKestrel

**Windows x64** · [Microsoft .NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)

**Free for any use, including personal and commercial work.**

PixelKestrel 0.1.34 · [Download Setup](https://github.com/TheActualJeff/PixelKestrel/releases/download/v0.1.34/PixelKestrel-Setup-v0.1.34.exe) · [Download portable](https://github.com/TheActualJeff/PixelKestrel/releases/download/v0.1.34/PixelKestrel-v0.1.34.exe) · [SHA-256 checksums](https://github.com/TheActualJeff/PixelKestrel/releases/download/v0.1.34/SHA256SUMS.txt)

Both downloads are unsigned. Windows may display a warning.

Both editions include the [updated third-party notices](THIRD-PARTY-NOTICES.txt). You can also read them in **Help → About PixelKestrel → Third-party Notices**.

| Edition | Which should I choose? |
| --- | --- |
| **Setup** | Recommended for regular use. Choose shortcuts and optional Open With integration. Close PixelKestrel before upgrading. |
| **Portable** | Run the executable from a writable folder without running Setup. Settings are saved beside the executable. The thumbnail cache uses local app data by default. |

If you install the runtime yourself, choose **.NET Desktop Runtime** for **Windows x64** on the Microsoft download page. The portable edition also requires this runtime.

## Checking for updates

Use **Help → Check for Update**. To check automatically, enable **Settings → General → Startup → Check for updates on startup**. This is off by default. Startup checks contact GitHub and prompt only when a newer stable release is available.

Choose **Later** to skip the download. On an installed copy, **Download and Install** checks Setup against GitHub’s published SHA-256 digest before launching it. Windows may ask for approval or block unsigned software. After a successful upgrade, Setup reopens PixelKestrel unless Windows requires a restart. Portable users can choose **View Downloads** to get the next version manually.

## After installation

**Folder Colour** — Right-click a folder and choose **Folder Colour**. Pick a colour, rename the six labels under **Edit Labels…**, or use **Clear Colour**. The colours appear in the folder tree and gallery and stay local to PixelKestrel.

**Save Frame** — Open an animated GIF or WebP in the viewer. Move the pointer to show the pause and save buttons, or right-click and choose **Save Current Frame As…**. Save the displayed frame as a full-resolution PNG with transparency. Use the play button to resume paused playback.

- **Amiga IFF** — Open .iff, .ilbm or .lbm images through the file browser. Setup can add these extensions to Open With. See [Supported formats](README.md#supported-formats) for details.
- **Fullscreen** — Right-click to add the displayed image to the Basket or delete it. Delete in a manual collection removes membership only. Linked collections are read-only.
- **Customization** — Right-click the toolbar or status bar and choose **Configure Layout** to open its settings.
- **Menu Bar** — Use the toolbar button to hide the menu. Press **F10** to bring it back. Add the button to a saved layout under **Settings → Interface → Toolbars**.

- **Custom sorting** — Drop images between thumbnails to save a custom order for that folder. Dropping onto a folder targets it for file transfer.
- **Collections and favorite folders** — Drag to reorder. Use the wheel while dragging, press Escape to cancel, or right-click a row for Move Up and Move Down.

- **PixelShrike** — With PixelShrike installed, select a supported image and click **Send to PixelShrike** or press **Ctrl+E**. The button is hidden when the editor is unavailable.

- **Live Collections** — Right-click a folder and choose **Create Live Collection from Folder**. Include subfolders to follow nested folders. A green dot means updates are active.
- **ComfyUI** — Drag a compatible PNG with embedded workflow data onto the ComfyUI canvas to load the workflow. ComfyUI is a separate application.
- **Cache** — Use **Build Thumbnail Cache** to continue a previous job. **Rebuild** clears the current previews first. Changing the cache location leaves existing previews in the old location.
- **File management** — Review checked files before moving them to the Recycle Bin. Uncheck any you want to keep.

[Back to PixelKestrel](README.md) · [Third-party notices](THIRD-PARTY-NOTICES.txt)
