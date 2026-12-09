# SLJX Container Format Specification (v1 Draft)

Copyright 2026 signal2void. Licensed under the Apache License, Version 2.0.
See [LICENSE](LICENSE) and [NOTICE](NOTICE).

SLJX is a single-file container for a collection of raster images. Images
may be stored relative to one another, so that pixels shared between images
are stored once. Any image can be reconstructed without reading the rest of
the file.

This document is the normative definition of the format.

---

## 0. Conventions

- The key words "MUST", "MUST NOT", "REQUIRED", "SHOULD", "SHOULD NOT" and
  "MAY" are to be interpreted as described in RFC 2119 and RFC 8174 when,
  and only when, they appear in capitals.
- All multi-byte integers in the binary header are little-endian.
- The index is JSON (RFC 8259) encoded as UTF-8.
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

The Data Region holds the encoded pixel layers (blobs) back to back. The
Footer Index describes every image and points into the Data Region by
`[offset, length]`. The index is written last so that a Writer can stream
blobs without knowing the final layout in advance.

### 1.1 Header (32 bytes, struct format `<8sIQQI`)

| Offset | Size | Type   | Field       | Description |
|--------|------|--------|-------------|-------------|
| 0      | 8    | bytes  | `magic`     | The constant `b"SLJXPOOL"` (`53 4C 4A 58 50 4F 4F 4C`). |
| 8      | 4    | uint32 | `version`   | Format revision. This document defines revision `1`. |
| 12     | 8    | uint64 | `index_off` | Byte offset of the start of the compressed index. |
| 20     | 8    | uint64 | `index_len` | Length of the compressed index in bytes. |
| 28     | 4    | uint32 | `crc32`     | `zlib.crc32(header[0:28]) & 0xFFFFFFFF`. |

### 1.2 Opening a file

A Reader MUST perform these steps in order:

1. Read 32 bytes. Fail if fewer are available.
2. Check `magic`. Fail if it differs from `b"SLJXPOOL"`.
3. Check `crc32` over the first 28 bytes. Fail on mismatch.
4. Check `version`. Fail if it is a revision the Reader does not support.
5. Check `32 <= index_off` and `index_off + index_len <= file_size`.
   Fail otherwise.
6. Read `index_len` bytes at `index_off` and decompress them with zlib
   (RFC 1950). The result is the JSON index.
7. Any image is then decoded by following the `[offset, length]` ranges in
   its entry (section 5), without scanning the rest of the file.

### 1.3 Range rule

Every `[offset, length]` pair in the index (patch `blob` and `mask`) MUST
satisfy `offset >= 32` and `offset + length <= index_off`. A Reader MUST
reject any entry that violates this.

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
| `canvas`  | `[w, h]`  | no       | `[max(w), max(h)]` over all entries. Informational only (for example for sizing a gallery view). It does not affect decoding. |
| `params`  | `object`  | no       | Packing parameters, informational only: `mode`, `effort`, `dedup`, `tile`, `codec`. |
| `entries` | `list`    | yes      | Image entries, in dependency order (section 2.3). |

Readers MUST ignore root fields they do not recognise.

### 2.2 Entry `entries[i]`

| Field       | Type             | Required | Description |
|-------------|------------------|----------|-------------|
| `id`        | `int`            | yes      | Entry number. MUST equal the entry's position `i` in `entries`. |
| `name`      | `str`            | yes      | Relative POSIX path or name of the original file, for example `"set/001.png"`. See section 7.4. |
| `w`, `h`    | `int`            | yes      | Exact width and height of the decoded image in pixels (after EXIF orientation is applied). Both MUST be at least 1. |
| `has_alpha` | `bool`           | yes      | `true` if any source pixel has alpha below 255. |
| `gray`      | `bool`           | yes      | `true` if `R == G == B` for every pixel. A hint that an export may use a grayscale mode. |
| `src`       | `str`            | yes      | Format of the original file (`"PNG"`, `"JPEG"`, `"WEBP"`, ...). |
| `src_mode`  | `str`            | yes      | Colour mode of the original (`"RGB"`, `"RGBA"`, `"P"`, ...). |
| `src_bytes` | `int`            | yes      | Size of the original file in bytes. |
| `parent`    | `int` or `null`  | yes      | `id` of the primary parent entry, or `null`. |
| `off`       | `[dx, dy]`       | yes      | Offset into the parent: `canvas[v, u] = parent[v + dy, u + dx]`. Use `[0, 0]` when `parent` is `null`. |
| `refs`      | `list[ref]`      | yes      | Additional rectangular copies from other earlier entries (section 2.4). May be empty. |
| `patches`   | `list[patch]`    | yes      | Encoded rectangular layers (section 2.5). Empty for an exact duplicate of its parent or for a solid-colour image (`bg`). |
| `codec`     | `str`            | yes      | One of `"jxl"`, `"png"`, `"ai_jxl"`, `"jxl_raw"`, `"jxl_jpg"`, `"raw"` (section 3). |
| `sha`       | `str`            | yes      | 32-character lowercase hex BLAKE2b-128 digest. See section 6. |
| `stored`    | `int`            | yes      | Total size in bytes of every `blob` and `mask` of this entry. `0` for exact duplicates and solid-colour images. |
| `lossy`     | `bool`           | no       | `true` when the `ai_jxl` perceptual mode (or a lossy `"raw"` source whose decoding is not bit-exact across decoders) is used. Default `false`. |
| `bg`        | `[r, g, b, a]`   | no       | Solid fill colour (`uint8` each) applied to the whole `w x h` canvas before anything else. |
| `meta_text` | `object`         | no       | Text metadata from the source, such as PNG `tEXt` / `iTXt` chunks (generation prompts, parameters, workflow JSON). Keys and values are strings. |

