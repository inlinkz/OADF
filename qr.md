# QR transfer

**Version 1**

QR transfer moves OADF version 1 files and packages between devices using standard QR codes. It needs no network, no cloud account, no pairing, and no vendor-specific protocol: any phone, tablet, desktop, web app, scoreboard, or printed sheet can send or receive the same data.

QR is transport only. Scanning restores standard OADF version 1 files (`OADF.md`). It does not introduce a second archery data model.

## Two modes

| Mode | Prefix | Encoding | Best for |
| --- | --- | --- | --- |
| **Plain** | `# OADF:` | Raw UTF-8 YAML (or CSV) | Small rounds, targets, templates, programmes, or universal manual scan with any camera app or LLM |
| **Compressed** | `OADF1Z:` | RFC 9285 Base45 over raw DEFLATE of a ZIP bundle | Full sessions, multi-card rounds, heart-rate or aim CSV sidecars, and multi-file packages |

Both modes support single static QR codes (`1/1`) and multi-frame sequences (`1/N` … `N/N`) scanned in any order.

## Plain mode (`# OADF:`)

Plain mode wraps raw UTF-8 OADF text behind a single `#` comment header line. Because `#` begins a YAML comment, a single-frame (`1/1`) plain QR code of a YAML file is already a valid OADF v1 YAML document if scanned with a generic camera and pasted directly into a note, editor, or language model.

```text
# OADF:<part>/<total>|id:<crc32>|file:<path>
<raw UTF-8 text slice>
```

### Header fields

Line 1 starts with `# OADF:` and ends with `\n`. Fields are separated by `|`:

| Field | Required | Format | Meaning |
| --- | --- | --- | --- |
| `<part>/<total>` | yes | 1-based decimal integers, no leading zeros | Frame index and total frames (`1 <= part <= total <= 999`), immediately after `# OADF:` |
| `id:<crc32>` | yes | 8 uppercase hex chars (`0-9A-F`) | IEEE 802.3 CRC-32 of the reassembled UTF-8 file bytes (after header lines are stripped) |
| `file:<path>` | no | Relative package path | Suggested OADF path (for example `targets/wa-full.target.yaml`). Must follow `OADF.md` Path rules and contain no `|` or newline |

Unknown `|key:value` fields in the header are ignored by readers.

### Plain mode rules

- **Encoding.** Writers emit UTF-8 with `\n` line endings (QR Byte mode). For multi-frame plain transfers (`total > 1`), writers split the raw UTF-8 text on character boundaries — preferably on `\n` line boundaries — so each frame remains readable on its own.
- **Reassembly.** Readers normalize `\r\n` to `\n`, strip line 1 (`# OADF:...\n`) from each frame, and concatenate the bodies in order `1..total` without inserting extra newlines. Readers must not strip trailing `\n` from frame bodies.
- **Verification.** Compute IEEE 802.3 CRC-32 over the concatenated UTF-8 bytes and compare it to `id`. If it mismatches, discard the buffered frames for that transfer so scanning can restart.
- **Standalone documents.** A single plain document (such as a `scorecard` or `programme`) may reference relative paths or ids not included in the scan. Readers import it using inline snapshots (such as equipment `title`/`rev`/`at` or repeated `weather`) and preserve unresolved references.

## Compressed mode (`OADF1Z:`)

Compressed mode packs one or more OADF v1 files into a standard ZIP archive, compresses the archive as one raw DEFLATE stream, encodes it in RFC 9285 Base45, and splits it into pure QR Alphanumeric frames:

```text
OADF1Z:<part>/<total>:<crc32>:<data>
```

| Field | Format | Meaning |
| --- | --- | --- |
| `OADF1Z` | Literal `OADF1Z` | Protocol prefix: OADF QR transport version `1`, compressed (`Z`) |
| `<part>/<total>` | 1-based decimal integers, no leading zeros | Frame index and total frames (`1 <= part <= total <= 999`) |
| `<crc32>` | 8 uppercase hex chars (`0-9A-F`) | IEEE 802.3 CRC-32 of the **uncompressed** ZIP archive bytes |
| `<data>` | RFC 9285 Base45 slice | Non-empty slice of the Base45-encoded raw DEFLATE stream |

