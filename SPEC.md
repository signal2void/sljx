# SLJX Container Format Specification (v1.01 Draft)

Copyright 2026 signal2void. Licensed under the Apache License, Version 2.0.
See [LICENSE](LICENSE) and [NOTICE](NOTICE).

SLJX is a single-file container for a collection of single-frame raster
images. Images may be stored relative to one another, so that pixels shared
between images are stored once. Any image can be reconstructed without
reading the rest of the file.

This document is the normative definition of the format.

---

## 0. Conventions

- The key words "MUST", "MUST NOT", "REQUIRED", "SHOULD", "SHOULD NOT" and
  "MAY" are to be interpreted as described in RFC 2119 and RFC 8174 when,
  and only when, they appear in capitals.
- All multi-byte integers in the binary header are little-endian.
- The index and `meta_blob` payloads are strict JSON (RFC 8259) encoded
  as valid UTF-8, without `NaN`, `Infinity`, comments, or trailing bytes
  after the root JSON value.
- Any field typed as `int` MUST be a JSON number with zero fractional part
  and MUST NOT be a JSON boolean (`true`/`false`), non-integer float, or
  string. (Implementations in languages where booleans are subtypes of
  integers MUST reject booleans explicitly.)
- Unless a field's type explicitly forbids `null`, Readers SHOULD treat an
  optional field whose value is `null` identically to an omitted field,
  and Writers SHOULD omit absent optional fields (except `parent` and
  `mask`, where `null` is idiomatic).
- Coordinates are in pixels. `x` grows to the right and `y` grows downward.
  Pixel arrays are indexed `[row, column]`, that is `[y, x]`.
- "Reader" means any program that opens SLJX files. "Writer" means any
  program that produces them.
- File extension: `.sljx`.

---

## 1. File Layout

```
+------------------------+----------------------------------+-------------------------------+
| 32 B: Header           | Data Region (blobs ...)          | Footer Index (zlib JSON)      |
| offset 0 .. 31         | offset 32 .. index_off - 1       | index_off .. index_off + len  |
+------------------------+----------------------------------+-------------------------------+
```

The Data Region holds the encoded pixel layers, masks, and optional
out-of-line metadata blobs. The Footer Index describes every image and
points into the Data Region by `[offset, length]`. The index is written last
so that a Writer can stream blobs without knowing the final layout in
advance.

### 1.1 Header (32 bytes, struct format `<8sIQQI`)

| Offset | Size | Type   | Field       | Description |
|--------|------|--------|-------------|-------------|
| 0      | 8    | bytes  | `magic`     | The constant `b"SLJXPOOL"` (`53 4C 4A 58 50 4F 4F 4C`). |
| 8      | 4    | uint32 | `version`   | Format revision. This document defines revision `1` (v1.01 draft). |
| 12     | 8    | uint64 | `index_off` | Byte offset of the start of the compressed index. |
| 20     | 8    | uint64 | `index_len` | Length of the compressed index in bytes. |
| 28     | 4    | uint32 | `crc32`     | `zlib.crc32(header[0:28]) & 0xFFFFFFFF`. |

### 1.2 Opening a file

A Reader MUST perform these steps in order:

1. Read 32 bytes. Fail if fewer are available.
2. Check `magic`. Fail if it differs from `b"SLJXPOOL"`.
3. Check `crc32` over the first 28 bytes. Fail on mismatch.
4. Check `version`. Fail if it is a revision the Reader does not support.
5. Check without integer overflow that `index_off >= 32`,
   `index_off <= file_size`, `index_len > 0`, and
   `index_len <= file_size - index_off`. Fail otherwise.
6. Read `index_len` bytes at `index_off` and decompress them with zlib
   (RFC 1950) using a streaming size limit (section 8). Decode as UTF-8
   and parse as strict RFC 8259 JSON.
7. Any bytes after `index_off + index_len` (for example from an
   interrupted append, section 7.6) MUST be ignored by Readers.
8. Any image is then decoded by following the `[offset, length]` ranges in
   its entry (section 5), without scanning the rest of the file.

### 1.3 Range rule

Every non-null `[offset, length]` pair in the index (`patch.blob`,
`patch.mask`, and `entry.meta_blob`) MUST consist of two integers
satisfying without integer overflow:

```
offset >= 32
length >= 1
offset <= index_off
length <= index_off - offset
```

A Reader MUST reject any entry that violates this.

