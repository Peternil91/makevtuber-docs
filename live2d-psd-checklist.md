# Live2D PSD Layer Checklist

Before importing a separated character PSD into Live2D Cubism, run through these six structural checks to avoid mid-rig rework.

## 1. Canonical 7-Part Group Layout

Organize artwork under the 7 standard part groups so riggers can locate meshes immediately:

- `head`
- `face`
- `eyes`
- `mouth`
- `hair`
- `body`
- `accessories`

## 2. Occlusion Inpainting Behind Moving Parts

Any layer that shifts during head turns or blinking exposes what sits directly behind it. Paint clean fill behind:

- Bangs and side locks (forehead skin and brow shapes underneath)
- Irises and eyelids (full sclera area)
- Collar and ribbon edges (neck and upper torso base)

## 3. Anatomical `_L` / `_R` Symmetry Pairing

Keep paired left/right layers strictly symmetrical in naming. An orphaned `Brow_L` without `Brow_R` breaks mirroring and parameter setup.

## 4. Layer Hygiene & Naming Safety

- Remove duplicate layer names across the entire tree.
- Stick to ASCII-safe characters (`A-Z`, `a-z`, `0-9`, `_`, `-`, `.`, space).
- Keep PSD folder nesting depth at `<= 4`.
- Strip zero-opacity hidden waste layers and zero-dimension empty layers.

## 5. Inspectable Pre-Flight Sample

Download the verified 1K 20-layer unrigged Cubism PSD sample (`CC BY-NC 4.0`) from [Peternil91/makevtuber-live2d-psd-samples](https://github.com/Peternil91/makevtuber-live2d-psd-samples) to compare naming and separation boundaries, or prepare your own character layers inside [MakeVTuber Layer Splitter](https://makevtuber.com/live2d-layer-splitter).
