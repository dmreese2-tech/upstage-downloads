# Upstage Systems downloads

Release files for the Upstage Systems apps that run on a booth computer, served at
[downloads.upstage.systems](https://downloads.upstage.systems/) by GitHub Pages from this repo.
Only built release files go here, never app source repos.

| App | Version | File |
|---|---|---|
| CueControl | 1.8.2 | `cuecontrol/CueControl-Setup-1.8.2.exe` (Windows), `cuecontrol/CueControl-1.8.2.zip` (1.8.1 installer and ZIP, 1.8.0 and 1.7.0 ZIPs kept) |
| Cue Flash | 2.1.0 | `cue-flash/Cue-Flash-Setup-2.1.0.exe` (Windows), `cue-flash/Upstage-Cue-Flash-2.1.0.zip` |
| Prompter server | 1.2.1 | `prompter/Upstage-Prompter-Setup-1.2.1.exe` (Windows), `prompter/Upstage-Prompter-Server-1.2.1.zip` (1.2.0 and 1.1.0 files kept) |
| Mix Assist booth bridge | 1.0.3 | `mix-assist/Mix-Assist-Setup-1.0.3.exe`, `mix-assist/Mix-Assist-1.0.3.zip` (1.0.2 and older files kept) |

Checksums are in `SHA256SUMS.txt`. The Windows installer isn't signed yet, so if Windows SmartScreen
warns, choose More info, then Run anyway.

## Adding a new version
1. Build the release in the app's own repo (CueControl: `node installer/stage.mjs` and `makensis installer/cuecontrol.nsi`, then `npm run build` in `demo/` for the ZIP;
   Mix Assist: `npm run package`; Cue Flash: `npm run build:windows` and `npm run build:docs`;
   Prompter: `installer/build.sh`).
2. Copy the file into its folder here, update its row in `index.html` (version, file name, size),
   the table above, and run `sha256sum cuecontrol/* cue-flash/*.zip cue-flash/*.exe prompter/* mix-assist/* > SHA256SUMS.txt`.
3. Update the download links on the app's own page. Keep old files for a while if anything links to them.
   Files must stay under 100 MB (GitHub's limit).

The apps themselves are at [apps.upstage.systems](https://apps.upstage.systems/).