Different patches, masks, or entries MAY reference overlapping or identical
`[offset, length]` ranges (for example, to deduplicate identical masks or
shared `meta_blob` records).

---

## 2. Index

### 2.1 Root object

```json
{
  "tool": "sljx-pack",
  "created": "2026-12-09T09:00:00Z",
  "canvas": [2048, 2048],
  "params": {
    "mode": "standard",
    "effort": 5,
    "dedup": true,
    "tile": 8,
    "codec": "jxl"
  },
  "entries": []
}
```

| Field     | Type      | Required | Description |
|-----------|-----------|----------|-------------|
| `tool`    | `str`     | no       | Identifier of the program that wrote the file. |
| `created` | `str`     | no       | Creation time, ISO-8601 UTC (`...Z`). |
| `canvas`  | `[w, h]`  | no       | `[max(w), max(h)]` over all entries (`[0, 0]` if `entries` is empty). Informational only (for example for sizing a gallery view). It does not affect decoding. |
| `params`  | `object`  | no       | Packing parameters, informational only: `mode`, `effort`, `dedup`, `tile`, `codec`. |
| `entries` | `list`    | yes      | Image entries, in dependency order (section 2.3). MAY be empty. |

Readers MUST ignore root fields they do not recognise.

### 2.2 Entry `entries[i]`

| Field       | Type             | Required | Description |
|-------------|------------------|----------|-------------|
| `id`        | `int`            | yes      | Entry number. MUST equal the entry's position `i` in `entries`. |
| `name`      | `str`            | yes      | Relative POSIX path or name of the original file, for example `"set/001.png"`. MUST NOT be empty, contain NUL or ASCII control characters (`0x00`–`0x1F`), begin or end with `/`, contain `\`, or contain `.` or `..` segments. SHOULD be unique across `entries`. See section 7.4. |
| `order`     | `int`            | no       | Non-negative display/sequence index (`>= 0`). Preserves the original collection order when `entries` are reordered to satisfy dependency order (section 2.3). Viewers presenting entries sequentially SHOULD sort by `(order, id)` when `order` is present. |
| `w`, `h`    | `int`            | yes      | Exact width and height of the decoded image in pixels (after EXIF orientation is applied). Both MUST be at least 1. |
| `has_alpha` | `bool`           | yes      | `true` if any canonical pixel has alpha below 255. |
| `gray`      | `bool`           | yes      | `true` if `R == G == B` for every canonical pixel (after `(A == 0) -> (0, 0, 0, 0)`). A hint that an export may use a grayscale mode. |
| `src`       | `str`            | yes      | Format of the original file (`"PNG"`, `"JPEG"`, `"WEBP"`, ...). |
| `src_mode`  | `str`            | yes      | Colour mode of the original (`"RGB"`, `"RGBA"`, `"P"`, ...). |
| `src_bytes` | `int`            | yes      | Size of the original file in bytes (`>= 0`). |
| `parent`    | `int` or `null`  | yes      | `id` of the primary parent entry, or `null`. |
| `off`       | `[dx, dy]`       | yes      | Offset into the parent: `canvas[v, u] = parent[v + dy, u + dx]`. Each component MUST be an integer in `[-2147483648, 2147483647]`. MUST be `[0, 0]` when `parent` is `null`. |
| `refs`      | `list[ref]`      | yes      | Additional rectangular copies from other earlier entries (section 2.4). May be empty. |
| `patches`   | `list[patch]`    | yes      | Encoded rectangular layers (section 2.5). Empty for an exact duplicate of its parent or for a solid-colour image (`bg`). |
| `codec`     | `str`            | yes      | One of `"jxl"`, `"png"`, `"ai_jxl"`, `"jxl_raw"`, `"jxl_jpg"`, `"raw"` (section 3). |
| `sha`       | `str`            | yes      | 32-character lowercase hex BLAKE2b-128 digest. See section 6. |
| `stored`    | `int`            | yes      | Sum of `blob[1]` and `mask[1]` (when present) across all `patches` of this entry (`>= 0`). `0` for exact duplicates and solid-colour images. If `[offset, length]` ranges are shared across patches or entries, `stored` still sums the lengths referenced by this entry's patches. Excludes `meta_blob`. |
| `blob_sha`  | `str`            | no       | 32-character lowercase hex BLAKE2b-128 digest over the concatenated raw bytes of `blob` and `mask` (if non-null) for each patch in `patches` order. SHOULD be omitted when `patches` is empty (and if present, MUST equal the BLAKE2b-128 digest of empty bytes `b""`). See section 6. |
| `lossy`     | `bool`           | no       | `true` whenever decoded canonical pixels are not guaranteed to match `sha` bit-for-bit: e.g., perceptual encoding (`ai_jxl`), lossy or cross-decoder-variable `"raw"` sources (JPEG, lossy WebP/AVIF, >8-bit/WCG conversion), `"jxl_jpg"` if `sha` was computed by an external JPEG decoder, or lossy Writer preprocessing such as approximating non-uniform margins with `bg` (section 7.1). Default `false`. |
| `bg`        | `[r, g, b, a]`   | no       | Solid fill colour (4 integers, each `0..255`) applied to the whole `w x h` canvas before anything else. When `a == 0`, Writers MUST emit `[0, 0, 0, 0]`. |
| `meta_text` | `object`         | no       | Text metadata from the source, such as PNG `tEXt` / `zTXt` / `iTXt` chunks, JPEG `COM`, or EXIF `UserComment` (generation prompts, parameters, workflow JSON). Keys and values MUST be strings. |
| `meta_blob` | `[offset, length]` | no     | Out-of-line metadata in the Data Region: a zlib-compressed (`RFC 1950`) UTF-8 JSON object (`{str: str}`) with the same structure as `meta_text`. Intended for large or repeated metadata (section 7.5). If both `meta_blob` and `meta_text` are present, `meta_text` keys take precedence on conflict. |

Readers MUST ignore entry fields they do not recognise.

### 2.3 Dependency order

For every entry `i`, every entry it depends on MUST have a smaller `id`:

```
deps(i) = ({parent} if parent is not null else {}) ∪ {r[0] for r in refs}
d < i  for every d in deps(i)
```

This guarantees that the dependency graph is acyclic. Additionally, an
entry with `lossy: false` (default) MUST NOT depend directly or
transitively on any entry with `lossy: true`:

```
if not entries[i].lossy:
    not entries[d].lossy  for every d in deps(i)
