[Polski](README.md) · **English**

# TM Suite

Seven free programs for Windows 10 and 11: files, work time, recordings, videos, the desktop and cleaning up the PC. You download TMExplorer and install the others from its window, only the ones you want.

**[Download TMExplorer](https://github.com/GDStudiosTM/tm-suite/releases/latest/download/TMExplorer-instalator.exe)** (19 MB, version 9.0 BETA) · [TM Suite website](https://tmseries.netlify.app)

![The program library in TMExplorer](obrazy/biblioteka-en.png)

## Programs

| Program | What it is for |
| --- | --- |
| **TMExplorer**™ | The place where you install, open and set up the rest |
| **TMTimer**™ | Counts work time, reminds you about breaks and saves the hours to Excel |
| **TMFiler**™ | Files in tabs, previews without opening, search inside documents |
| **TMVizualizer**™ | Your own taskbar, desktop widgets, still and animated wallpapers |
| **TMScreen**™ | Screenshots and clips of the last seconds of a game |
| **TMPlayer**™ | Videos and photos: zoom, slow motion, cutting out a part |
| **TMOptymalizer**™ | Shows what slows the PC down and cleans up unneeded files |

Plug-ins, also free:

| Plug-in | What it adds |
| --- | --- |
| **Full Visual Display**™ | Desktop icons in your own layout (for TMVizualizer) |
| **Full File Up**™ | A file to your phone with a QR code, inside your network (for TMFiler and TMScreen) |

## Installation

1. Run the downloaded `TMExplorer-instalator.exe`.
2. Windows will show a warning, because the installer has no paid signature. Click “More info”, check the file name and choose “Run anyway”.
3. In TMExplorer open the Library and install the programs you need.

The programs work in Polish and English. You need no account and no administrator rights to install them.

## Checking the file

Every release has a `SHA256.txt` file. To see the checksum of your file, type this in PowerShell in the folder with the installer:

```powershell
Get-FileHash .\TMExplorer-instalator.exe
```

If it differs from the one in the release, don't run the file. TMExplorer downloads new versions from here by itself and installs them before a program opens. It accepts only packages signed by the author.

## This is a BETA

9.0 is the first version for everyone. The programs are tested, but on another computer a mistake we don't know yet may show up. Keep copies of important files.

Describe a bug or an idea in [Issues](https://github.com/GDStudiosTM/tm-suite/issues/new/choose). Say which program, which version and what happened. Cover anything private before you add a screenshot.

## Code and terms

The code is closed, so it isn't in this project. You can use the programs for free, at home and at work. Full text: [terms of use](TERMS.md) and [privacy policy](PRIVACY.md).

A large part of the code is made with the help of AI. What the programs do is decided by a person.

© 2026–2027 Good Production Studios™. The ™ sign next to the names of programs and plug-ins means that Good Production Studios™ uses them as trade marks; they are not registered. Windows and Excel are trademarks of Microsoft.
