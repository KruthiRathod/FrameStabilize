# FrameStabilize v0.1.0

A functional command-line camera-shake correction utility from the Frame toolkit. It produces a **new** MOV using FFmpeg's actual single-pass `deshake` filter, then verifies the decoded video, timing, raster and audio before publishing. This is not a substitute for an editor's visual review. It does not modify the original media.

## Install

Python 3.10+ and a local FFmpeg/FFprobe build on PATH with `deshake`, `libx264` and the necessary format decoders. No Python runtime dependencies.

From the extracted v0.1.0 source folder:
```sh
python -m framestabilize --version
python -m framestabilize inspect "original.mov"
python -m framestabilize stabilize "original.mov" "review_stabilized.mov"
```

Optional installation: `python -m pip install .`, then use `framestabilize`.

Explicit parameters:
```sh
python -m framestabilize stabilize original.mov stabilized.mov --rx 16 --ry 16 --blocksize 8 --contrast 50 --edge mirror --search exhaustive
```

- Search radius **16 / 32 / 48 / 64 px** per axis; default 16. The input must have sufficient valid search area.
- Block size **4 / 8 / 16 / 32**, default 8.
- Contrast threshold **1–255**, default 125. A different value can trade sensitivity for stability.
- Edge mode `mirror` (default), `clamp`, `original` or `blank`: these explicitly synthesize/fill pixels exposed by the correction. Such pixels are **not original scene content**.
- Search mode `exhaustive` (default) or `less`.

The success JSON on stdout includes parameters, source/output SHA-256, before/after inspected media, exact decoded transform hash sequence, original PCM hash/verification, changed frame count and the label `PASS_TECHNICAL_ONLY`. Redirect stdout if desired. It is not an aesthetic or motion-correction pass. Exit 2 means unsupported/mismatch/no output, not that footage is damaged. Exit 130 means cancelled.

## Supported subset and QC

- Local regular file, allowed containers MOV/MP4/M4V/MKV/AVI, subject to strict inspection. Output MOV only. Exactly one decoded 8-bit progressive, square-pixel, positive even-sized yuv420p CFR video stream (at least two frames), optionally one aligned **native mono or stereo PCM s16le** audio stream.
- Source starts at zero and exposes exact per-frame PTS/durations and CFR. VFR, primed/compressed audio (including AAC), extra streams, rotation, HDR transfer, embedded captions, anamorphic/interlaced and uncertain inputs are refused, not guessed. Source files and output parent already exist (source symlink rejected). Strict defaults may refuse camera footage; first conform independently and verify timing.
- `deshake` may alter content and edge pixels; output uses lossless H.264 **after the explicit pixel transformation**, not a bit-identical original or restoration master. Input raster and known color tags remain unchanged; arbitrary camera metadata and chapters are not carried into a corrected review MOV, and display color calibration and NLE compatibility are not certified.
- Verify all source/output decoded PTS and duration intervals via FFprobe, exact rational rate/count/start, geometry, known color tags, audio layout/rate/start/count and canonical decoded PCM SHA-256. Independently replay deshake and compare each decoded frame SHA-256 with the output. This checks reproducibility of the requested transform, not whether it improves the image.
- Count of changed frames does **not** indicate camera stabilization success. There is no optical-flow guarantee, no 3D reconstruction, no automatic parameter selection, no subject-tracking, no interpolation or retiming, no promise of improved result: review motion and edges before adoption. Edge defects / rolling shutter / deliberate camera motion can cause undesired results.
- SHA-256 source before and after, stat identity checked, no overwrite (including output symlink), staging beside destination and final exclusive hardlink. A filesystem without hardlink support is refused. Never run against sources actively being edited. No protection against malicious concurrent filesystem operations.
- Local disk/CPU use may be significant: media is decoded several times; decoded timing/frame hashes are retained in memory. No GPU or remote compute required. No user files included.

## Tests

```sh
python -m unittest discover -s tests -v
```

The actual synthetic 192×144 chart uses a deliberately jittering static texture and a distinct bright calibration marker, with a generated single sine tone for PCM tests. A measured RMS marker centroid displacement across 32 frames decreased from 4.7958 px to 1.4521 px in the local FFmpeg 7.1.6 run (about 69.7% lower). This is a controlled synthetic fixture, not a claim about real-world footage. The test also directly verifies original decoded PCM bytes.

Windows/Linux GitHub Actions workflow included; hosted workflow results and actual camera/NLE/platform testing remain unverified. See `TEST_RESULTS.md`.

Independent code package; no additional license specified. The strict timing/PCM helper is adapted from the owner's FrameAspect v0.1.0 utility.