Readers MUST ignore entry fields they do not recognise.

### 2.3 Dependency order

For every entry `i`, every entry it depends on MUST have a smaller `id`:

```
deps(i) = ({parent} if parent is not null else {}) ∪ {r[0] for r in refs}
d < i  for every d in deps(i)
```

This guarantees that the dependency graph is acyclic. A Reader MUST verify
it and MUST reject the file if it does not hold.

### 2.4 `ref`

A `ref` is the array `[rid, dx, dy, rx, ry, rw, rh]`. It copies the
rectangle of size `rw x rh` located at `(rx + dx, ry + dy)` in entry `rid`
to the position `(rx, ry)` in the current entry. All values are integers.

### 2.5 `patch`

```json
{
  "bbox": [bx, by, bw, bh],
  "ch": 3,
  "blob": [offset, length],
  "mask": [offset, length],
  "full": true
}
```

| Field  | Type                 | Required | Description |
|--------|----------------------|----------|-------------|
| `bbox` | `[bx, by, bw, bh]`   | yes      | Target rectangle in the current entry. MUST satisfy `0 <= bx`, `0 <= by`, `bw >= 1`, `bh >= 1`, `bx + bw <= w`, `by + bh <= h`. |
| `ch`   | `int`                | yes      | Channels in the encoded layer: `1` = L, `2` = LA, `3` = RGB, `4` = RGBA. Writers MAY emit any of the four. Readers MUST accept all four and normalise them as described in section 5. |
| `blob` | `[offset, length]`   | yes      | Location of the encoded layer in the Data Region. |
| `mask` | `[offset, length]` or `null` | no | Location of an encoded 1-channel `uint8` array of size `(bh, bw)`. A value `> 0` (normally `255`) means "take this pixel from `blob`". A value of `0` means "keep the pixel already on the canvas" (inherited from `parent`, `refs` or `bg`). Ignored when `full` is `true`. The mask is compressed with the same codec as the entry, except that when `codec` is `"ai_jxl"` it is always compressed with lossless `"jxl"`. Its length counts toward `stored`. |
| `full` | `bool`               | no       | Default `false`. When `true`, every pixel inside `bbox` comes from the layer and no mask is applied. |

---

## 3. Codecs and Colour Contract

**Canonical pixel space.** 8 bits per channel, sRGB, straight (not
premultiplied) alpha, stored as RGBA. A pixel with `A == 0` is normalised to
`(0, 0, 0, 0)`.

| `codec`     | Meaning |
|-------------|---------|
| `"jxl"`     | Each layer is a lossless JPEG XL codestream, already 8-bit sRGB with orientation `1`. |
| `"ai_jxl"`  | Each layer is a perceptual (lossy, VarDCT) JPEG XL codestream, already 8-bit sRGB with orientation `1`. The entry has `lossy: true`. Masks are still lossless JPEG XL. |
| `"png"`     | Each layer is a PNG, already 8-bit sRGB with orientation `1`. |
| `"jxl_raw"` | The blob is a complete `.jxl` file that the Writer guarantees decodes to 8-bit sRGB with orientation `1` and matches `sha`. A Reader MUST normalise a 1- or 2-channel result to 3 or 4 channels and set `(A == 0)` pixels to `(0, 0, 0, 0)`. |
| `"jxl_jpg"` | The blob is a lossless JPEG recompression made with the JPEG XL JPEG-reconstruction feature (in libjxl, `JxlEncoderAddJPEGFrame`). The Writer guarantees orientation `1` and 8-bit sRGB. Decoding it as an image yields pixels. Reconstructing the original `.jpg` byte for byte uses the JPEG-reconstruction decoder path (e.g., `JxlDecoderSetJPEGBuffer` in libjxl or `jpegxl_decode_jpeg` in `imagecodecs`). |
| `"raw"`     | The blob holds the original file bytes unchanged (`.webp`, `.avif`, `.jpg`, ...). A Reader MUST apply the EXIF orientation, convert any embedded ICC profile to sRGB and convert to 8-bit RGBA, so that the result is the canonical `(h, w)` image. |

