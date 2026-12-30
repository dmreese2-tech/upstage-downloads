# Upstage Systems downloads

Release files for the Upstage Systems apps that run on a booth computer, served at
[downloads.upstage.systems](https://downloads.upstage.systems/) by GitHub Pages from this repo.
Only built release files go here, never app source repos.

| App | Version | File |
|---|---|---|
| CueControl | 1.8.0 | `cuecontrol/CueControl-1.8.0.zip` |
| Cue Flash | 2.1.0 | `cue-flash/Cue-Flash-Setup-2.1.0.exe` (Windows), `cue-flash/Upstage-Cue-Flash-2.1.0.zip` (2.0.0 ZIP kept) |
| Prompter server | 1.2.1 | `prompter/Upstage-Prompter-Setup-1.2.1.exe` (Windows), `prompter/Upstage-Prompter-Server-1.2.1.zip` (1.2.0 and 1.1.0 files kept) |
| Mix Assist booth bridge | 1.0.1 | `mix-assist/Mix-Assist-Setup-1.0.1.exe`, `mix-assist/Mix-Assist-1.0.1.zip` |

Checksums are in `SHA256SUMS.txt`. The Windows installer isn't signed yet, so if Windows SmartScreen
warns, choose More info, then Run anyway.

## Adding a new version
1. Build the release in the app's own repo (CueControl and Mix Assist: `npm run package`; Cue Flash: `npm run build:windows` and `npm run build:docs`;
   Prompter: `installer/build.sh`).
2. Copy the file into its folder here, update its row in `index.html` (version, file name, size),
   the table above, and run `sha256sum cuecontrol/*.zip cue-flash/*.zip prompter/* mix-assist/* > SHA256SUMS.txt`.
3. Update the download links on the app's own page. Keep old files for a while if anything links to them.
   Files must stay under 100 MB (GitHub's limit).

The apps themselves are at [apps.upstage.systems](https://apps.upstage.systems/).
