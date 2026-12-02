# Babyrus

<p align="center">
  <img src="./babyrus%20logo%203%20jan%202026.png" alt="Babyrus logo" width="300">
</p>

**Babyrus** is a fast, terminal-based productivity and knowledge-management tool for people who enjoy working from the command line. Built with Bash and Whiptail, it lets you organise assets (eBooks, audio and video files), take notes, collect URLs and plan projects, all linked together through tags and associations.

> ⚠️ **Development status:** Babyrus is under active development and workflows may change. For the latest fixes, use the `main` branch.

---

## Features

**Assets**
- Register files individually, from a checklist or in bulk; organise them with tags.
- Search with globs and tag filters; look up files by path.
- Open assets in your configured apps (document viewers, audio and video players).
- Find and remove broken entries, and move assets to another location (**Maintenance → Move Assets**). The asset and notes databases are updated automatically.

**Notes**
- Create, edit, print and delete notes; tag them and filter them with **Do Stuff by Tag**.
- Link notes to assets at saved locations (chapters and pages for documents, time bookmarks for audio and video), to URLs and to projects.
- Open a linked asset or URL straight from a note.

**Projects and goals**
- Project files with nested headings and tasks, comments, status and importance.
- Link notes to projects, keep a shortlist of active projects, print project content.

**Book Builder**
- Build a book from the notes linked to a project, organise it as a numbered outline, and save it as text or PDF.

**Backup and restore**
- One-step `.tar.gz` backups of databases, notes and projects, with restore from a menu.

---

## Getting Started

```bash
git clone https://github.com/gunitinug/babyrus.git
cd babyrus
chmod +x babyrus.sh
./babyrus.sh
```

> **Important:** Babyrus stores its data in the **current working directory**. Always run it from the directory where you want your data to live.

The main menu offers: Manage Assets, Manage Notes, Manage Goals, Set Default Apps, Read Help, Backup Everything, Restore from File and About Babyrus.

---

## First Run

The first time you start Babyrus, it opens the **Set Default Apps** screen before anything else, so that your files, notes and URLs open in apps you actually have installed.