For `"jxl_raw"`, `"jxl_jpg"`, `"raw"` and `"ai_jxl"` the patch list normally
contains a single patch covering the whole image with `full: true`.

---

## 4. Terminology

- **Canvas**: the working array `uint8[h, w, 4]` of the entry being decoded.
- **Layer**: the decoded content of a patch `blob`.
- **Parent**: the entry named by `parent`; **ref source**: an entry named in
  `refs`.

---

## 5. Decoding One Image: `decode(i)`

`decode(i)` returns the canonical `uint8[h, w, 4]` array of entry `i`.

A Reader SHOULD memoise results within one top-level `decode` call, so that
a shared ancestor reached through several paths (for example as `parent` and
again through a `ref`) is decoded only once.

1. **Dependencies.** Compute `deps(i)` (section 2.3). Every ancestor is
   decoded on demand by a recursive call.
2. **Allocate.** `canvas = uint8[h, w, 4]`, filled with `(0, 0, 0, 0)`.
3. **Background.** If `bg` is present, set `canvas[:, :] = bg`.
4. **Parent.** If `parent` is not `null`, let `P = decode(parent)` with
   dimensions `(P.w, P.h)` and `(dx, dy) = off`. Compute
   ```
   u0 = max(0, -dx)    u1 = min(w, P.w - dx)
   v0 = max(0, -dy)    v1 = min(h, P.h - dy)
   ```
   If `u1 > u0` and `v1 > v0`:
   ```
   canvas[v0:v1, u0:u1] = P[v0+dy : v1+dy, u0+dx : u1+dx]
   ```
5. **Refs.** For each `[rid, dx, dy, rx, ry, rw, rh]` in order, let
   `R = decode(rid)` with dimensions `(R.w, R.h)`. A Reader MUST check all of
   the following before copying, and MUST reject the entry if any fails.
   It MUST NOT rely on negative indexing.
   ```
   rw > 0, rh > 0, rx >= 0, ry >= 0
   rx + rw <= w,  ry + rh <= h
   rx + dx >= 0,  ry + dy >= 0
   rx + dx + rw <= R.w,  ry + dy + rh <= R.h
   ```
   Then:
   ```
   canvas[ry : ry+rh, rx : rx+rw] = R[ry+dy : ry+dy+rh, rx+dx : rx+dx+rw]
   ```
6. **Patches.** For each patch `p` in list order (later patches overwrite
   earlier ones), decode `blob` with `codec` and convert to `uint8`:
   - If the layer is 2-D or has one channel (L): expand to `[L, L, L]`.
   - If it has two channels (LA): expand to `[L, L, L, A]`.

   Let `region = canvas[by : by+bh, bx : bx+bw]`. The decoded layer MUST
   have shape `(bh, bw, ch')`, where `ch'` is `3` or `4` after channel
   expansion. Then:
   - **3 channels (RGB):** `region[..., :3] = layer` and `region[..., 3] = 255`.
   - **4 channels (RGBA):**
     1. Normalise transparent pixels: set `(layer[..., 3] == 0)` pixels in
        `layer` to `(0, 0, 0, 0)`.
     2. Write into `region`:
        - If `p.full` is true: `region[...] = layer`.
        - Else if `p.mask` is not `null`: decode the mask, squeeze a
          trailing size-1 dimension if present, verify shape `(bh, bw)`
          (reject otherwise), let `keep = (mask > 0)`, then
          `region[keep] = layer[keep]`.
        - Else if `codec` is one of `"raw"`, `"jxl_raw"`, `"jxl_jpg"`,
          `"ai_jxl"`: `region[...] = layer`.
        - Else if `has_alpha` is true: `region[...] = layer`.
        - Else (`has_alpha` is false): `keep = (layer[..., 3] == 255)`,
          then `region[keep] = layer[keep]`.
7. Return `canvas`.

