# Usage

## Modes

### Local (drag & drop)
1. Switch to **Local** mode.
2. Drag & drop audio files onto the dropzone (or click to select).
3. Click **Analyze** to extract MediaInfo tags.
4. Adjust the **Template** and toggle **MusicBrainz enrichment** / **Rename non-music**.
5. Click **Rename**, then **Download ZIP**.

### Seedbox (browse home)
1. Switch to **Seedbox** mode.
2. Browse folders with `..` and click directory names.
3. Check the files you want (audio + non-music).
4. Click **Analyze**, then **Rename** (renames in place).

## Rename Template
Tokens: `{track}`, `{track:2}` (zero-pad), `{title}`, `{artist}`, `{album}`, `{albumartist}`, `{year}`, `{genre}`, `{disc}`, `{composer}`, `{filename}`, `{ext}`, `{duration}`, `{folder}`.

Example: `{track:2} - {artist} - {title}` → `04 - Allan Gallego - Stargate.flac`

## Non-music files
Files whose extension is not an audio format are renamed to the parent folder name + original extension (e.g. `Album Name.jpg`). Toggle with "Rename non-music to folder name". Conflicts get `(1)`, `(2)` suffixes.