# Building from Source

For developers. Users can download ready-made programs from the
[Releases](https://github.com/pouya-codes/wsi_anonymizer/releases) page.

## Requirements

- [Node.js](https://nodejs.org) 20 or newer
- [Deno](https://deno.com) 2.x, only to compile the stand-alone programs

## Build

```bash
git clone https://github.com/pouya-codes/wsi_anonymizer.git
cd wsi_anonymizer
npm install

npm run dev              # web app with hot reload, http://localhost:5173
npm run typecheck        # type-check the web app and shared code
npm run build            # web app -> dist/ (static files)

npm run build:cli        # command-line bundle -> cli/dist/slide-anonymizer.mjs
node cli/dist/slide-anonymizer.mjs --help

npm run build:cli-exe    # stand-alone programs for all platforms -> cli/dist/
```

`build:cli-exe` cross-compiles every platform from one machine with `deno compile`:

| Output | Platform |
|---|---|
| `slide-anonymizer-windows.exe` | Windows x86-64 |
| `slide-anonymizer-mac-apple-silicon` | macOS arm64 (ad-hoc signed) |
| `slide-anonymizer-mac-intel` | macOS x86-64 (ad-hoc signed) |
| `slide-anonymizer-linux` | Linux x86-64 |

If Deno is not on your `PATH`, use `DENO=/path/to/deno npm run build:cli-exe`.

## How it fits together

- `src/upload/` holds the anonymization code shared by both versions: the EMPAIA WSI-anon WebAssembly
  wrapper (`wsiAnon.ts`), label/macro extraction and the extra metadata scrub
  (`associatedImages.ts`), renaming (`anonymizeNames.ts`) and the mapping CSV (`mappingCsv.ts`).
- `src/` is the Vue 3 web app. It reads and writes files with the browser's File System Access API.
- `cli/` is the command-line program. `cli/diskFile.ts` gives the shared code a file-backed `Blob`
  look-alike so multi-GB slides are read in pieces; `cli/png.ts` encodes label pictures without a
  browser canvas. `cli/build.mjs` bundles everything, including the WebAssembly, into one file with
  esbuild, then compiles it with Deno.
- `vendor/wsi-anon/` is EMPAIA WSI-anon 0.4.32 (MIT), built for WebAssembly.

More detail on the anonymization steps, code layout and hosting the web app:
[docs/development.md](https://github.com/pouya-codes/wsi_anonymizer/blob/main/docs/development.md).

## Publishing a release

GitHub Actions (`.github/workflows/release.yml`) builds and smoke-tests the programs on every push to
`main` and on pull requests; the programs are kept as workflow artifacts for 14 days.

To publish a release:

1. Bump `VERSION` in `cli/anonymize-cli.ts` (and `version` in `package.json`), commit and push.
2. Tag and push the tag:

   ```bash
   git tag v1.0.1
   git push origin v1.0.1
   ```

3. The workflow creates a GitHub Release with `slide-anonymizer-windows.exe`,
   `slide-anonymizer-mac-apple-silicon.zip`, `slide-anonymizer-mac-intel.zip`,
   `slide-anonymizer-linux.tar.gz` and `SHA256SUMS.txt`.

The download links in the README and wiki (`/releases/latest/download/<file>`) always point to the newest
release, so they do not need updating.

The macOS and Linux programs are shipped in archives because browsers drop the executable permission on
downloaded files.

## Code signing (not done yet)

The programs are not signed, so Windows SmartScreen and macOS Gatekeeper warn on first start. Removing
the warnings needs:

- **macOS**: an Apple Developer ID certificate (Apple Developer Program), signing with `codesign` and
  notarization with `xcrun notarytool`, on a Mac or a macOS GitHub runner.
- **Windows**: an Authenticode code-signing certificate, signing with `signtool` or a cloud signing
  service.
