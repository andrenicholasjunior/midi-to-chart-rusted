# Rust Editor chart formats

The Export Chart dialog supports three project formats.

## `.adrc` — compatibility archive

A standard ZIP archive using stored entries:
- `Stuff.json`: song metadata, selected stage ID, and Rust Editor stage settings
- `Sections.json`: section lengths, ownership, and note ranges
- `Notes.json`: materialized notes and symbolic compressed-pattern definitions

The archive is ZIP-compatible. This writer uses ZIP32 and uncompressed entries.

## `.adrcbin` — editor binary envelope

Little-endian envelope:
- 8 bytes: `ADRCBIN1`
- u32: version (1)
- u32: flags (currently 0)
- u32: metadata JSON length
- u64: Zstandard payload length
- u32: CRC-32 of the stored payload
- metadata JSON bytes
- Zstandard-compressed FNFEBIN5 payload (FNFEBIN4 remains readable)

The payload preserves the editor's symbolic high-density patterns. This is the Rust Editor ADRCBIN1 definition and is not asserted to be byte-for-byte compatible with other third-party ADRCBIN files.

## `.adrcx` — native custom container

- 8-byte magic: `ADRCX001`
- u32 version: 1
- u32 header size: 64
- u32 chunk count
- u32 reserved
- u64 directory offset
- u64 file size
- u32 header CRC-32 (computed with this field zeroed)
- 20 reserved bytes

Each 40-byte directory entry:
- 4-byte chunk tag
- u32 flags (bit 0 = Zstandard compressed)
- u64 payload offset
- u64 stored size
- u64 uncompressed size
- u32 CRC-32 of stored payload
- u32 reserved

Chunks:
- `META`: compressed JSON metadata
- `SECT`: compressed JSON section information
- `NOTE`: compressed FNFEBIN5 stream

Payloads are aligned to 8-byte boundaries. The note stream retains exact decimal-string pattern counts through the editor's FNFEBIN5 representation. FNFEBIN5 adds stage ID, asset directory, zoom, camera speed, pixel-stage flag, and girlfriend/opponent/player start coordinates. Existing FNFEBIN4 streams still load with default stage settings.

## Stage metadata

Charts store one selected stage configuration. The Song tab's collapsible Stage Settings section includes a quick preset list (`stage`, `spooky`, `philly`, `limo`, `mall`, `mallEvil`, `school`, `schoolEvil`, and `tank`), a custom stage ID, asset directory, default zoom, camera speed, pixel-stage toggle, and character start positions. The stage metadata is stored in `rustEditorStage`; JSON also writes the standard `stage` string. This config is metadata only: the editor does not yet load or render background/stage Lua assets.

## Existing formats

The previous `.json`, `.bin`, and `.bin.zst` export options remain available. `.bin.zst` now writes FNFEBIN5 while retaining FNFEBIN4 read support. Legacy `.bin` cannot encode custom stage data, so export is blocked when non-default stage settings are present rather than silently dropping them.

## Note lane ownership

Inside Rust Editor and in the `FNFEBIN5` payload used by ADRCX, lanes are
stored as absolute sides: the first half of the lane range is opponent and the
second half is player. `mustHitSection` is retained independently for section
camera/ownership metadata. This prevents a section flag from changing the side
of notes already stored in ADRCX.

The JSON importer recognizes both Psych conventions:
- Legacy charts (no `psych_v1` format marker): `mustHitSection` determines
  whether the lower or upper lane half belongs to the player.
- `psych_v1` and `psych_v1_*` charts: lower lanes are always player and upper
  lanes are always opponent, independent of `mustHitSection`.

JSON export writes the legacy-compatible tuple convention without a
`psych_v1` marker, converting from the editor's absolute lane layout. The
ADRCX binary note payload does not use section-relative lane encoding.