An entry with `parent = null`, no `bg` and no patches decodes to a fully
transparent image. Writers SHOULD NOT produce one.

### 5.1 Exporting

A Reader MAY export an entry in a narrower mode when the flags allow it:
drop alpha when `has_alpha` is false, and use a single grey channel when
`gray` is true.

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

For an entry with `lossy: true`, `sha` is computed from the source pixels
**before** lossy compression. It identifies the source for deduplication and
does not describe the decoded pixels. A Reader verifying such an entry
MUST check only that the decoded dimensions equal `(h, w)`.

For every other entry a Reader that verifies MUST compare the digest of the
decoded canvas with `sha`.

---

## 7. Writer and Implementation Guidance

This section is non-normative unless it says MUST.

### 7.1 Ordering and deduplication

Writers SHOULD place likely parents before their children. A common approach
is to hash each source image, detect exact duplicates (empty `patches`,
`parent` set, `off = [0, 0]`), and for near-duplicates find the largest
matching region and store only the differing rectangles as patches.

### 7.2 Reader caching

For archives with deep dependency chains, a byte-budgeted LRU cache of
decoded ancestors (for example 512 MB to 1 GB, counted in bytes and not in
number of images) greatly reduces repeated decoding. Concurrent requests for
the same ancestor SHOULD be coalesced so that it is decoded only once
(single-flight, keyed by `id`).

### 7.3 Fast export paths

- `codec == "jxl_jpg"` and export as `.jpg`: reconstruct the original bytes
  with the JPEG-reconstruction path.
- `codec` is `"jxl_raw"` or `"raw"`: the blob can be written out directly
  without re-encoding.
- Otherwise: decode the canvas, then encode to the requested format,
  restoring `meta_text` where the target format supports it.

### 7.4 Names

`name` comes from untrusted input. A Reader that writes files named after
entries MUST treat `name` as a relative path and MUST reject or sanitise any
name that is absolute, contains a `..` segment, contains a NUL byte, or
(on Windows) contains a drive letter or a backslash. See section 8.

### 7.5 Large metadata

Collections with many files that carry large `meta_text` values (tens of
kilobytes each) make the index large. Writers MAY deduplicate identical
strings or keep the index small by other means. This revision defines no
out-of-line storage for metadata.

### 7.6 Appending or modifying an existing file

A Writer that updates a file in place SHOULD use the following order so that
an interruption leaves the previous state readable:

1. Write new blobs after the old footer, or into free space.
2. Write the complete new index after everything else.
3. `fsync`.
4. Overwrite the 32-byte header (new `index_off`, `index_len`, `crc32`) in
   a single write.
5. `fsync`.

Only after step 5 may the space of the old index be reused. Bytes between
`32` and `index_off` that no entry references are permitted and MUST be
ignored by Readers.

---

## 8. Security Considerations

SLJX files must be treated as untrusted input.

- **Bounds.** Check every range, rectangle and offset before use
  (sections 1.3, 2.5 and 5). Never index with unchecked or negative values.
- **Allocation.** `w * h * 4` can be very large. A Reader SHOULD enforce an
  implementation limit on pixel count and reject larger entries.
- **Decompression.** The index is zlib data. A Reader SHOULD cap the
  decompressed size of the index and SHOULD cap the decoded size of each
  layer, to prevent decompression bombs.
- **Recursion.** Dependency order (section 2.3) forbids cycles, but chains
  can be long. A Reader SHOULD avoid unbounded native recursion.
- **Shape mismatch.** A decoded layer whose shape differs from `(bh, bw)`
  (or a decoded mask whose squeezed shape differs from `(bh, bw)`) MUST be
  rejected.
- **Paths.** See section 7.4.
- **Third-party decoders.** Layers are decoded by JPEG XL, PNG and other
  image decoders, which have their own attack surface. Keep them updated.
- **Integrity.** `crc32` detects accidental header damage only. It is not a
  cryptographic check. `sha` verifies decoded pixels for non-lossy entries,
  not authenticity.

---

## 9. Extensibility

- Readers MUST ignore unknown fields in the root object, in entries and in
  patches.
- The names `free`, `deleted` and `refcount` are reserved for future
  definition by this specification. Writers MUST NOT use them with other
  meanings.
- Writers MAY add their own fields. To avoid collisions, such fields SHOULD
  use an `x_` prefix, for example `x_myapp_tag`.
- A change that alters how existing fields are decoded requires a new
  `version` value in the header.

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
- PNG Specification (ISO/IEC 15948), for `tEXt` and `iTXt` chunks.