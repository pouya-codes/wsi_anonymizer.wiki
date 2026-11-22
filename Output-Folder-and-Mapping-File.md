# Output Folder and Mapping File

Both the command-line tool and the web app produce the same output folder:

```
My slides (anonymized)/
├── slide-0001.svs
├── slide-0002.svs
├── slide-0003.mrxs          (MRXS slides keep their data folder next to them)
├── slide-0003/
├── ...
├── anonymization-mapping.csv    PRIVATE
├── anonymization-failed.csv     PRIVATE  (only if some slides failed; command-line tool)
├── labels/                      PRIVATE  (only if you kept the original labels)
│   ├── slide-0001_label.png
│   └── ...
└── macros/                      PRIVATE  (only if you kept the original labels)
    ├── slide-0001_macro.jpg
    └── ...
```

## What to share

| File or folder | Share it? | What it is |
|---|---|---|
| `slide-NNNN.*` | **Yes** | The anonymized slides, with label, macro and identifying metadata removed |
| `anonymization-mapping.csv` | **No** | Links each new name to the original name and folder |
| `labels/`, `macros/` | **No** | Pictures of the original labels and macro images; they show patient names, numbers or barcodes |
| `anonymization-failed.csv` | **No** | Lists original names of slides that could not be anonymized, and why |

The easiest safe way to share: copy only the `slide-*` files (and MRXS data folders) to the drive or
upload location, or move the private files somewhere else before sharing the folder.

**Keep the private files safe.** They are your only way back from `slide-0042` to the original case.

## The mapping file

`anonymization-mapping.csv` opens in Excel or any spreadsheet program. One row per slide:

| Column | Meaning |
|---|---|
| `original_path` | Original file, relative to the input folder (e.g. `Case 114/block A.svs`) |
| `anonymized_path` | New file, relative to the output folder (e.g. `slide-0042.svs`) |
| `original_filename`, `anonymized_filename` | The file names alone |
| `label_files`, `macro_files` | Saved label and macro pictures, if any |
| `anonymized_at` | When the slide was anonymized (UTC) |
| `wsi_anon_version` | Version of the anonymization engine |
| `label_text` | Text read from the label (filled in by the web app's *Read labels* step) |
| `label_status` | `ocr` (read by OCR), `edited`, `reviewed`, or `none` (the slide had no label) |
| `label_ocr_confidence` | How sure the OCR was (0–100) |
| `label_rotation` | How the label picture was turned for reading |

You can add your own columns (for example a study ID); both tools keep them. Later runs into the same
output folder add rows to the same file.

## What exactly is removed

- **Label image**: removed from the slide file.
- **Macro image** (overview photo of the glass slide): removed.
- **Metadata** inside the file: file name, title, barcode, scanner ID, user name, scan date and time,
  and similar fields, depending on the format. Aperio SVS fields such as `Title` (often the case number)
  are replaced with `X`, and dates become `01/01/00`.
- **File name**: replaced with `slide-NNNN` (unless you chose to keep names).
- **Folder names**: not recreated in the output folder (command-line tool by default; web app with
  *Drop source folder names*).

What is **not** changed: the tissue image itself, its resolution, magnification and colour. If someone
wrote on the glass over the tissue, or a sticker covers part of the scanned area, that is part of the
image and stays visible. Spot-check a few slides in a viewer such as QuPath before sharing.

## Slides with no label

Some scanners and public datasets (for example TCGA) produce slides with no label or macro image at all.
These are still processed: the identifying metadata is removed and the slide is renamed. The mapping row
gets `label_status = none`, and the web app's *Read labels* page lists it as "No label found in this
slide".
