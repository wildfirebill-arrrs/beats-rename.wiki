# FAQ

**Q: Does it rename files in place on the seedbox?**
A: Yes. Consider backing up first.

**Q: Can it identify tracks without tags?**
A: MusicBrainz lookup uses metadata/filename search. AcoustID fingerprinting (requires fpcalc) is not included.

**Q: Which audio formats are supported?**
A: mp3, flac, m4a, aac, ogg, opus, wav, wma, ape, aiff, alac, dsf, and more.

**Q: How do I set the home directory?**
A: Set the `ROOT_DIR` env var before starting. See [Seedbox Setup](Seedbox-Setup).

**Q: Why does MusicBrainz sometimes return wrong matches?**
A: Enrichment is confidence-gated (score >= 95 + word overlap). Disable "Enrich via MusicBrainz" if results are unreliable.