```

A Reader MUST verify both conditions and MUST reject the file if either
does not hold.

### 2.4 `ref`

A `ref` is the 7-element array `[rid, dx, dy, rx, ry, rw, rh]`. It copies
the rectangle of size `rw x rh` located at `(rx + dx, ry + dy)` in entry
`rid` to the position `(rx, ry)` in the current entry. All values MUST be
integers, and `dx, dy` MUST lie in `[-2147483648, 2147483647]`.

### 2.5 `patch`

```json
{
  "bbox": [bx, by, bw, bh],
  "ch": 3,
  "blob": [offset, length],
  "mask": [offset, length],
  "full": false
}
```

| Field  | Type                 | Required | Description |
|--------|----------------------|----------|-------------|
| `bbox` | `[bx, by, bw, bh]`   | yes      | Target rectangle in the current entry. MUST be 4 integers satisfying `bx >= 0`, `by >= 0`, `bx < w`, `by < h`, `bw >= 1`, `bh >= 1`, `bw <= w - bx`, and `bh <= h - by`. |
| `ch`   | `int`                | yes      | Channels in the encoded layer: `1` = L, `2` = LA, `3` = RGB, `4` = RGBA. Writers MAY emit any of the four for `"jxl"`, `"ai_jxl"`, and `"png"`. Readers MUST accept all four and normalise them as described in section 5. |
| `blob` | `[offset, length]`   | yes      | Location of the encoded layer in the Data Region (section 1.3). |
| `mask` | `[offset, length]` or `null` | no | Location of an encoded 1-channel mask array of size `(bh, bw)` (section 1.3). A value `> 0` (normally `255` or `1`) means "take this pixel from `blob`". A value of `0` means "keep the pixel already on the canvas" (inherited from `parent`, `refs` or `bg`). Ignored when `full` is `true`. MUST be `null` (or omitted) when `codec` is `"raw"`, `"jxl_raw"`, or `"jxl_jpg"`. For `"png"`, the mask is compressed as lossless 1-channel `"png"` (1-bit or 8-bit grayscale). For `"jxl"` and `"ai_jxl"`, the mask is always compressed as lossless 1-channel `"jxl"`. Its length counts toward `stored`. |
| `full` | `bool`               | no       | Default `false`. When `true`, every pixel inside `bbox` comes from the layer and `mask` (if present) is ignored. |

**Implicit alpha mask (compact mode):** When `codec` is `"jxl"` or
`"png"`, `full` is `false`, `mask` is `null`, `has_alpha` is `false`, and
the layer has an alpha channel (`ch` is `2` or `4`), `layer[..., 3]` acts
as an implicit binary mask: pixels with `layer[..., 3] == 255` overwrite
the canvas, and pixels with `layer[..., 3] < 255` preserve the existing
canvas pixel (section 5).

---

## 3. Codecs and Colour Contract

**Canonical pixel space.** 8 bits per channel, sRGB, straight (not
premultiplied) alpha, stored as `uint8[h, w, 4]` RGBA. A pixel with
`A == 0` is normalised to `(0, 0, 0, 0)`.

In revision `1`, canonical decoded output is always 8-bit sRGB. When
re-encoding >8-bit (10/12/16-bit) or wide-gamut (Display P3, Adobe RGB,
Rec.2020) inputs as `"jxl"`, `"ai_jxl"`, or `"png"`, Writers convert pixels
to 8-bit sRGB beforehand. When storing such inputs unchanged as `"raw"`,
the original file bytes are preserved losslessly for direct export
(section 7.3), while `decode(i)` produces the 8-bit sRGB canonical array
(and Writers SHOULD set `lossy: true` if bit-depth truncation or gamut
conversion is not guaranteed bit-exact across decoders).

SLJX v1 stores single-frame raster images only. Writers converting
multi-frame or animated files (such as GIF, APNG, animated WebP, animated
JXL, or multi-page TIFF) MUST either store individual frames as separate
entries, encode a single chosen frame, or reject the input.

**Codec selection guidance:** JPEG XL (`"jxl"`, `"ai_jxl"`, `"jxl_jpg"`,
`"jxl_raw"`) is the primary codec family of SLJX. Writers SHOULD prefer
`"jxl"` over `"png"` for lossless patches whenever a JPEG XL encoder is
available (`"png"` exists mainly for minimal JXL-free toolchains). Writers
SHOULD NOT decode lossy JPEG sources into lossless raster `"jxl"` or `"png"`
blobs (which inflates file size); instead, use `"jxl_jpg"`, `"ai_jxl"`, or
`"raw"`.

| `codec`     | Meaning |
|-------------|---------|
| `"jxl"`     | Each layer is a lossless JPEG XL codestream (or JXL container), 8-bit sRGB with orientation `1` and header channel count matching `patch.ch`. |
| `"ai_jxl"`  | Each layer is a perceptual (lossy, VarDCT) JPEG XL codestream (or JXL container), 8-bit sRGB with orientation `1` and header channel count matching `patch.ch`. The entry MUST have `lossy: true`. Masks are lossless 1-channel `"jxl"`. |
| `"png"`     | Each layer is a PNG, 8-bit `L`, `LA`, `RGB`, or `RGBA`, sRGB, orientation `1`, matching `patch.ch`. Layers MUST NOT use palette mode (`P`), `tRNS` transparency chunks, bit depth other than 8, or non-sRGB ICC/orientation tags (Writers MUST normalise those before encoding). |
| `"jxl_raw"` | The blob is a complete `.jxl` file that the Writer guarantees decodes to 8-bit sRGB with orientation `1`. `mask` MUST be `null` (or omitted). |
| `"jxl_jpg"` | The blob is a lossless JPEG recompression stored as a complete `.jxl` container file with the JPEG-reconstruction box (`jbrd`, e.g., libjxl `JxlEncoderUseContainer(true)`, `JxlEncoderStoreJPEGMetadata(true)`, and `JxlEncoderAddJPEGFrame`). Writers MUST select `"jxl_jpg"` only when the original `.jpg` is sRGB and has EXIF orientation `1` (otherwise use `"raw"`). Decoding it as an image yields pixels; reconstructing the original `.jpg` byte for byte uses the JPEG-reconstruction decoder path (`JxlDecoderSetJPEGBuffer` / `jpegxl_decode_jpeg`). `mask` MUST be `null` (or omitted). Note: external JPEG decoders decoding the reconstructed `.jpg` may differ by ±1 LSB from JXL pixel decoding due to IDCT/upsampling differences; when `lossy` is `false`, `sha` MUST match the reference JXL pixel decode of the `jxl_jpg` blob. |
| `"raw"`     | The blob holds the original file bytes unchanged (`.webp`, `.avif`, `.jpg`, `.png`, ...). A Reader MUST apply the EXIF orientation, convert any embedded ICC profile to sRGB, resolve palette/transparency chunks, and convert to 8-bit RGBA, so that the result is the canonical `(h, w)` image. `mask` MUST be `null` (or omitted). Writers using `"raw"` for lossy formats (JPEG, lossy WebP, lossy AVIF) or inputs whose ICC/YCbCr conversion may vary across decoders SHOULD set `lossy: true`. |

For `"jxl_raw"`, `"jxl_jpg"`, `"raw"`, and `"ai_jxl"` the patch list
normally contains a single patch `[0, 0, w, h]` with `full: true` (and for
`"raw"`, `"jxl_raw"`, and `"jxl_jpg"`, `mask` MUST be `null` or omitted).

---

## 4. Terminology

- **Canvas**: the working array `uint8[h, w, 4]` of the entry being decoded.
- **Layer**: the decoded content of a patch `blob`.
- **Parent**: the entry named by `parent`; **ref source**: an entry named in
  `refs`.

SLJX performs direct (or masked) **pixel replacement**. Alpha blending
(Porter-Duff compositing) is never performed.

---

## 5. Decoding One Image: `decode(i)`

`decode(i)` returns the canonical `uint8[h, w, 4]` array of entry `i`.

A Reader SHOULD decode the dependency subgraph iteratively in topological
order (rather than unbounded native recursion) and memoise intermediate
results within one top-level `decode` call, releasing ancestors whose
remaining dependents in the subgraph have finished (section 7.2).

1. **Dependencies.** Compute `deps(i)` (section 2.3) and verify `d < i`
   and the lossy dependency rule. Every ancestor is decoded before entry `i`.
2. **Allocate.** Verify `w >= 1`, `h >= 1`, and implementation limits
   (`w <= max_dim`, `h <= max_dim`, `h <= max_pixels // w`), then allocate
   `canvas = uint8[h, w, 4]`, filled with `(0, 0, 0, 0)`.
