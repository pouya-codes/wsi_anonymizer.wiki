# Web App

The web app does the same anonymization as the [Command-Line Tool](Command-Line-Tool), with buttons
instead of questions. It also has a second step, **Read labels**, that the command-line tool does not
have: it reads the text on the saved label pictures (OCR) or lets you type it, and stores it in the
mapping file.

Although it opens in a browser, **nothing is uploaded**. The page reads your slides from your disk,
anonymizes them inside the browser and writes the copies to a folder on your computer.

## What you need

- **Google Chrome or Microsoft Edge** (Windows, Mac or Linux). These can write straight into a folder
  you choose. In other browsers (Firefox, Safari) each slide is offered as a separate download instead,
  and only single-file slides up to 2 GB work.
- A copy of the app to open. Either:
  - a hosted copy someone runs for your group (the AIM Lab runs one at
    `https://anonymizer.cpathportal.com` for its collaborators, which asks for a password), or
  - your own copy on your computer: see [Run your own copy](#run-your-own-copy) below.

The app has a **Guide** tab with the same instructions; it opens automatically on your first visit.

## Step 1: Anonymize

The *Anonymize* page has three cards.

**1 · Slides**

Click **Add folder** to add every slide in a folder and its sub-folders, or **Add files** to pick
individual slides. You can add more than once. For MRXS slides, add the folder so that the `.mrxs` file
and its data folder are found together.

**2 · Save to**

Click **Choose output folder** and pick or create an **empty folder** for the anonymized copies. The
browser asks for permission to edit files in it; click **Edit files** / **Allow**. Choosing a folder that
already has anonymized slides from an earlier run is fine: numbering continues after them.

**3 · Anonymization**

- **Sanitize filenames to slide-NNNN** (on by default): renames slides to `slide-0001`, `slide-0002`, …
  - **Start numbering at**: the first number. It is filled in automatically to continue after slides
    already in the output folder.
  - **Drop source folder names**: puts every slide at the top of the output folder instead of
    recreating your source folders (folder names like `Smith_John/` can identify patients).
- If you turn renaming off, you must tick **Filenames are free of patient IDs** to confirm the
  original names and folders contain no patient name, record number, accession number, date of birth
  or other identifier.
- **Keep the original label & macro images**: saves a picture of each original label and macro image
  in `labels/` and `macros/` inside the output folder, before they are removed from the slide. You need
  this for Step 2. These pictures contain patient information.
- Tick **I understand residual visual re-identification risk**.

Click **Anonymize & save**. Each slide shows its progress. **Keep the tab open** until all slides are
saved. If you cancel or some slides fail, **Retry remaining** continues with the ones not yet done.

When it finishes, `anonymization-mapping.csv` is saved in the output folder. You can also download the
mapping as CSV or JSON from the page. If you kept the labels, click **Next: read labels**.

## Step 2: Read labels

This step writes the text on each label (case number, block, stain, …) into `anonymization-mapping.csv`,
so you can find which anonymized slide belongs to which case without looking at the pictures. It works on
any output folder that has a `labels/` folder, including one made by the command-line tool.

1. Open **Read labels**. Click **Use "<folder>"** for the folder you just anonymized, or **Open output
   folder** to pick another one (for example, one made by the command-line tool).
2. The page lists each anonymized slide with its label picture and a text box.
   - **OCR** starts automatically and fills in labels that have no text yet. It runs inside your
     browser; the first time it loads about 7 MB of OCR data from the app. Printed labels are read well;
     handwriting usually has to be typed.
   - Correct the text where needed. Click a picture to enlarge it. Use **Rotate** if a label is sideways
     or upside down, and **Read again** to rerun OCR on one label.
   - Tick **Reviewed** when a label's text is correct. OCR never changes reviewed labels.
   - Use the **All / To review / Reviewed** buttons at the top to show only the labels you still need
     to check.
3. Everything is **saved automatically** to `anonymization-mapping.csv` in the folder. You can close the
   page and reopen the same folder later to continue.

Slides that had no label at all are listed as **"No label found in this slide"**.

The CSV is updated carefully: extra columns you add in Excel are kept. If the page says it could not
save, close the CSV in Excel and try again.

## Run your own copy

You can run the web app on your own computer. You need [Node.js](https://nodejs.org) 20 or newer
(the "LTS" installer).

1. Download the code: on the [repository page](https://github.com/pouya-codes/wsi_anonymizer), click
   **Code → Download ZIP** and unpack it (or `git clone` it).
2. Open a terminal (Windows: PowerShell; Mac: Terminal) in the unpacked folder and run:

   ```bash
   npm install
   npm run build
   npx vite preview
   ```

3. Open the address it prints, usually **http://localhost:4173**, in Chrome or Edge.

Next time, only `npx vite preview` is needed. Your slides still never leave your computer: the
`localhost` address is your own machine.

To host it for a group on a server (with HTTPS and optional per-group passwords), see
[docs/development.md](https://github.com/pouya-codes/wsi_anonymizer/blob/main/docs/development.md#hosting-the-web-app).
