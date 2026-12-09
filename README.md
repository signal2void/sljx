# SLJX

SLJX is a single-file container for collections of raster images. Images can
be stored relative to one another, so pixels that appear in several images
are stored only once, and any image can still be read on its own without
unpacking the rest.

It is aimed at large sets of similar images, for example series of
variations, edits and generations of the same picture, where ordinary
archives either re-store the same pixels many times or must be unpacked as a
whole.

This repository contains the format specification. See [SPEC.md](SPEC.md).

## Features

- **Lossless by default.** Pixels are stored with lossless JPEG XL and are
  restored exactly.
- **Cross-image deduplication.** An image can reuse a region of an earlier
  image (`parent` with an offset, `refs`) and store only the rectangles that
  differ (`patches`). Exact duplicates cost no pixel data.
- **Random access.** A 32-byte header points to a compressed JSON index; each
  image is located by `[offset, length]` and decoded without scanning the
  file.
- **Byte-exact JPEG round trip.** JPEG sources can be recompressed
  losslessly with JPEG XL and later restored to the identical `.jpg` bytes.
- **Optional perceptual mode.** For collections where visually lossless is
  enough, entries can be stored with lossy JPEG XL and are marked as such.
- **Metadata kept.** Text chunks from PNG sources (generation prompts,
  parameters, workflow data) are stored with each entry.
- **Self-verifying.** Every lossless entry carries a BLAKE2b-128 digest of
  its decoded pixels.
- **Simple structure.** Header, blobs, index. No external dependencies
  beyond zlib, JSON and the image codecs.

## File layout

```
+------------------+-------------------------+------------------------+
| 32 B header      | Data Region (blobs)     | Footer Index (zlib JSON)|
+------------------+-------------------------+------------------------+
```

| Offset | Size | Field       | Value |
|--------|------|-------------|-------|
| 0      | 8    | `magic`     | `SLJXPOOL` |
| 8      | 4    | `version`   | `1` |
| 12     | 8    | `index_off` | start of the compressed index |
| 20     | 8    | `index_len` | length of the compressed index |
| 28     | 4    | `crc32`     | CRC-32 of bytes 0..27 |

All integers are little-endian. The complete rules, the index schema and the
decoding algorithm are in [SPEC.md](SPEC.md).

## Reading the index

Python 3, standard library only:

```python
import json
import struct
import zlib

MAGIC = b"SLJXPOOL"


def read_index(path):
    with open(path, "rb") as f:
        header = f.read(32)
        if len(header) != 32:
            raise ValueError("file too short")
        magic, version, index_off, index_len, crc = struct.unpack("<8sIQQI", header)
        if magic != MAGIC:
            raise ValueError("not an SLJX file")
        if crc != zlib.crc32(header[:28]) & 0xFFFFFFFF:
            raise ValueError("header checksum mismatch")
        if version != 1:
            raise ValueError(f"unsupported format revision {version}")
        f.seek(0, 2)
        if index_off < 32 or index_off + index_len > f.tell():
            raise ValueError("index out of range")
        f.seek(index_off)
        return json.loads(zlib.decompress(f.read(index_len)).decode("utf-8"))


index = read_index("collection.sljx")
for e in index["entries"]:
    print(e["id"], e["name"], f'{e["w"]}x{e["h"]}', e["codec"], e["stored"])
```

Decoding the pixels of an entry is described step by step in section 5 of
[SPEC.md](SPEC.md).

## Status

The specification is a draft. Implementations should treat SLJX files as
untrusted input; see the security section of the specification.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for the
full text and [NOTICE](NOTICE) for attribution.

Unless you explicitly state otherwise, any contribution intentionally
submitted for inclusion in this work shall be licensed under the same terms,
without any additional terms or conditions.
