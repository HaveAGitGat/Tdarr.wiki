This page is to cover any specific encoding use cases that you may have, not met by current presets or plugins.

For this capability Tidarr uses Handbrakecli.  Please see the official HandbrakeCLI [command line reference](https://handbrake.fr/docs/en/latest/cli/command-line-reference.html) for a comprehensive list of all options.

## User contributed configurations 
### Maximise quality, save space (Marshalleq)
_Make a high quality HEVC encode, keep all audio as-is, copy English and Spanish Subtitles._
1. --encoder x265 --encoder-preset medium --quality 23.0 --vfr --all-audio --aencoder copy --audio-lang-list und --audio-fallback ca_haac --rate auto --crop --auto-anamorphic --keep-display-aspect --all-subtitles --subtitle-lang-list eng,spa --comb-detect --decomb=default
