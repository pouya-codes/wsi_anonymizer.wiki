# Command-Line Tool

The command-line program anonymizes a **whole folder of slides at once**: hundreds or thousands,
including all sub-folders. It needs no installation and no browser. Despite the name, you do not need
to type any commands: you double-click it and drag your folder into the window.

## 1. Download

Pick the file for your computer:

| Computer | Download |
|---|---|
| Windows 10 / 11 | [slide-anonymizer-windows.exe](https://github.com/pouya-codes/wsi_anonymizer/releases/latest/download/slide-anonymizer-windows.exe) |
| Mac with Apple chip (M1, M2, M3, M4) | [slide-anonymizer-mac-apple-silicon.zip](https://github.com/pouya-codes/wsi_anonymizer/releases/latest/download/slide-anonymizer-mac-apple-silicon.zip) |
| Mac with Intel chip | [slide-anonymizer-mac-intel.zip](https://github.com/pouya-codes/wsi_anonymizer/releases/latest/download/slide-anonymizer-mac-intel.zip) |
| Linux (x86-64) | [slide-anonymizer-linux.tar.gz](https://github.com/pouya-codes/wsi_anonymizer/releases/latest/download/slide-anonymizer-linux.tar.gz) |

Older versions and checksums are on the [Releases](https://github.com/pouya-codes/wsi_anonymizer/releases) page.

**Which Mac do I have?** Apple menu  → *About This Mac*. If it says **Chip: Apple M…**, take the Apple
chip version. If it says **Processor: … Intel …**, take the Intel version.

The download is 65–80 MB because everything the program needs is packed inside it.

## 2. Open it the first time

The program is not signed with a paid Microsoft or Apple certificate, so the first time you open it your
computer warns you. This happens only once.

### Windows

1. Optional: move `slide-anonymizer-windows.exe` from *Downloads* to somewhere convenient, such as the
   Desktop.
2. Double-click it.
3. If a blue box says **"Windows protected your PC"**, click **More info**, then **Run anyway**.
4. A black window opens and asks its first question.

### Mac

1. Double-click the downloaded `.zip` file. It unpacks to `slide-anonymizer-mac-apple-silicon`
   (or `-mac-intel`).
2. Optional: move it from *Downloads* to somewhere convenient, such as the Desktop or *Applications*.
3. Double-click it. macOS says it **cannot be opened** or **cannot be verified**. Click **Done** or
   **Cancel** (not *Move to Trash*).
4. Open **System Settings → Privacy & Security**, scroll down to *Security*, and click **Open Anyway**
   next to the message about `slide-anonymizer`. Confirm with your password or Touch ID if asked.
5. Double-click the program again and click **Open**. A Terminal window opens and asks its first
   question.

On older macOS versions (13 Ventura and earlier) you can instead **right-click** (or Control-click) the
program and choose **Open**, then **Open** again.

After the first time, a normal double-click works.

### Linux

```bash
tar -xzf slide-anonymizer-linux.tar.gz
./slide-anonymizer-linux
```

## 3. Answer the questions

The window asks four questions. You can usually just press **Enter**.

**1. "Drag the folder with your slides into this window, then press Enter"**

Drag your slide folder from File Explorer (Windows) or Finder (Mac) and drop it onto the window. Its
path appears. Press **Enter**. You can also type or paste the path.

All slides in that folder and every sub-folder are found. Other files (spreadsheets, PDFs, …) are
ignored.

**2. "Where should the anonymized copies go?"**

Press **Enter** to create a new folder next to your slide folder called `<your folder> (anonymized)`.
Or drag in a different folder (for example on an external drive) and press **Enter**.

Make sure there is enough free space there: the anonymized copies are about as big as the originals.

**3. "Also keep a copy of the original labels?"**

- Press **Enter** (= no) if you do not need the label pictures.
- Type **y** and press **Enter** to save a picture of each original label and macro image in `labels/`
  and `macros/` inside the output folder. Useful if you later need to check which case a slide came from,
  or to read the label text with the web app. These pictures contain patient information.

**4. "Start?"**

The program shows how many slides it found and their total size. Press **Enter** to start.

## 4. While it runs

Each slide is shown as it is processed:

```
[12/850] Case 2023-114/block A.svs → slide-0012.svs (1.4 GB) ... done (9 s) — about 2.1 h left
```

- Most of the time is spent copying the file, so speed depends on your disks. Expect a few seconds per
  slide from a local or USB 3 drive; network drives are slower.
- You can leave it running and use your computer normally.
- If a slide cannot be anonymized (damaged file, unsupported variant), it says **FAILED**, writes the
  reason to `anonymization-failed.csv` and carries on with the next slide.

When it finishes, it prints a summary and reminds you which files must not be shared. On Windows and
Mac, press **Enter** to close the window.

## 5. Stopping and continuing

You can close the window at any time, for example at the end of the day. To continue, start the program
again and give it the **same two folders**. Slides that are already done are skipped, and numbering
continues where it stopped (`slide-0851`, `slide-0852`, …).

The same works for new slides: add them to the input folder, run the program again with the same two
folders, and only the new ones are processed.

A slide that was interrupted halfway is never left behind as a broken file. It is written under a
temporary name and only renamed when complete, so it is simply redone next time.

## 6. Afterwards

See [Output Folder and Mapping File](Output-Folder-and-Mapping-File) for what each file is and what to
share. In short: share the `slide-NNNN` files; keep `anonymization-mapping.csv`, `labels/`, `macros/`
and `anonymization-failed.csv` private.

To write the label text into the mapping file, open the output folder in the web app's
[Read labels](Web-App#step-2-read-labels) step.

## Shortcut: drag and drop (Windows)

On Windows you can drag the slide folder **onto** `slide-anonymizer-windows.exe` itself. It then uses
the defaults without asking: copies go to `<your folder> (anonymized)` and no label pictures are kept.
It only asks **"Start?"**.

## Advanced: options for scripts

The program can also run from a terminal (PowerShell, Command Prompt, macOS Terminal) without questions,
for example from a script or a scheduled task:

```
slide-anonymizer <input folder> [output folder] [options]

  --keep-names     keep the original file names and folders (default: rename to slide-0001, ...)
  --keep-labels    also save the original label and macro images to labels/ and macros/
  --start <N>      first slide number (default: continue after what is in the output folder)
  --yes, -y        do not ask any questions
  --help, -h       show help
```

If you leave out the output folder, `<input folder> (anonymized)` is used.

Windows PowerShell:

```powershell
.\slide-anonymizer-windows.exe "D:\Tumor bank\batch 1" "E:\Upload\batch 1" --yes
```

macOS Terminal:

```bash
./slide-anonymizer-mac-apple-silicon "/Volumes/Slides/batch 1" "/Volumes/Upload/batch 1" --keep-labels --yes
```

Exit codes: `0` = all slides done, `1` = some slides failed (see `anonymization-failed.csv`),
`2` = could not start (for example the input folder does not exist).

Use `--keep-names` only if your file and folder names contain no patient names, record numbers,
accession numbers, dates of birth or other identifiers.
