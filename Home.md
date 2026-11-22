# WSI Anonymizer

WSI Anonymizer de-identifies **whole-slide images** (digital pathology slides) before you share them,
for example before uploading them to a research data repository.

For each slide it:

- removes the **slide label** (the sticker with the patient or case number) and the **macro image**
  (the overview photo of the whole glass slide, which often shows the label too),
- removes **identifying metadata** stored inside the file: file name, title, barcode, scanner ID,
  user name, scan date and time,
- renames the slide to `slide-0001`, `slide-0002`, … (you can turn this off),
- records the old and new names in a file called `anonymization-mapping.csv`, so you can always find
  the original slide again.

**Your original slides are never changed**: anonymized copies go into a new folder. **Nothing is
uploaded**: everything happens on your own computer.

Supported formats: Aperio SVS, Hamamatsu NDPI, 3DHISTECH MRXS, Ventana BIF, Philips TIFF and iSyntax,
generic TIFF.

## Which version should I use?

Both versions do exactly the same anonymization and produce the same output folder.

| | **Command-line program** | **Web app** |
|---|---|---|
| Runs on | Windows, Mac, Linux | Chrome or Edge on Windows, Mac, Linux |
| Installation | None: download one file and double-click it | None to use it; someone has to host it, or you run your own copy |
| Best for | Whole folders, hundreds or thousands of slides, long unattended runs | Point-and-click use for smaller batches |
| Read labels (OCR or type the label text into the mapping file) | No | Yes |
| Guide | [Command-Line Tool](Command-Line-Tool) | [Web App](Web-App) |

Many people use both: the command-line program for the bulk anonymization, then the web app's
*Read labels* step if they need the label text written into the mapping file.

## Pages

1. [Command-Line Tool](Command-Line-Tool): download, first start on Windows and Mac, the questions it
   asks, stopping and continuing, options for scripts
2. [Web App](Web-App): anonymize and read labels in the browser, and how to run your own copy
3. [Output Folder and Mapping File](Output-Folder-and-Mapping-File): what each file is, what you may
   share and what you must keep private
4. [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
5. [Building from Source](Building-from-Source): for developers

## Important: before you share

Do **not** share these from the output folder. Keep them somewhere safe; they are your key back to the
original slides:

- `anonymization-mapping.csv`
- the `labels/` and `macros/` folders (if you chose to keep the original labels)
- `anonymization-failed.csv` (if some slides failed)

Removing labels and metadata does not remove every possible way to identify a slide. For example,
handwriting or a sticker on the tissue area of the glass is part of the image itself. Spot-check your
slides and follow your institution's data-sharing rules.