Every character in an `OADF1Z:` frame belongs to the 45-character ISO/IEC 18004 **QR Alphanumeric mode** alphabet (`0-9`, `A-Z`, space, `$`, `%`, `*`, `+`, `-`, `.`, `/`, `:`). This avoids raw-binary UTF-8 corruption in scanner SDKs while packing 16 payload bits into 16.5 QR bits (3.1% overhead).

### Archive and compression

- **Archive.** A standard ZIP archive containing standard OADF v1 files at package-relative paths — either a complete package (`oadf.yaml` at the root plus linked files) or a subset of OADF files (for example a scorecard plus its heart-rate CSV).
- **Solid compression.** Writers should store ZIP entries uncompressed (**method `0` / `STORE`**) so the outer raw DEFLATE compresses repeated YAML keys and CSV timestamps across all files together. Readers must accept standard ZIP entries using either `STORE` (0) or `DEFLATE` (8).
- **DEFLATE.** Outer compression is **raw DEFLATE** per RFC 1951 — no zlib header or Adler-32 trailer (RFC 1950), and no gzip header or trailer (RFC 1952).
- **Media.** QR transfer is meant for structured data (YAML and compact CSVs), not large photographs or multi-hour raw sensor dumps. When exporting a package for QR, writers should omit large `media/` binaries (and heavy `series/` CSVs) along with their descriptor entries so every remaining path inside the archive resolves.

### Base45 (RFC 9285)

The 45-character alphabet (indices `0`–`44`, where index `36` is ASCII space `0x20` and index `44` is `:`):

```text
0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ $%*+-./:
```

Encode pairs of bytes `[a, b]` as three characters (least-significant base-45 digit first), and a single trailing byte `[a]` as two characters:

```text
pair [a, b]: v = (a << 8) + b
             c = v % 45,  d = (v // 45) % 45,  e = v // 2025  ->  A[c] A[d] A[e]

single [a]:  c = a % 45,  d = a // 45                         ->  A[c] A[d]
```

Decode groups of three characters `(c, d, e)` as `v = c + 45*d + 2025*e` (reject if `v > 65535`) into `[v >> 8, v & 0xFF]`, and a final pair `(c, d)` as `v = c + 45*d` (reject if `v > 255`) into `[v]`. Reject input whose length modulo 3 is `1`.

### Compressed encoding

1. Build a standard ZIP archive containing the OADF v1 files (UTF-8 `\n` line endings; `STORE` entries recommended).
2. Compute `<crc32>` over the **uncompressed** ZIP bytes using IEEE 802.3 CRC-32 (reflected polynomial `0xEDB88320`, init `0xFFFFFFFF`, final XOR `0xFFFFFFFF`), formatted as 8 uppercase hex digits.
3. Compress the ZIP bytes with raw DEFLATE (RFC 1951).
4. Encode the compressed bytes with RFC 9285 Base45.
5. Choose `total` (`1 <= total <= 999`) and partition the Base45 string into `total` contiguous, non-empty slices. Writers should balance slice lengths within 1 character (`floor(len / total)` or `ceil(len / total)`) so animated frames render at a constant QR version.
6. Emit `OADF1Z:<part>/<total>:<crc32>:<slice>` for `part` from `1` to `total`.

### Compressed decoding