3. **Background.** If `bg` is present, verify 4 integers in `0..255`. If
   `bg[3] == 0`, set `canvas[:, :] = (0, 0, 0, 0)`; otherwise set
   `canvas[:, :] = bg`.
4. **Parent.** If `parent` is `null`, verify `off == [0, 0]`. Otherwise,
   let `P = decode(parent)` with dimensions `(P.w, P.h)` and `(dx, dy) = off`.
   Compute in signed 64-bit arithmetic:
   ```
   u0 = max(0, -dx)    u1 = min(w, P.w - dx)
   v0 = max(0, -dy)    v1 = min(h, P.h - dy)
   ```
   If `u1 > u0` and `v1 > v0`:
   ```
   canvas[v0:v1, u0:u1] = P[v0+dy : v1+dy, u0+dx : u1+dx]
   ```
5. **Refs.** For each `ref` in order, verify length 7 and integer bounds,
   let `[rid, dx, dy, rx, ry, rw, rh] = ref`, and let `R = decode(rid)`
   with dimensions `(R.w, R.h)`. A Reader MUST check all of the following
   without integer overflow before copying, and MUST reject the entry if
   any fails. It MUST NOT rely on negative indexing.
   ```
   rw > 0, rh > 0, rx >= 0, ry >= 0, rx < w, ry < h
   rw <= w - rx,  rh <= h - ry
   dx >= -rx,  dy >= -ry
   rx + dx <= R.w - rw,  ry + dy <= R.h - rh
   ```
   Then:
   ```
   canvas[ry : ry+rh, rx : rx+rw] = R[ry+dy : ry+dy+rh, rx+dx : rx+dx+rw]
   ```