1. A "First run" message appears. Press OK.
2. Choose the app for each file type, the default editor, the URL browser and the PDF converter (the same settings as in [Configuration](#configuration)).
3. Select **Save** and confirm with **Are you sure to proceed?**
4. Babyrus writes your choices into its configuration block, keeps the previous script as `babyrus.sh.bak`, shows "Settings saved" and **exits**.

Start Babyrus again to reach the main menu with your choices in effect.

If you cancel out of the settings menu, or answer **No** at the confirmation, nothing is saved and Babyrus exits. The first-run screen then appears again on the next launch, until you save once.

**How it works.** Babyrus decides whether this is a first run from a flag inside `babyrus.sh`:

```bash
#+++ FIRST RUN +++#
FIRST_RUN=1
#+++ FIRST RUN END +++#
```

| Value | Meaning |
|---|---|
| `FIRST_RUN=0` | First run pending: Babyrus opens Set Default Apps at startup. |
| `FIRST_RUN=1` | Normal start: Babyrus goes straight to the main menu. |

Saving the first-run settings switches the flag from `0` to `1` automatically, so you never need to edit it by hand.

**Running first-run setup again.** Edit `babyrus.sh`, set `FIRST_RUN=0` and start Babyrus. To change your apps at any other time, just use **Main Menu → Set Default Apps**.

**Good to know**
- The flag lives in the script, not in your data directory. Each copy of `babyrus.sh` has its own first run, and replacing the script with a fresh download (or a `git pull` that overwrites it) can bring the first-run screen back.
- Leave the `#+++ FIRST RUN +++#` and `#+++ FIRST RUN END +++#` lines in place. Babyrus finds the flag by these markers.

---

## Dependencies

Requires **Bash 4.4+**, plus:

| Package | Purpose |
|---|---|
| `whiptail`, `dialog` | Menus and checklists |
| `wmctrl` | Window management |
| `xclip` | Clipboard |
| `geany`, `zathura`, `okular`, `mpv`, `xournalpp`, `nano`, `firefox` | Default apps (change them in **Set Default Apps**) |
| `pandoc`, `xelatex`, `kpsewhich` + LaTeX files below | PDF conversion in Book Builder |

Optional until used: `djview4` (DjVu), `xournalpp` and `mpv`.

**Ubuntu**

```bash
sudo apt update
sudo apt install whiptail wmctrl dialog xclip \
    geany zathura okular nano firefox mpv xournalpp \
    pandoc texlive-xetex texlive-latex-extra \
    texlive-fonts-recommended lmodern
```

**Fedora** (`newt` provides `whiptail`; `mpv` may need RPM Fusion)

```bash
sudo dnf install newt wmctrl dialog xclip \
    geany zathura okular nano firefox mpv xournalpp \
    pandoc texlive-xetex texlive-kpathsea \
    texlive-fvextra texlive-lm texlive-zapfding
```

PDF conversion problems? See [Troubleshooting](#troubleshooting). To avoid LaTeX entirely, use LibreOffice as the converter.

---

## Supported File Types

| Kind | Extensions |
|---|---|
| eBooks and documents | `txt`, `pdf`, `epub`, `mobi`, `azw3`, `djvu`/`djv`, `xopp` |
| Audio | `mp3`, `flac`, `wav`, `ogg`, `oga`, `opus`, `m4a`, `aac`, `wma`, `aiff`, `aif`, `ape`, `mka` |
| Video | `mp4`, `mkv`, `avi`, `webm`, `mov`, `wmv`, `flv`, `m4v`, `mpg`, `mpeg`, `ogv`, `3gp` |

All assets share one database (`ebooks.db`) and the same tagging, search and note features.

---

## Configuration

Use **Main Menu → Set Default Apps** to choose the app for each file type, the default editor, the URL browser and the PDF converter (`pandoc` or `libreoffice`). Babyrus only accepts apps that are installed, and saves the previous script as `babyrus.sh.bak` before changing its configuration block. The same screen opens automatically on your [first run](#first-run).

---

## Tips

**Searching.** Tag filters match a literal, case-insensitive substring. File and note filters use globs: `*` matches any characters and `?` matches one (for example `*schaum*` or `/books/*/math*.pdf`). Filters can be combined and reset individually.

**Bookmarks.** Audio and video bookmarks are a name plus a time, for example `Intro:4:30`, `Part two:1:02:15` or a range `Q&A:45:00-52:30`. Opening a note's asset starts playback at the bookmark.

---

## Data and Backups

Registered assets stay where they are; Babyrus stores only their paths.

```text
babyrus/
├── babyrus.sh
├── ebooks.db            # assets (+ ebooks.db.backup)
├── tags.db
|── books-list.db
├── notes/               # note files + metadata/ (notes.db, notes-ebooks.db, notes-tags.db)
├── projects/            # project files + metadata/ (projects.db, shortlist files)
└── urls/urls.db
```

Missing databases are recreated empty at startup, so don't delete them unless you want to reset that data.

**Backup:** *Main Menu → Backup Everything* creates `backup_YYYYMMDD_HHMMSS.tar.gz` in the working directory.
**Restore:** *Main Menu → Restore from File* overwrites matching files with the archive's contents, so back up your current data first.

Archives do **not** include the asset files themselves. Back those up separately, and keep copies of your archives outside the Babyrus directory.

---

## Troubleshooting

**Babyrus won't start, or reports a missing app**
- If you see `You need Bash version at least 4.4`, check `bash --version` and upgrade Bash.
- Babyrus checks `whiptail`, `wmctrl`, `dialog`, `xclip`, the tools of your PDF converter and your configured apps at startup. Install whatever the error names (see [Dependencies](#dependencies)), or pick another app in **Set Default Apps**.
- Apps for DjVu, Xournal++ and audio/video are only reported missing when you open such a file.

**Menus look broken or cut off**
Babyrus tries to maximise the terminal with `wmctrl`. If that fails (or you're on Wayland), maximise the terminal window manually before starting Babyrus.

**PDF conversion in Book Builder fails**
With the default `pandoc` converter, make sure `pandoc`, `xelatex` and `kpsewhich` are installed, then check the LaTeX files:

```bash
for f in fvextra.sty lmodern.sty pzdr.tfm; do echo -n "$f: "; kpsewhich "$f" || echo "NOT FOUND"; done
```

| Missing file | Ubuntu package | Fedora package |
|---|---|---|
| `fvextra.sty` | `texlive-latex-extra` | `texlive-fvextra` |
| `lmodern.sty` | `lmodern` | `texlive-lm` |
| `pzdr.tfm` | `texlive-fonts-recommended` | `texlive-zapfding` |

Alternatively, install `libreoffice` and set the PDF converter to `libreoffice` in **Set Default Apps**.

**A file wouldn't register, or was renamed**
Names containing `| , # : ;` or a leading `-` cannot be stored safely. Babyrus lists the affected files and asks before **renaming them on disk**; it also replaces special characters with `_` and strips ISBN/hash strings. Review the list before confirming.

**Audio or video doesn't start at the bookmark, or won't play**
- `mpv`, `vlc`, `cvlc`, `ffplay`, `mplayer` and `ogg123` seek to the bookmark. `mpg123` seeks approximately; `aplay` and `paplay` cannot seek and play from the start.
- Some command-line players handle only a few formats (`mpg123`: MP3, `aplay`: WAV). If yours can't play a file, Babyrus falls back to another installed player that can.
- Terminal players (for example `mpg123` or `mpv` for audio) run inside Babyrus: press `q` or `Ctrl-C` to stop and return.

**An asset entry points to a file that no longer exists**
Use **Manage Assets → Maintenance → Find Remove Broken Entries**. If the file was only moved, use **Maintenance → Move Assets** next time so the paths stay in step.

**Printing fails with `lpstat: No destinations added.` or "No printers found."**
CUPS has no printer queue configured. Babyrus only lists printers that `lpstat -p` reports as `enabled`.

1. Check that CUPS is running: `systemctl status cups` (start it with `sudo systemctl enable --now cups`).
2. Find your printer's address with `ippfind`, or read it from the printer's display or your router.
3. Add a permanent queue:

   ```bash
   sudo lpadmin -p Printer_Name -E -v ipp://<printer-ip>/ipp/print -m everywhere
   ```

   `-p` is the queue name, `-E` enables it, `-v` is where jobs are sent and `-m everywhere` uses the printer's own driverless (IPP Everywhere) settings.
4. Verify with `lpstat -p -d`. If the printer shows as `disabled`, run `cupsenable Printer_Name`. Remove a queue with `sudo lpadmin -x Printer_Name`.

If a printer used to work and later vanished, its queue was probably temporary and removed when the printer went to sleep or offline. Re-adding it with `lpadmin` as above makes it permanent.

---

## Contributing

Bug reports, feature ideas and real-world testing feedback are welcome on the [GitHub Issues page](https://github.com/gunitinug/babyrus/issues).

## Author

**Logan Lee**: [logan.wonki.lee@gmail.com](mailto:logan.wonki.lee@gmail.com)

## License

Free software under the [GNU General Public License v3](https://www.gnu.org/licenses/gpl-3.0.html). See `LICENSE`.