1. Strip only leading or trailing `\r` and `\n`. **Do not trim spaces (`0x20`)** — space is a valid Base45 character (digit `36`).
2. Normalize ASCII lowercase `a-z` to `A-Z` (handles OS URI handlers that lowercase schemes while leaving spaces and symbols untouched). Ignore frames that do not start with `OADF1Z:`.
3. Split on the **first three `:` characters only** into `OADF1Z`, `<part>/<total>`, `<crc32>`, and `<data>`. Do not split `<data>` on `:`, because `:` is Base45 digit `44`.
4. Validate `1 <= part <= total <= 999` (decimal integers, no leading zeros), 8 hex digits for `<crc32>`, and that `<data>` is non-empty and contains only characters from the Base45 alphabet.
5. Buffer frames keyed by `(<total>, <crc32>)`. Accept frames in any order. Ignore duplicate `(<part>, <data>)`. If `<part>` repeats with different `<data>`, clear the buffer for that transfer and start again with the new frame.
6. When all parts `1..total` arrive, concatenate `<data>` in order `1..total` and decode RFC 9285 Base45.
7. Inflate with raw DEFLATE (RFC 1951) while enforcing the decoded size limit.
8. Verify IEEE 802.3 CRC-32 of the inflated ZIP bytes equals `<crc32>`. If Base45 decode, inflate, or CRC-32 fails, discard the buffered frames for that transfer so scanning can restart cleanly.
9. Extract the ZIP entries, verifying every path follows `OADF.md` Path rules, and import the resulting OADF v1 files.

## QR rendering and transfer guidance

Readers must accept any valid ISO/IEC 18004 QR Code Model 2 symbol. These defaults give reliable scanning across phones, tablets, desktops, and outdoor light:

| Parameter | Screen (single) | Screen (animated) | Printed paper |
| --- | --- | --- | --- |
| Symbology | QR Model 2 | QR Model 2 | QR Model 2 |
| Error correction | L (7%) or M (15%) | L (7%) | M (15%) |
| Target frame length | Up to ~800 B (plain) or ~1,200 chars (`OADF1Z`) | 350–650 chars/frame | Up to ~1,200 chars/code |
| Contrast | Dark modules on light background | Dark modules on light background | Dark ink on light paper |
| Quiet zone | At least 4 modules | At least 4 modules | At least 4 modules |

- **Avoid inverted colors.** Do not render light modules on a dark background; many cameras fail to lock on inverted symbols.
- **Animated playback.** Loop frames `1..total` continuously at **3–5 frames per second** (200–333 ms per frame), with pause and manual previous/next controls for bright sunlight or older cameras.
- **Printed multi-QR sheets.** Multi-frame transfers in either mode may be printed as numbered static QR codes (`1/3`, `2/3`, `3/3`) on paper and scanned in any order.
- **Receiver feedback.** Show frame progress (for example `3 / 4`) during multi-frame scanning so the sender knows when to stop.

As a sizing reference, the worked 5-file session (`oadf.yaml`, `maria.person.yaml`, `2026-10-20.session.yaml`, `2026-10-20-1820.scorecard.yaml`, and `heart-2026-10-20.csv` — 5,194 bytes raw) compresses with `STORE` ZIP + raw DEFLATE to 1,573 bytes (2,360 Base45 characters), fitting in **4 animated frames** of 590 characters each.

## Limits and safety (version 1)

| Limit | Rule |
| --- | --- |
| Frame count (`total`) | `1`–`999` |
| Single QR code length | Must fit ISO/IEC 18004 QR Model 2 capacity (hard max 4,296 Alphanumeric chars or 2,953 UTF-8 bytes at EC L) |
| Max decoded size | Readers must enforce an upper bound during streaming decompression and ZIP extraction to block decompression bombs. Recommended default: **4 MiB** (`4,194,304` bytes) |
| Entry paths | Both plain `file:` and ZIP entry paths must follow `OADF.md` Path rules: relative to package root, `/` separators, no leading `/`, no drive prefixes, no `..` segments escaping root, and no symlinks |

## Extensibility

- Additive OADF v1 fields, block types, equipment types, devices, target kinds, and `extensions.<toolId>` pass through both modes unchanged.
- Plain mode ignores unknown `|key:value` header fields.
- Breaking changes to compressed framing will increment the prefix to `OADF2Z:`. Readers must ignore QR codes with an unknown prefix rather than crashing.

## Conformance

A writer:

