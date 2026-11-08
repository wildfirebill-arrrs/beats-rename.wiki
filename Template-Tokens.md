# Rename Template Tokens

| Token | Description |
|---|---|
| `{track}` / `{track:N}` | Track number (zero-padded with `:N`) |
| `{title}` | Track title |
| `{artist}` | Artist / performer |
| `{album}` | Album name |
| `{albumartist}` | Album artist |
| `{year}` | Year / recorded date |
| `{genre}` | Genre |
| `{disc}` | Disc number |
| `{composer}` | Composer |
| `{filename}` | Original filename |
| `{ext}` | File extension |
| `{duration}` | Duration |
| `{folder}` | Parent folder name |

## Zero-padding
`{track:2}` pads to 2 digits: `4` → `04`. Use `{track:3}` for 3 digits.

## Sanitization
Illegal filename characters (`<>:"/\|?*`) and control chars are stripped; whitespace collapsed.