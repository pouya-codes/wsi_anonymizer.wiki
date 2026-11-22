# Troubleshooting and FAQ

## Starting the program

**Windows says "Windows protected your PC".**
Click **More info**, then **Run anyway**. This appears because the program is not signed with a paid
certificate. It happens only the first time.

**My antivirus blocks or deletes the program.**
Some antivirus products distrust new unsigned programs. Ask your IT department to allow
`slide-anonymizer-windows.exe`. You can give them the SHA-256 checksum from `SHA256SUMS.txt` on the
[Releases](https://github.com/pouya-codes/wsi_anonymizer/releases) page.

**Mac says the program "cannot be opened", "cannot be verified" or "is damaged".**
Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**, then open the
program again. If there is no *Open Anyway* button, or the Mac says the file is damaged, open
**Terminal** and run this (drag the program onto the Terminal window instead of typing its path):

```bash
xattr -d com.apple.quarantine ~/Downloads/slide-anonymizer-mac-apple-silicon
```

**On the Mac, double-clicking opens a text editor or says "no application".**
The file lost its permission to run. This happens if it was downloaded without the `.zip` or copied
through some cloud drives. Download the `.zip` again and unpack it by double-clicking, or run in Terminal:

```bash
chmod +x ~/Downloads/slide-anonymizer-mac-apple-silicon
```

**"Bad CPU type in executable" on a Mac.**
You downloaded the version for the other kind of Mac. Check Apple menu  → *About This Mac* and download
the Apple chip or Intel version accordingly.

**The window opens and closes immediately.**
Start it from a terminal to see the message: on Windows, open PowerShell and drag the `.exe` into it,
then press Enter; on a Mac, open Terminal and drag the program into it, then press Enter.

## While it runs

**It says "Found 0 slide(s)".**
Check that you dragged in the folder that contains the slides (or folders of slides), not a single
file. Hidden files and folders (names starting with `.`) are skipped. The supported formats are listed
on the [Home](Home) page.

**A slide says FAILED.**
The reason is shown and saved in `anonymization-failed.csv` in the output folder; the other slides are
processed normally. Common reasons:
- *Unknown file format*: the file is damaged, incomplete (still copying?) or not a slide.
- A format variant the anonymization engine does not support yet.

Failed slides are tried again the next time you run the program with the same folders. If a slide keeps
failing, please [open an issue](https://github.com/pouya-codes/wsi_anonymizer/issues) with the error
message (never attach the slide or its label).

**It is slow.**
Most of the time is spent copying data. Copying from a network drive, or to a USB 2 stick, is much
slower than between local or USB 3 / Thunderbolt drives. For very large batches, copy the slides to a
local drive first, or run the program on a computer close to the storage.

**Can I use my computer while it runs? Can it run overnight?**
Yes to both. Stop your computer from going to sleep during long runs (Windows: *Settings → System →
Power*; Mac: *System Settings → Displays / Battery*).

**I closed the window by accident / the computer restarted.**
Start the program again with the same two folders. It continues where it stopped; nothing is lost or
duplicated.

## Results

**Are my original slides changed?**
No. The tool only reads them. Anonymized copies are written to the output folder.

**Is anything uploaded?**
No. The command-line tool works fully offline: the anonymization engine is built into the program and it
never sends data anywhere. The web app runs in your browser and writes to
your disk; even when it is hosted on a server, slides never go to that server.

**How do I know a slide is anonymized?**
Open an anonymized slide in a viewer such as [QuPath](https://qupath.github.io) and check that there is
no label or macro image (in QuPath, the *Image* tab lists the associated images).

**I need to find the original slide for `slide-0042`.**
Look up `slide-0042` in `anonymization-mapping.csv` (column `anonymized_path`). The same row shows the
original file in `original_path`.

**I ran it twice into different output folders. Will numbers clash?**
Numbering only looks at the chosen output folder. To keep one continuous numbering across batches, use
the same output folder for all batches, or pick a starting number with `--start` (command-line tool)
or *Start numbering at* (web app).

**Can I keep the original file names?**
Yes: `--keep-names` in the command-line tool, or untick *Sanitize filenames* in the web app. Only do this
if names and folders contain no patient identifiers.

**Why is the output folder about as big as the input?**
The tissue images are copied unchanged; only labels, macros and metadata are removed, which are small.

**Which formats keep a copy of the original labels?**
SVS, NDPI, BIF, Philips TIFF, generic TIFF and iSyntax. MRXS slides are anonymized, but their label
pictures are not saved yet.

## Web app

**The "Choose output folder" button does nothing / each slide downloads separately.**
Use Chrome or Edge. Firefox and Safari cannot write into a folder, so they fall back to separate
downloads (single-file slides up to 2 GB only).

**OCR does not read the label well.**
OCR works on printed text. Handwriting, very small print and barcodes usually need typing. Try
**Rotate** and **Read again** if the label is sideways.

## Getting help

Questions and bug reports: [GitHub issues](https://github.com/pouya-codes/wsi_anonymizer/issues).
Never post slides, label pictures, the mapping file or anything else with patient information.
