# Sheet Music Maker

Turns an MP3 into a PDF of the **sung lead melody only** (one treble staff, no chords, no accompaniment). Runs entirely in the browser; nothing is uploaded.

## Deploy (GitHub Pages)
Upload these to the repository root, keeping the folders:

```
index.html
lib/ort.wasm.min.js
lib/ort-wasm-simd-threaded.mjs
lib/ort-wasm-simd-threaded.wasm      (11 MB)
models/vocal-unet-fp16.onnx          (20 MB)
```
Drag the whole `lib` and `models` folders into the GitHub upload page. Each file is under GitHub's 25 MB web-upload limit.

## How it works
1. Decode MP3 → 44.1 kHz stereo.
2. A vocal-separation network (Spleeter 2-stem U-Net, MIT, converted to ONNX, runs in WebAssembly) isolates the voice.
3. Singing = enough vocal-stem energy relative to the mix. Intros, interludes, outros and silence are skipped.
4. Pitch is tracked on the voice only (Viterbi-smoothed, vibrato flattened, real pitch changes kept) and cut into notes.
5. Tempo, time signature and key are shown only when reliably detected; otherwise they are omitted.

First run downloads ~31 MB (cached afterwards).

## Limitations
- Needs a browser with WebAssembly SIMD (iOS/Safari 16.4+).
- Backing vocals/harmonies, or a lead instrument the separator mistakes for voice, may add notes.
- Tempo/meter are estimates; check them.
- Not yet tested on iPhone Safari.