- Encodes valid OADF v1 files or packages without introducing a second schema.
- Uses `# OADF:<part>/<total>|id:<crc32>[|file:<path>]\n` for Plain mode and `OADF1Z:<part>/<total>:<crc32>:<base45>` for Compressed mode.
- Computes `<crc32>` as IEEE 802.3 CRC-32 over the uncompressed payload bytes (raw UTF-8 file in Plain mode; uncompressed ZIP archive in Compressed mode).
- Uses RFC 1951 raw DEFLATE and RFC 9285 Base45 for `OADF1Z:`.
- Renders standard QR Code Model 2 symbols (dark on light, ≥ 4-module quiet zone).

A reader:

- Supports both Plain (`# OADF:`) and Compressed (`OADF1Z:`) modes.
- Accepts frames in any order and deduplicates repeated frames from looping sequences.
- Preserves trailing `\n` in Plain mode and preserves all spaces (`0x20`) and colons (`:`) inside `OADF1Z:` Base45 payloads.
- Rejects malformed frames, invalid Base45, CRC-32 mismatches, decompression bombs, and unsafe paths.
- Outputs standard OADF v1 files and preserves unknown OADF keys per `OADF.md`.

## Test vectors

All inputs below use UTF-8 with `\n` line endings and a single trailing `\n`.

### Vector 1: Plain mode, single frame (`1/1`)

Input is `example/targets/wa-full.target.yaml` (62 bytes, CRC-32 `970E7238`). The QR string is valid YAML as-is:

```yaml
# OADF:1/1|id:970E7238|file:targets/wa-full.target.yaml
oadf: 1
type: target
id: wa-full
title: WA Full
kind: wa-full
```

### Vector 2: Plain mode, two frames (`1/2`, `2/2`)

Input is `example/templates/wa18.session-template.yaml` (206 bytes, CRC-32 `0A91EAE9`).

Frame 1 (header + first 4 lines, ending with `\n`):

```yaml
# OADF:1/2|id:0A91EAE9|file:templates/wa18.session-template.yaml
oadf: 1
type: session_template
title: WA 18
blocks:
```

Frame 2 (header + remaining 6 lines, ending with `\n`):

```yaml
# OADF:2/2|id:0A91EAE9|file:templates/wa18.session-template.yaml
  - type: text
    body: Twenty arrows on the blank bale, then one scored card.
  - type: bulk
    label: Blank bale
  - type: scorecard
    label: WA 18
```

### Vector 3: Compressed mode (`OADF1Z`), two-file ZIP bundle (`1/2`, `2/2`)

Input is a deterministic `STORE` ZIP archive (398 bytes, CRC-32 `1CA3E32E`, zero DOS timestamps) containing two files from `example/`:

- `targets/wa-full.target.yaml` (62 bytes)
- `archers/maria/series/aim-1-1-1.csv` (35 bytes)

Compressed with raw DEFLATE level 9 (214 bytes, 321 Base45 characters) and split evenly across two frames (181 and 180 characters total; notice the embedded `:` and space characters inside `<data>`):

```text
OADF1Z:1/2:1CA3E32E:-M1O.C*825BC66C7K0TH46NTON1:N1*T5OGOG8A-8B%0KEKA/3C8ELU.A+TI$:0ZXTD-4N8TP05/YKZ85%LEGSA:YKU95+S4DG6.XLQCK4JN5G6GKES*LDOOGY2:885.T6R7LIP7Q2HTOPX9W7D6464CGLC2PI0EJ
OADF1Z:2/2:1CA3E32E:C4KE$JDXJM/.D3DAIOK9FE3DA/LD:/F6:CR0MW510V4-5JN*4FWTAWC4R4W7EHFT523UPT3I3Y739CJHC3143BHGG%8UF7.50*:L13EP 41*08$35V0R$N6-DIQNCA2GXJJ+1TBFMPM0TA$96DD61VCAAC402QH1
```

Because ZIP metadata and raw DEFLATE bitstreams vary across encoders, a writer need not emit identical `<data>` bytes, provided `<crc32>` matches its uncompressed ZIP bytes and the frames decode back to the same two OADF files. A reader must decode the two frames above in either order (`1/2` then `2/2`, or `2/2` then `1/2`), verify CRC-32 `1CA3E32E`, and extract both exact files.
