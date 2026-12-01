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

PDF conversion problems? See