6. **Patches.** For each patch `p` in list order (later patches overwrite
   earlier ones):
   1. Verify `bbox` bounds (section 2.5), range rules (section 1.3), and
      that `p.mask` is `null` if `codec` is `"raw"`, `"jxl_raw"`, or
      `"jxl_jpg"`.
   2. Where supported by the image decoder, inspect the encoded layer's
      header dimensions before allocating pixel buffers, and reject if they
      do not equal `(bw, bh)` (or exceed implementation limits).
   3. For `"jxl"`, `"ai_jxl"`, and `"png"`, verify that the channel count
      declared by the encoded stream header (prior to any decoder pixel
      format expansion) equals `p.ch` (reject otherwise). Decode `blob`
      with `codec` and convert to `uint8`:
      - Let `raw_ch` be the decoded channel count (`1` for 2-D or `(bh, bw, 1)`).
      - If `raw_ch == 1` (L): expand to `(bh, bw, 3)` as `[L, L, L]`.
      - If `raw_ch == 2` (LA): expand to `(bh, bw, 4)` as `[L, L, L, A]`.
      - Verify `layer` has shape `(bh, bw, ch')`, where `ch'` is `3` or `4`
        (reject otherwise).
      (Note: if a Reader instructs `"jxl"` or `"ai_jxl"` decoders to expand
      channels directly into a 4-channel RGBA buffer during decode, it MUST
      still perform the header `p.ch` verification above; treating `ch' = 4`
      with `A == 255` for `p.ch in {1, 3}` produces identical pixel output.)
   4. If `ch' == 4`, normalise transparent pixels: set `(layer[..., 3] == 0)`
      pixels in `layer` to `(0, 0, 0, 0)`.
   5. Determine the target mask and write into `region = canvas[by : by+bh, bx : bx+bw]`:
      - If `p.full` is `true`: write all pixels (`keep = all true`).
      - Else if `p.mask` is not `null`: inspect mask header dimensions
        before full allocation where supported, decode the mask using the
        entry's mask codec (section 2.5), squeeze a trailing size-1
        dimension if present, convert `bool` or 1-bit `0/1` output to
        `uint8`, verify shape `(bh, bw)` (reject otherwise), and let
        `keep = (mask > 0)`.
      - Else (`p.full` is `false` and `p.mask` is `null`):
        - If `ch' == 3` (or encoded `p.ch in {1, 3}`): write all pixels (`keep = all true`).
        - Else if `codec` is one of `"raw"`, `"jxl_raw"`, `"jxl_jpg"`,
          `"ai_jxl"` or `has_alpha` is `true`: write all pixels (`keep = all true`).
        - Else (`has_alpha` is `false`): let `keep = (layer[..., 3] == 255)`.
      Write using `keep`:
      - **If `ch' == 3`:** set `region[keep, :3] = layer[keep]` and
        `region[keep, 3] = 255`.
      - **If `ch' == 4`:** set `region[keep] = layer[keep]`.
