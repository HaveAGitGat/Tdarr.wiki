This page is meant to cover any specific encoding use cases that you may have, not met by current presets or plugins.

For this capability. Tidarr uses Handbrakecli.  Please see the official HandbrakeCLI [command line reference](https://handbrake.fr/docs/en/latest/cli/command-line-reference.html) for a comprehensive list of all options.

Please see below for a complex example that will convert your library to hevc to save space, maximise quality and retain any chapters or audio and spanish or english subtitles.
### Maximise Quality, Save space
_Make a high quality HEVC encode, keep all audio as-is, copy English and Spanish Subtitles._
1. --encoder x265 --encoder-preset medium --quality 23.0 --vfr --all-audio --aencoder copy --audio-lang-list und --audio-fallback ca_haac --rate auto --crop --auto-anamorphic --keep-display-aspect --all-subtitles --subtitle-lang-list eng,spa --comb-detect --decomb=default
