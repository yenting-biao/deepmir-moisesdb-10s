# MoisesDB 10 s stem-removal clips

10-second excerpts of MoisesDB songs, used by workstream E3 of the DeepMIR
Team 10 final project ("Is the Judge Listening? Audio-Grounded Verification
for Text-to-Music Evaluation"). For each song there is the full mix of the
excerpt and one mix per stem with that stem left out.

This repository is meant to be a git submodule of the project repository,
checked out at `data/moisesdb_10s/`. The project's manifests refer to the
clips by the relative path `data/moisesdb_10s/clips/<name>.wav`.

## Contents

| Path | What it is |
|---|---|
| `clips/<song_id>_10s__full.wav` | Full mix of the 10 s excerpt (113 songs) |
| `clips/<song_id>_10s__no_<stem>.wav` | The same excerpt with `<stem>` left out (635 clips) |
| `clips_metadata.jsonl` | One line per song: song, artist, genre, clip path, stem-removed paths |

Audio: WAV, 44.1 kHz, stereo, 16-bit PCM, 10.000 s.

## How the clips were made

The clips were generated from MoisesDB v0.1 with
`experiments/e3/moisesdb/extract_10s_clip.py` of the project repository
(script as of commit `f47a69c`):

```bash
uv run --project experiments/e3/moisesdb \
    experiments/e3/moisesdb/extract_10s_clip.py \
    --dataset-root data/moisesdb_v0.1 \
    --output-root data/moisesdb_10s \
    --allow-partial
```

Changes from the original MoisesDB material:

- Each song is cut to one 10 s window, chosen by the script's per-second
  stem activity scan.
- The stems are mixed into a full mix, and into leave-one-stem-out mixes
  that each drop one stem.
- If any mix of a song peaks above 0.98, all mixes of that song are scaled
  down by the same gain (`--target-peak 0.98`). Otherwise the level is
  unchanged.

Do not overwrite a clip in place. The MQAScore audio cache is keyed by file
path, so a changed clip at an old path is silently ignored. Add new files or
a new version instead.

## License and attribution

The clips are derived from **MoisesDB** by Moises Systems, Inc. (music.ai):

> Igor Pereira, Felipe Araújo, Filip Korzeniowski, and Richard Vogl.
> "MoisesDB: A dataset for source separation beyond 4-stems."
> In *Proceedings of the 24th International Society for Music Information
> Retrieval Conference (ISMIR)*, 2023.

MoisesDB is distributed under the
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International
License](https://creativecommons.org/licenses/by-nc-sa/4.0/)
(<https://github.com/moises-ai/moises-db>). As adapted material, these clips
are distributed under the same license; see [`LICENSE`](LICENSE). Use them
for non-commercial purposes only.