7. Return `canvas`.

An entry with `parent = null`, no `bg` and no patches decodes to a fully
transparent image. Writers SHOULD NOT produce one.

### 5.1 Exporting and metadata retrieval

A Reader MAY export an entry in a narrower mode when the flags allow it:
drop alpha when `has_alpha` is `false`, use `L` (single grey channel) when
`gray` is `true` and `has_alpha` is `false`, and use `LA` when `gray` is
`true` and `has_alpha` is `true`.

To retrieve an entry's text metadata dictionary:
1. If `meta_blob` is present, verify its range (section 1.3), read its bytes,
   decompress with zlib (`RFC 1950`) using a Reader size limit, decode as
   UTF-8, parse as strict RFC 8259 JSON, and verify it is a JSON object
   whose keys and values are all strings.
2. If `meta_text` is present, verify all keys and values are strings and
   merge them on top of any keys from `meta_blob`.

---

## 6. Verification

`sha` is the BLAKE2b digest with a 16-byte output size (32 hex characters,
lowercase) of the raw bytes of the canonical array, C-contiguous, shape
`(h, w, 4)`, `uint8`, after the rule `(A == 0) -> (0, 0, 0, 0)`.

Examples (hex of the digest):

| Image | `sha` |
|-------|-------|
| 1x1, pixel `(255, 0, 0, 255)` | `858296d03300bed1c95f3730d44804a0` |
| 2x1, pixels `(255, 0, 0, 255)`, `(0, 0, 0, 0)` | `99f3b2aa198ea88acf8580faebce9215` |

A Reader verifying an entry MUST check that `sha` is a 32-character
lowercase hexadecimal string (rejecting malformed values):
- For an entry with `lossy: true`, `sha` is computed from the source
  pixels **before** lossy compression, lossy `bg` margin trimming, or
  non-exact cross-decoder conversion. It identifies the source for
  deduplication and does not describe the decoded pixels. A Reader
  verifying such an entry MUST check that the decoded dimensions equal
  `(h, w)`.
- For every other entry (`lossy: false`), a Reader that verifies MUST
  compare the BLAKE2b-128 digest of the decoded canvas with `sha`.

