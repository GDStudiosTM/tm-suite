# TM Suite privacy policy

Effective from: 1 January 2027 · TMExplorer, TMTimer, TMFiler, TMVizualizer, TMOptymalizer, TMScreen, TMPlayer, Full Visual Display, Full File Up

**In short:** the TM Suite programs run on your computer. The author runs no server and does not collect, receive or sell your data. The programs have no ads, analytics or “telemetry”. They connect to the internet to check for updates and when you use a feature that needs it (listed in point 3).

## 1. Who is responsible for the programs

TM Suite is a project of one person, published free of charge under the name Good Production Studios™. “The author” in this text means the creator of Good Production Studios™. Contact: gdstudiotm@gmail.com.

## 2. What the programs save on your computer
- Program settings and data in the `%APPDATA%\TMT` folder (e.g. look, bars, shortcuts, text snippets, picked colors, notification history, the list of programs to start).
- TMTimer: work time in Excel files – in the folder you choose in TMTimer (e.g. on Google Drive if you have it on your computer; the files are then moved by your Google Drive app, not by TM Suite) or on this computer. Notes are plain .txt files (by default Documents\TMT Notatnik). Clipboard history stays only on this computer, encrypted by Windows (DPAPI) – you can turn it off or clear it.
- TMFiler: names and text of files in the folders you choose for fast search (`%APPDATA%\TMT\TMFiler`). The “Save as” window reads the address of the site a downloaded file came from (Windows saves it) to suggest a folder. It also remembers whether the “First steps” card on the Start page was closed.
- TMOptymalizer: the results of the last computer check and the Windows settings you changed (so they can be restored). It only shows the list of programs, processes and big files – it saves nothing from it. Autopilot and the automatic Game mode keep a short log of what they did (e.g. the name of the detected game and the changed setting) – the last 80 entries, only on this PC.
- TMScreen: screenshots and clips in the Pictures\TMScreen and Videos\TMScreen folders (or the ones you choose), the library list with the name of the game or program a screenshot came from, and thumbnails. When background recording is on, the last minutes of the picture and computer sound are kept in the temporary folder `%LOCALAPPDATA%\TMT\tmscreen_bufor` and are constantly overwritten – a clip is created only when you save it. The microphone and camera are recorded only when you turn them on in TMScreen (the microphone goes on a separate audio track), and a whole-session recording is made only after you click “Record”. Recording works only while TMScreen is running, and you can turn it off in its settings. The “Game time” page only reads TMTimer files on this PC. “Share” → “Windows” opens the Windows share window – the file is sent only by the app you pick there.
- TMVizualizer: reads unread notification counts for taskbar icons from the Windows notification center – numbers only, no content, and only when Windows Settings allow it. It saves nothing from them.
- Full Visual Display (a TMVizualizer plug-in – only when you add it): reads the desktop icons, the Downloads folder, game shortcuts from the Start menu and the number of files in the Recycle Bin to show them in widgets. It sends none of this. It saves only what you choose: icon frames and symbols, pinned shortcuts and widget folders (in the suite settings folder). When you change the look of a folder or shortcut on the desktop in the Desktop editor, the plug-in saves the new icon in the suite settings folder and sets it for that folder (a hidden desktop.ini file) or shortcut – it backs up the shortcut first. The contents of folders and files stay untouched, and “Restore the Windows look” undoes the change. When you move icons in the Desktop editor and click “Save”, the plug-in sets their places on the desktop (just like dragging them with the mouse) and turns off “Auto arrange icons” and “Align icons to grid” in Windows – it remembers the previous places, and “Restore the previous layout” brings them back. When you drag files onto a widget (e.g. a pop-out folder), the plug-in remembers only their paths – the files stay where they were.
- File check (TMExplorer): when checking for updates, it calculates checksums of the installed programs' files and compares them with the update package – only on this computer, it sends nothing.
- Error logs (.log files) – a description of the program error, without the contents of your files. They help fix bugs; nobody sends them automatically.
- The DeepL translator key, if you enter one – on this computer, encrypted by Windows (DPAPI), so only your Windows account can read it.

## 3. When data leaves your computer

The data goes straight from your computer to the given service, not to the author, and that service's privacy policy applies. Every service your computer connects to sees the IP address of your connection – that is how the internet works.
- **Updates (TMExplorer)** – after starting and every hour TMExplorer checks whether there is a new version and downloads it from the official releases on GitHub. The programs and plug-ins only run in their newest version, so this check can't be turned off. It sends only its own version number, with no identifier and no information about you. Like any server, GitHub sees the IP address the download comes from. Without internet, the programs keep working in the version you have.
- **Weather (TMVizualizer)** – the town name or its coordinates go to Open-Meteo. [Open-Meteo terms](https://open-meteo.com/en/terms).
- **Translator (TMExplorer, when you add a DeepL key)** – the selected text goes to DeepL. [DeepL privacy policy](https://www.deepl.com/privacy).
- **ffmpeg (TMScreen, TMFiler)** – when you click “Install ffmpeg”, the Windows Package Manager (winget) downloads it from the official package. TMScreen screenshots and clips are not sent to the internet.
- **mpv (TMPlayer)** – the playback engine. When you click “Install”, the Windows Package Manager (winget) downloads it. TMPlayer remembers its settings and the place where you stopped watching a video, only on this PC.
- **Full File Up (plug-in)** – the QR code and the link open an address on your PC that is visible only in your network. Only the files you select can be downloaded, for 30 minutes or until you click “Stop”. Files go straight from the PC to the phone, without the internet and without any server of the author. Anyone who has the link and is in the same network can download them.
- **Program windows (Microsoft Edge WebView2)** – the windows are drawn by a Windows component made by Microsoft. It includes Microsoft Defender SmartScreen, which may collect information and send it to Microsoft, and the component itself sends diagnostic data to Microsoft. The author does not receive any of it. Details: [data and privacy in WebView2](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/data-privacy), [Microsoft privacy statement](https://aka.ms/privacy).
- **Web search (TMExplorer)** – opens your browser with the search engine you chose (Google, Brave or DuckDuckGo).

## 4. How to delete data and withdraw consent
- Delete the `%APPDATA%\TMT` folder to erase all program settings and data.
- Uninstall the programs in TMExplorer or delete their files.
- Remove the plug-in in TMExplorer → Plug-ins. Removing it restores the Windows power setting it changed and shows the desktop icons again.

## 5. Your rights

The author has none of your data from the programs, so there is nothing to share, correct or delete – you have everything on your side. If you write to the author, your address and message are used only to reply and are deleted on request. You also have the right to complain to the data protection authority (in Poland: Prezes Urzędu Ochrony Danych Osobowych).

## 6. Website

The TM Suite website has no cookies, ads or analytics. It only remembers the language and the light or dark look in your browser. The companies whose servers host the site (Netlify) and the downloads (GitHub) store visitors' IP addresses for security reasons – see the [Netlify privacy statement](https://www.netlify.com/privacy/) and the [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## 7. Children

The programs collect no data about anyone, children included. They don't require creating any account.

## 8. Changes

A new version of this policy comes with a program update and has a new date at the top.
