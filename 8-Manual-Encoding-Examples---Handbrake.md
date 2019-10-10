HandbrakePlease see below for A complex example that will convert your library to hevc to save space, maximise quality and retain any chapters or audio and spanish or english subtitles.

1. --encoder x265 --encoder-preset medium --quality 23.0 --vfr --all-audio --aencoder copy --audio-lang-list und --audio-fallback ca_haac --rate auto --crop --auto-anamorphic --keep-display-aspect --all-subtitles --subtitle-lang-list eng,spa --comb-detect --decomb=default