If `blob_sha` is present on an entry, a verifying Reader MUST check that it
is a 32-character lowercase hexadecimal string, compute the BLAKE2b-128
digest over the concatenated raw bytes of `blob` and `mask` (when `mask` is
non-null) for each patch in `patches` order (or `b""` if `patches` is
empty), and verify that it equals `blob_sha` (even when `lossy: true`).
This allows fast container-level integrity verification without pixel
decoding and protects `lossy: true` entries against silent storage
corruption.

---

## 7. Writer and Implementation Guidance

This section is non-normative unless it says MUST.

### 7.1 Ordering, deduplication, and `bg` trimming

Writers SHOULD place likely parents before their children. When reordering
`entries` topologically relative to the input collection order, Writers
SHOULD record the original 0-based sequence index in each entry's `order`
field.

A common deduplication approach is to hash each source image, detect exact
duplicates (empty `patches`, `parent` set, `off = [0, 0]`), and for
near-duplicates find the largest matching region and store only the
differing rectangles as patches.

When trimming nearly uniform borders and replacing them with a solid `bg`
fill, Writers MUST set `lossy: true` (and SHOULD emit `blob_sha`) whenever
any replaced margin pixel differs from `bg`. Only when replaced pixels are
bit-identically equal to `bg` may `lossy` remain `false`.

### 7.2 Reader caching

For archives with deep or diamond dependency DAGs, a pure LRU cache whose
budget is smaller than the working set of one complex entry's ancestors
can thrash during a single `decode(i)` call. Readers SHOULD compute
reference counts for ancestors within the active subgraph of `decode(i)`
so ancestors are released promptly once all their dependents in that call
have been processed, while using a global byte-budgeted LRU cache (for
example 512 MB to 1 GB, counted in bytes rather than image count) across
independent `decode` calls. Concurrent requests for the same ancestor
SHOULD be coalesced so that it is decoded only once (single-flight, keyed
by `id`).

### 7.3 Fast export paths

- `codec == "jxl_jpg"` and export as `.jpg`: reconstruct the original bytes
  with the JPEG-reconstruction path.
- `codec` is `"jxl_raw"` or `"raw"`: the blob can be written out directly
  without re-encoding.
- Otherwise: decode the canvas, then encode to the requested format,
  restoring combined metadata from `meta_blob` / `meta_text` where the
  target format supports it.

### 7.4 Names

`name` comes from untrusted input. A Reader that writes files named after
entries MUST treat `name` as a relative path and MUST reject or sanitise any
name that:
- is empty, `"."`, or ends with `/`,
- is absolute, contains a `..` or `.` segment, or contains NUL or ASCII
  control characters (`0x00`–`0x1F`),
- contains a backslash `\`,
- (on Windows) contains a drive letter or `:` (NTFS alternate data
  streams), ends a segment with spaces or dots, or matches Windows
  reserved device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`,
  `LPT1`–`LPT9`, with or without an extension).

Readers SHOULD resolve the final output path and verify it lies strictly
within the resolved destination directory (preventing pre-existing symlink
escapes), and SHOULD handle duplicate `name` entries safely without silent
overwrites unless explicitly requested. See section 8.

### 7.5 Large metadata

DEFLATE (`zlib`) uses a 32 KiB sliding window, so identical `meta_text`
strings separated by more than 32 KiB in the index JSON cannot be
deduplicated by `zlib`. For collections with many files carrying large or
repeated metadata (such as tens of kilobytes of workflow JSON per file),
Writers SHOULD compress the metadata JSON object with `zlib` into the Data
Region, reference it via `meta_blob: [offset, length]`, and reuse the same
`[offset, length]` for identical metadata objects.

### 7.6 Appending or modifying an existing file

A Writer that updates a file in place SHOULD use the following order:

1. Write new blobs after the old footer (`old_index_off + old_index_len`),
   or into unreferenced free space between `32` and `old_index_off`.
2. Write the complete new index after everything else.
3. `fsync`.
4. Overwrite the 32-byte header (new `index_off`, `index_len`, `crc32`) in
   a single write.
5. `fsync`.

Only after step 5 may the space of the old index be reused. Note that
in-place overwriting of the 32-byte header at offset 0 is not guaranteed
atomic against power loss on all filesystems/storage devices (though
`crc32` will detect header tearing); when strict crash safety is
required, Writers SHOULD write a new file and atomically rename it.

