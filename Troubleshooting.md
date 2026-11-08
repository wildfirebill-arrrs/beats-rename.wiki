# Troubleshooting

## `mediainfo: command not found`
Install mediainfo or ensure it's on PATH. On Ultra.cc, check with `mediainfo --version`.

## Login doesn't work
- Hard-refresh the page (Ctrl+F5).
- Confirm password from `.auth` file or console output.
- Check browser console (F12) for JS errors.

## Path traversal / "Path outside allowed root"
`ROOT_DIR` restricts browsing. Set it to the folder you want to browse.

## Port already in use
Set a different `PORT` env var.

## MusicBrainz rate limits
MusicBrainz limits requests. Avoid hammering; enrichment is per-file.