Bytes between `32` and `index_off`, as well as trailing bytes after
`index_off + index_len`, that no entry references are permitted and MUST be
ignored by Readers.

---

## 8. Security Considerations

SLJX files must be treated as untrusted input.

- **Bounds and integer overflow.** Check every range, rectangle, and
  offset without signed or unsigned overflow before use (sections 1.2, 1.3,
  2.4, 2.5, and 5). Never index with unchecked or negative values.
- **Allocation.** `w * h * 4` can exceed 32-bit limits or available memory.
  A Reader SHOULD enforce implementation limits on maximum dimension and
  pixel count (`h <= max_pixels // w`) before allocating canvases.
- **Pre-decode header inspection.** A small malformed `blob` or `mask` can
  claim huge dimensions in its codec header. Readers SHOULD parse image
  header dimensions before allocating full pixel buffers inside third-party
  decoders and reject mismatches against `(bw, bh)`.
- **Decompression bombs.** Both the footer index and `meta_blob` are zlib
  data. Readers MUST cap the decompressed byte size during streaming
  decompression (rather than decompressing unboundedly first) and SHOULD
  cap the decoded size of each layer.
- **JSON parser limits.** Enforce strict RFC 8259 parsing (no
  `NaN`/`Infinity`), cap JSON nesting depth (for example 64 levels), and
  reject booleans/floats for integer fields.
- **DAG and `refs` amplification.** Dependency order (section 2.3)
  forbids cycles, but chains or `refs` lists can amplify CPU and memory
  work. Readers SHOULD use iterative topological decoding (not unbounded
  native recursion) and SHOULD enforce limits on dependency depth, `refs`
  count per entry, and total copied pixels per `decode` call.
- **Shape mismatch.** A decoded layer whose expanded shape differs from
  `(bh, bw, 3)` or `(bh, bw, 4)` (or a decoded mask whose squeezed shape
  differs from `(bh, bw)`) MUST be rejected.
- **Paths.** See section 7.4.
- **Third-party decoders.** Layers are decoded by JPEG XL, PNG, and other
  image decoders, which have their own attack surface. Keep them updated.
- **Integrity.** `crc32` detects accidental header damage only. It is not a
  cryptographic check. `sha` and `blob_sha` verify integrity against
  accidental corruption, not authenticity against malicious tampering.

---

## 9. Extensibility

- Readers MUST ignore unknown fields in the root object, in entries, and in
  patches.
- The names `free`, `deleted`, `refcount`, `bit_depth`, and `color_space`
  are reserved for future definition by this specification. Writers MUST
  NOT use them with other meanings.
- Writers MAY add their own fields. To avoid collisions, such fields SHOULD
  use an `x_` prefix, for example `x_myapp_tag`.
- A change that alters how existing fields are decoded (such as native
  HDR/16-bit canonical pixel formats) requires a new `version` value in
  the header.

### 9.1 Identification

| Item | Value |
|------|-------|
| File extension | `.sljx` |
| Magic bytes | `53 4C 4A 58 50 4F 4F 4C` (`SLJXPOOL`) at offset 0 |
| Media type | none registered; `application/x-sljx` MAY be used informally |

---

## 10. References

- RFC 2119, *Key words for use in RFCs to Indicate Requirement Levels*.
  https://www.rfc-editor.org/rfc/rfc2119
- RFC 8174, *Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words*.
  https://www.rfc-editor.org/rfc/rfc8174
- RFC 8259, *The JavaScript Object Notation (JSON) Data Interchange Format*.
  https://www.rfc-editor.org/rfc/rfc8259
- RFC 1950, *ZLIB Compressed Data Format Specification version 3.3*.
  https://www.rfc-editor.org/rfc/rfc1950
- RFC 7693, *The BLAKE2 Cryptographic Hash and Message Authentication Code*.
  https://www.rfc-editor.org/rfc/rfc7693
- ISO/IEC 18181, *JPEG XL image coding system*.
- libjxl, the JPEG XL reference implementation.
  https://github.com/libjxl/libjxl
- IEC 61966-2-1, *Default RGB colour space - sRGB*.
- CIPA DC-008, *Exchangeable image file format for digital still cameras
  (Exif)*, for the orientation tag.
- PNG Specification (ISO/IEC 15948), for `tEXt`, `zTXt`, and `iTXt` chunks.
