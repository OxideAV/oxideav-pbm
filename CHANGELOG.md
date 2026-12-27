# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.7](https://github.com/OxideAV/oxideav-pbm/compare/v0.0.6...v0.0.7) - 2026-12-27

### Other

- Require oxideav-core 0.3

## [0.0.6](https://github.com/OxideAV/oxideav-pbm/compare/v0.0.5...v0.0.6) - 2026-12-13

### Other

- Use iterator-based loops for strict Clippy on Rust 1.100
- API hygiene: non_exhaustive Magic / Tupltype + header records
- edition 2024, MSRV 1.95

### Added

- `PfmInfo::new(little_endian, scale)` and `PfmHeaderInfo::new(little_endian, scale, channels)`.

### Changed

- API hygiene: `header::Magic`, `header::Tupltype`, `header::PfmInfo`,
  `header::Header` and `pfm::PfmHeaderInfo` are now `#[non_exhaustive]`
  (match the enums with a `_` arm). The deprecated `PbmEncodeFormat`
  is unchanged.
- edition 2024, MSRV 1.95

## [0.0.5](https://github.com/OxideAV/oxideav-pbm/compare/v0.0.4...v0.0.5) - 2026-10-04

### Other

- reject whitespace before the first magic (multi fuzz crash)
- README examples use the current registry API
- Fleet sweep: encode_all for concatenated streams, crates.io exclude
- README in the contract order + CHANGELOG Added/Changed/Deprecated for the contract migration
- contract tests, fuzz targets on the contract surface, standalone clippy in CI
- IMAGE_CRATE_API contract surface — probe/info/decode*/encode*, PbmImage contract shape, options, registry adapters
- hide internal pub surface from rustdoc/semver (fleet rule 2026-09-01)
- satisfy clippy::byte_char_slices (stable 1.97)
- hostile-header regression suite
- reject zero-dimension images; add recode fixed-point fuzz target
- decode→encode→decode fixed-point identity test
- add CI / crates.io / docs.rs / MIT-license badges
- document r380 typed introspection + stream-dispatch helpers
- end-to-end 16-bit ASCII encode round-trip integration tests
- 16-bit ASCII encode for P2 (Gray16Le) and P3 (Rgb48Le)
- add framework-free peek_magic + probe_is_netpbm front door
- unify on-disk body length behind Header::body_byte_len
- add PbmPixelFormat introspection + PbmImage layout helpers
- framework Decoder path decodes every image in a multi-image packet
- round 331 — PFM-only multi-image stream walker decode_pfm_multi
- encode-side scale-factor folding (apply_inverse_pfm_scale + encode_pfm_scaled)
- round 319 — header-carrying stream-walk entries
- round 313 — length-aware PFM entry decode_pfm_consumed
- refresh to current status, drop per-round changelog cruft
- round 305 — opt-in PFM scale-factor application (apply_pfm_scale + decode_pfm_scaled)
- add `multi` target for the multi-image stream walker (round 299)
- decode multi-image (concatenated) Netpbm/PAM/PFM streams
- native 16-bit GRAYSCALE_ALPHA via new Ya16Le pixel format
- PFM decode: reject degenerate scale line (±0.0, ±inf), not just NaN
- typed Magic::wire_bytes + is_binary/is_pnm predicates
- per-row vector-lane channel shuffle (~22x faster vs r250)
- per-row memcpy / row-swap bytewise fast path
- drop release-plz.toml — use release-plz defaults across the workspace
- per-row memcpy MonoBlack fast path (~520x faster vs r247)
- typed comment-iteration accessor iter_pnm_header_comments
- per-row memcpy bit packer (~590× faster vs r228)
- P7 GRAYSCALE 16-bit row-level LE→BE byte-swap
- 16-bit encode LE→BE swap: row-level autovectorizable helper (~18× faster)
- binary 16-bit byte-swap: row-level autovectorizable helpers
- PFM big-endian byte-swap: row-level autovectorizable helper (~15× faster)
- PFM (Pf/PF) coverage: dedicated fuzz target + 12 criterion benches

### Fixed

- `decode_all` no longer skips whitespace **before the first image**: a
  file starts with its two-byte magic (staged `pbm/README`), so a leading
  newline is `InvalidData` from every entry point (`probe` / `info` /
  `decode` already said so). Found by the `multi` fuzz target (unit
  `ClA1MQoxCjIO`: `"\nP51\n1\n2\x0e"` decoded one frame while `info`
  failed); whitespace between images is still a valid separator.

### Added

- `encode_all(&[Frame], &EncodeOptions) -> Result<Vec<u8>, Error>`: the
  mirror of `decode_all`, writing the frames' images back to back as one
  concatenated Netpbm / PAM / PFM stream (each as `encode` would under
  the same options; `Frame::header` / `delay` are not consulted).
  `Frame::from_image(PbmImage)` wraps a caller-built image with the
  header the default encoder writes for it. Pinned:
  `decode_all(encode_all(frames)) == frames` for every decodable layout.
- `Cargo.toml` `exclude = ["/tests", "/fuzz"]` (crates.io 10 MiB cap).

- Round 467: the `IMAGE_CRATE_API` contract surface at the crate root —
  `probe`, `info -> ImageInfo`, `decode` / `decode_with(&DecodeOptions)`
  / `decode_rgb8 -> RgbImage` / `decode_rgba8 -> RgbaImage` /
  `decode_all` / `decode_all_with -> Vec<Frame>` / `decode_from<R: Read>`,
  `encode(&PbmImage, &EncodeOptions)` / `encode_rgb8` / `encode_rgba8` /
  `encode_to<W: Write>`; types `Plane`, `ColorInfo` + `ColorRange`,
  `Metadata`, `RgbImage`, `RgbaImage`, `ImageInfo` (with the parsed
  `header` as the format extra), `Frame { image, delay, header }`,
  `DecodeOptions` (`max_width` / `max_height` / `max_pixels` /
  `max_bytes` default 1 GiB / `strict`), `EncodeOptions` (`ascii`, `pam`,
  `maxval`, `tupltype`, `pfm_little_endian`, `pfm_scale`), the
  `PixelFormat` and `Error` aliases. `PbmImage` gained `new` / `packed` /
  `from_rgb8` / `from_rgba8` (fallible, geometry validated), `width()` /
  `height()` / `format()` / `stride()`, `as_bytes()` / `into_raw()`,
  `to_rgb8()` / `to_rgba8()` (exact kernels for every layout; 16-bit by
  round-half-up, float clamped then ×255). `PbmPixelFormat::MonoWhite`
  (encode-side input, inverted to the P4 sense), `row_bytes()`, `ALL`.
  `PbmError::LimitExceeded` and `PbmError::Io(std::io::Error)` (+
  `From<std::io::Error>`).
- Round 467: `EncodeOptions::maxval` writes any `MAXVAL` in 1..=65535
  (samples rescaled by round-half-up, one or two big-endian bytes on
  disk), `EncodeOptions::tupltype` writes a custom PAM token, and
  `EncodeOptions::pam` forces the P7 container for every integer layout
  (bilevel as `BLACKANDWHITE`, `MAXVAL 1`).
- Round 467: `DecodeOptions::strict` rejects a sample above `MAXVAL`
  (plain-text P2 / P3 and binary bodies at a non-natural `MAXVAL`)
  instead of clamping it; lenient decoding is unchanged byte-for-byte.
- Round 467 (`registry`): `make_decoder` / `make_encoder` re-exported at
  the root; `From<PbmImage> for VideoFrame`, `PbmImage::from_video_frame`
  and `TryFrom<(&VideoFrame, &CodecParameters)>` (crate `Error`);
  `to_core_pixel_format` / `from_core_pixel_format` plus `From` /
  `TryFrom` between `PbmPixelFormat` and `oxideav_core::PixelFormat`
  (now 1:1 for every layout: `Ya16Le`, `GrayF32Le`, `RgbF32Le`,
  `MonoWhite`, `Bgra` included and advertised by the container);
  `CodecOptionsStruct` schema for `EncodeOptions` so the framework
  encoder accepts `ascii` / `pam` / `maxval` / `tupltype` /
  `pfm_little_endian` / `pfm_scale`; `LimitExceeded` maps to
  `oxideav_core::Error::ResourceExhausted`.
- Round 467: `tests/image_crate_api.rs` pins the contract (shape,
  fallible constructors, `encode_rgb8` → P6 / `encode_rgba8` → P7
  `RGB_ALPHA`, lossless round trip per layout and flavour, limits,
  strictness, colour defaults, deprecated wrappers, registry adapters);
  fuzz targets `decode` / `multi` / `recode` / `encode_roundtrip` drive
  the contract surface; `ci-standalone` now also runs clippy.

### Changed

- Round 467: `PbmImage` is the contract shape — `pixel_format` is now
  `format`, `pts` is gone (the registry adapter carries the packet
  timestamp), `color: ColorInfo` and `metadata: Metadata` were added, and
  the struct is `#[non_exhaustive]` (construct through `PbmImage::packed`
  / `new`). `PbmImage::validate` returns the crate `Result`.
- Round 467: `PbmPixelFormat::GrayF32` / `RgbF32` are renamed
  `GrayF32Le` / `RgbF32Le` to mirror `oxideav_core::PixelFormat`; the old
  names remain as deprecated associated constants. The enum is
  `#[non_exhaustive]`.
- Round 467: `PbmError` no longer derives `Clone` / `PartialEq` / `Eq`
  (it carries `std::io::Error`); match on the variant or on `Display`.
  The enum is `#[non_exhaustive]`.
- Round 467: the framework `Decoder` / `Encoder` are thin adapters over
  the standalone `decode_all` / `encode` (one implementation); the
  encoder rebuilds the image through `PbmImage::from_video_frame`.
- Round 467: `PbmImage::color` is filled with the family's documented
  convention — `ColorInfo::netpbm_default()` (full range, BT.709
  primaries and transfer, identity matrix) for P1–P7 and
  `ColorInfo::pfm_default()` (full range, linear transfer, primaries
  unspecified) for `Pf` / `PF`.
- Round 467: a header whose decoded plane would exceed
  `DecodeOptions::max_bytes` (default 1 GiB) now fails with
  `LimitExceeded` from the header alone; previously the body-length
  check reported `InvalidData`.

### Deprecated

- Round 467 (one release, thin wrappers over the contract functions):
  `decode_pbm` → `decode` (the format is `PbmImage::format`),
  `decode_pbm_multi` / `decode_pbm_multi_with_headers` → `decode_all`
  (`Frame::header`), `decode_pbm_consumed` / `decode_pbm_header_consumed`
  → `decode` / `decode_all` / `info`, `encode_pbm` → `encode`,
  `encode_pbm_ascii` / `encode_pbm_ascii_plane` → `encode` with
  `EncodeOptions::with_ascii(true)`, `encode_pbm_plane` → `encode`,
  `encode_pbm_with_format` + `PbmEncodeFormat` → `encode` with
  `EncodeOptions` fields, `probe_is_netpbm` → `probe`, `PbmPlane` →
  `Plane`, `PbmPixelFormat::GrayF32` / `RgbF32` → `GrayF32Le` / `RgbF32Le`,
  and under `registry` `pixel_format_to_pbm` / `pbm_to_pixel_format` →
  `from_core_pixel_format` / `to_core_pixel_format`.

- Round 380: 16-bit ASCII encode support — `encode_pbm_ascii` /
  `encode_pbm_ascii_plane` (and the explicit `PbmEncodeFormat::Pnm2` /
  `Pnm3` selectors) now accept `Gray16Le` → P2 ASCII PGM and `Rgb48Le`
  → P3 ASCII PPM, both with MAXVAL 65535. `pgm(5)` / `ppm(5)` permit a
  MAXVAL up to 65535 for the plain (ASCII) form just as for the raw
  form — the body is plain decimal integers either way. Previously the
  ASCII path rejected both 16-bit formats with `Unsupported`. The new
  emitters round-trip pixel-exactly back through the decoder.
- Round 380: standalone, framework-free `peek_magic(input) -> Option<Magic>`
  and `probe_is_netpbm(input) -> bool` front-door accessors. `peek_magic`
  identifies a stream from just the two-byte magic without parsing the
  rest of the header; `probe_is_netpbm` is the cheap `magic + whitespace`
  structural sniff used for format detection. Both live in the
  always-compiled header module so an `oxideav-core`-free consumer can
  sniff a buffer; the `registry`-gated container probe now delegates to
  `probe_is_netpbm` so the detection rule has a single home.
- Round 380: unified `Header::body_byte_len() -> Result<Option<usize>>`
  accessor plus the `Header::is_ascii_body()` predicate. The accessor
  hands back the closed-form on-disk body length for the binary PNM/PAM
  magics (`P4` row-padded bitmap, `P5`/`P6`/`P7` row-major integer
  samples) and the two Portable FloatMap magics
  (`width * height * channels * 4`), and `None` for the ASCII magics
  (`P1`/`P2`/`P3`) whose body length is not a closed form. The decoder's
  previously-duplicated private `binary_body_byte_len` /
  `pfm_body_byte_len` helpers now delegate to this single source of
  truth, so a stream walker can advance past a binary or float image
  through one public method.
- Round 380: `PbmPixelFormat` introspection API — `channels()`,
  `bits_per_channel()`, `bytes_per_pixel()` (returns `None` for the
  sub-byte `MonoBlack` 1-bit format), `is_float()`, `has_alpha()`,
  `is_color()`, and `is_bilevel()`. These let a caller reason about a
  decoded image's layout without enumerating the twelve format variants
  by hand. Companion `PbmImage` helpers `min_row_bytes()` (handles the
  `MonoBlack` `width.div_ceil(8)` packed-row case), `min_plane_len()`,
  and `validate()` (a crate-local consistency check that a
  programmatically-built image's single plane carries enough bytes for
  its declared dimensions before it reaches the encoder).

### Fixed

- Round 336: the framework `Decoder` trait impl (`PbmDecoder`, reachable
  through the codec registry / container path) now decodes **every**
  image in a multi-image packet, not just the first. The Netpbm/PAM/PFM
  family permits a file to concatenate a sequence of self-describing
  images (`pnm(5)` / `pam(5)` describe a file as carrying "one or more"
  images), and the standalone `decode_pbm_multi` has always walked them
  all — but `send_packet` routed through single-image `decode_pbm`, so a
  multi-image stream decoded through the framework silently lost every
  frame after the first. `send_packet` now decodes the whole packet via
  `decode_pbm_multi` and queues each image as a `VideoFrame`;
  `receive_frame` drains them front-to-back in stream order (a
  single-image file still yields exactly one frame, and the
  `NeedMore` -> `flush` -> `Eof` drain contract is unchanged). Closes the
  documented asymmetry whereby the standalone and framework decode
  surfaces disagreed on multi-image streams.

### Added

- Round 331: PFM-only multi-image stream walker `decode_pfm_multi(input)
  -> Vec<(PbmImage, PfmHeaderInfo)>`. This is the float counterpart to
  `decode_pbm_multi`: where the integer walker surfaces per-image metadata
  as the generic `Header` (with byte order + scale reachable only via
  `Header::pfm`), the new entry returns the dedicated `PfmHeaderInfo`
  (little-endianness, advisory scale factor, channel count) directly for
  every image — the same rich struct the single-image `decode_pfm` /
  `decode_pfm_consumed` entries return. Built on `decode_pfm_consumed`
  exactly as `decode_pbm_multi` is built on `decode_pbm_consumed`, closing
  the last asymmetry between the integer and float stream-walk surfaces.
  Each image is consumed exactly (three-line header plus the
  `width * height * channels * 4` raster per the Debevec PFM reference,
  `docs/image/netpbm/pfm-portable-floatmap.md` "Raster (sample) layout");
  ASCII whitespace between concatenated images is skipped, matching
  `decode_pbm_multi`. A non-PFM magic anywhere in the stream is rejected,
  since the entry's purpose is the PFM-specific `PfmHeaderInfo`.

- Round 326: encode-side Portable FloatMap scale-factor folding, the
  symmetric counterpart to round 305's read-side application. The Debevec
  PFM reference (`docs/image/netpbm/pfm-portable-floatmap.md`) describes
  the magnitude of the header's third line as "a scale factor … that an
  application may use to scale sample values"; round 305 added
  `apply_pfm_scale` (stored × scale ⇒ linear) and `decode_pfm_scaled`,
  but offered no way to *write* linear samples under a chosen factor. Two
  new entry points close that gap: `apply_inverse_pfm_scale(&mut PbmImage,
  scale)` divides every `GrayF32` / `RgbF32` sample by the factor (the
  exact inverse of `apply_pfm_scale`, with the same float-format/finite
  validation plus a non-zero guard and a `1.0` no-op fast path), and
  `encode_pfm_scaled(image, little_endian, scale)` treats the image
  samples as linear values `L`, stores `L / scale` on disk and records
  the factor in the header, so a reader that applies it — `decode_pfm_scaled`
  — reproduces `L` within `f32` precision. `encode_pfm_scaled` does not
  mutate its input (it folds the factor out of an owned copy) and is
  byte-identical to `encode_pfm` for a `scale` of `1.0`.

- Round 319: header-carrying stream-walk entry points
  `decode_pbm_header_consumed(input) -> (PbmImage, PbmPixelFormat,
  Header, usize)` and `decode_pbm_multi_with_headers(input) ->
  Vec<(PbmImage, PbmPixelFormat, Header)>`. These are the integer-format
  counterparts to the PFM-only `decode_pfm_consumed`: where the existing
  `decode_pbm_consumed` / `decode_pbm_multi` discard the parsed header
  once decoding finishes, the new entries hand the fully parsed `Header`
  back so a caller walking a concatenated stream can recover each image's
  `MAXVAL`, `DEPTH`, and PAM `TUPLTYPE` (and, for the `Pf` / `PF` magics,
  the byte order and scale via `Header::pfm`) without re-parsing the
  header bytes. The man pages (`pnm(5)` / `pam(5)`) describe a file as
  carrying "one or more" self-describing images; this closes the
  documented asymmetry whereby the integer `decode_pbm_consumed` dropped
  the metadata the PFM path already surfaced via `PfmHeaderInfo`.
  `decode_pbm_consumed` is now a thin wrapper that drops the header.

- Round 313: length-aware Portable FloatMap entry point
  `decode_pfm_consumed(input) -> (PbmImage, PfmHeaderInfo, usize)` — the
  PFM analogue of `decode_pbm_consumed`. The Debevec PFM reference
  (`docs/image/netpbm/pfm-portable-floatmap.md`, "Raster (sample)
  layout") fixes the total raster size at `xres * yres * channels * 4`
  bytes, so the on-disk length of a PFM image is exactly its header
  length plus that raster. The new entry returns that byte count
  alongside the decoded image, letting a caller walk a stream of
  concatenated PFM images while keeping the per-image byte order, scale
  and channel metadata in `PfmHeaderInfo` (which the integer-flavoured
  `decode_pbm_consumed` does not carry). `decode_pfm` is now a thin
  wrapper that drops the count.

- Round 305: opt-in Portable FloatMap scale-factor application. The
  Debevec PFM reference (`docs/image/netpbm/pfm-portable-floatmap.md`)
  describes the magnitude of the header's third line as "a scale factor
  … that an application may use to scale sample values"; the decoders
  preserve it as advisory metadata and never apply it automatically.
  Two new public entry points let a caller perform that documented
  multiply: `apply_pfm_scale(&mut PbmImage, scale)` multiplies every
  IEEE-754 float sample of a `GrayF32` / `RgbF32` image in place
  (rejecting non-float formats and non-finite factors, with a `1.0`
  no-op fast path), and `decode_pfm_scaled(input)` decodes a `Pf` / `PF`
  stream and folds the header's factor into the samples in one call
  while still reporting the original factor in `PfmHeaderInfo::scale`.
  Because the factor is folded in, re-encoding the scaled image with
  `encode_pfm(.., 1.0)` reproduces the same linear values.
- Round 299: a fifth cargo-fuzz target, `multi`, drives the multi-image
  stream walker (`decode_pbm_multi` / `decode_pbm_consumed`) on
  arbitrary bytes. The single-image `decode` target already covers the
  body decoders; `multi` covers the distinct byte-accounting layer on
  top of them — the loop that skips inter-image whitespace and advances
  `offset += consumed` across concatenated images, the per-image
  on-disk-length resolution (deterministic for binary/PFM magics, ASCII
  tokenizer cursor for P1/P2/P3), and the zero-consumed loop guard. The
  harness also asserts the load-bearing invariant that a successful
  decode never reports `consumed > input.len()`. 13.4M runs over a
  mixed corpus found no panics; the corpus grew from the 3.3k
  single-image seeds to ~6.8k entries, confirming new coverage.
- Round 292: multi-image (concatenated) stream decoding. The
  PNM/PAM/PFM family permits a single file to carry a sequence of
  self-describing images packed back-to-back; the decoder previously
  returned only the first and discarded the rest. New
  `decode_pbm_multi(input) -> Vec<(PbmImage, PbmPixelFormat)>` walks
  every image in stream order, and `decode_pbm_consumed(input) ->
  (PbmImage, PbmPixelFormat, usize)` returns the byte count the first
  image occupied so callers can locate the next one. Per-image lengths
  are exact: binary (`P4`/`P5`/`P6`/`P7`) and PFM (`Pf`/`PF`) bodies are
  computed from the dimensions, depth, and bits-per-sample; ASCII
  (`P1`/`P2`/`P3`) bodies report the tokenizer's consumed cursor (the
  offset of the byte after the final sample token), so a stream that
  mixes ASCII and binary images decodes exactly. Inter-image ASCII
  whitespace is skipped; a `#` between images is not a valid separator
  (the magic must be the first two bytes of each image) and surfaces a
  malformed-stream error rather than being silently swallowed. Trailing
  whitespace after the last image is accepted; trailing non-whitespace
  that does not begin a valid header is an error. `decode_pbm` is now a
  thin wrapper over `decode_pbm_consumed` that drops the byte count, so
  the single-image fast paths (P4 memcpy, P5/P6/P7 bytewise, PFM
  bottom-to-top flip) are unchanged. New `tests/multi_image_stream.rs`
  (12 cases) covers two binary images, mixed magics, ASCII-only,
  ASCII↔binary interleaving, PFM pairs, trailing whitespace, the
  comment-separator rejection, `decode_pbm` returning only the first
  image, exact consumed length, garbage-tail rejection, and empty
  input.
- Round 282: native 16-bit grayscale-with-alpha via a new crate-local
  `PbmPixelFormat::Ya16Le` variant (little-endian `Y, A` u16 pairs,
  4 bytes per pixel), closing the round-1 deferral. PAM
  `GRAYSCALE_ALPHA` at `MAXVAL` > 255 — and the depth-2 16-bit
  `Custom` / no-tupltype fallback — used to widen each (G, A) pixel
  into an 8-bit `Rgba` plane (G, G, G, A) through `scale_to_u8`,
  silently discarding the low byte of every sample. Decode now
  preserves full 16-bit precision and becomes eligible for the
  round-250 bytewise fast path (the wire layout is the plane layout
  after a per-row u16 BE→LE swap), instead of falling through to the
  per-sample widen-then-rescale loop. Encode side gains the symmetric
  `Ya16Le` → P7 `GRAYSCALE_ALPHA` `MAXVAL 65535` path (auto routing
  and the explicit `Pam7` selector), reusing the round-217
  `swap_bytes_u16_row` row helper, so the pairing round-trips
  losslessly. `Ya16Le` has no `oxideav_core::PixelFormat` counterpart
  yet, so — same shape as the two Portable FloatMap formats — the
  registry mapping returns `None` and the container demuxer advertises
  no pixel format for these streams; the format is reachable through
  the standalone API and the crate-local `PbmImage` model. Behavioural
  change: callers that relied on the lossy `Rgba` widening now receive
  `Ya16Le` planes. `BLACKANDWHITE_ALPHA` is unaffected (still expands
  to `Rgba`; its bit-valued first channel needs the gray-triplet
  expansion). Adds a fast-path decoder unit test, a non-natural-maxval
  (`MAXVAL 1000`) generic-path scaling test, an encoder wire-byte +
  selector-agreement test, a 16-bit swap-coverage entry in the
  bytewise legacy-agreement suite, and two integration round-trips
  (standard `GRAYSCALE_ALPHA` and a custom-tupltype depth-2 16-bit
  stream); the `encode_roundtrip` fuzz target and the bench
  `build_filled` matrices now enumerate the new variant.

### Fixed

- Round 275: the PFM (`Pf` / `PF`) header decoder now rejects a
  degenerate scale / endianness line — `±0.0` and `±inf` — in addition
  to the `NaN` it already rejected, closing a decode/encode asymmetry.
  Per the Debevec PFM reference the third header line's *sign* selects
  the raster byte order and its *magnitude* is an application-defined
  scale factor; zero is not a usable scale factor (and a positive
  zero's sign is not a reliable byte-order selector), and `±inf` is not
  a finite scale factor a conformant writer emits. The encoder already
  refused both (`!scale.is_finite() || scale == 0.0`), so `parse_scale`
  now accepts exactly the set the encoder can produce. Adds
  `pfm_rejects_zero_scale` and `pfm_rejects_infinite_scale` header unit
  tests covering `0`, `0.0`, `-0.0`, `inf`, and `-inf`. Purely a
  rejection-path tightening — every previously-decodable PFM stream
  still decodes unchanged.

### Added

- Round 266: typed `Magic::wire_bytes()` accessor and symmetric
  `Magic::is_binary()` / `Magic::is_pnm()` predicates, matching the
  existing `is_ascii()` / `is_pfm()` shape. `wire_bytes()` returns the
  canonical on-disk magic literal (`b"P1"` … `b"P7"`, `b"Pf"`, `b"PF"`)
  as a `&'static [u8]`, mirroring `Magic::from_bytes` in the opposite
  direction so an encoder no longer needs to keep a parallel digit /
  case table that drifts away from the typed `Magic` variants. The
  PNM encoder's `header_pnm` helper now takes a `Magic` argument and
  funnels the wire literal through `magic.wire_bytes()`; the PAM
  encoder's `header_pam` and the PFM encoder both route their fixed
  magic write through the same accessor. The two new predicates form
  exact partitions with their counterparts (`is_ascii() ↔ is_binary()`
  and `is_pfm() ↔ is_pnm()`), pinned by partition-symmetry tests so a
  future variant added without updating one side fails here rather
  than at a call site. Adds two round-trip tests
  (`magic_wire_bytes_round_trips_through_from_bytes`,
  `magic_wire_bytes_case_sensitivity_for_pfm`) that assert
  `Magic::from_bytes(m.wire_bytes()) == Some(m)` for every variant and
  pin the PFM `Pf` vs `PF` case-sensitivity. No behavioural change on
  the wire — every encoder still emits the same bytes, the typed
  primitive only replaces the open-coded byte literals.

### Changed

- Round 253: P7 `RGB_ALPHA` 8-bit encode from a `Bgra` source plane
  rewritten as a per-row channel shuffle through a dedicated
  `binary::bgra_to_rgba_row` helper. The P7 `RGB_ALPHA` wire format is
  row-major R/G/B/A bytes per pixel, so a `Bgra` plane needs only a
  per-pixel swap of the first and third channel (B ↔ R, with G and A
  passing through) on the way out. The pre-r253 path pushed four bytes
  per pixel onto the output `Vec` one at a time (`out.push(px[2]);
  out.push(px[1]); out.push(px[0]); out.push(px[3])`), forcing a
  scalar pixel loop while every other 8-bit binary encode path
  (P5 / P6 / P7 RGB / P7 RGBA / P7 GRAYSCALE_ALPHA) already ran
  `extend_from_slice` over a contiguous row. The new helper walks
  `chunks_exact(4)` zipped with `chunks_exact_mut(4)` over a
  pre-resized `&mut [u8]` destination, letting LLVM lower the inner
  four-byte permutation to a vector lane shuffle (`TBL.16B` on
  aarch64; `pshufb` / `vpshufb` on x86) without any hand-rolled
  intrinsics. Mirrors the round-217 `swap_bytes_u16_row` and round-229
  `copy_p4_row_msb` refactors. Apple-silicon at 320×240: encode
  `Bgra` 157 µs → ~7.1 µs (≈ 22× faster, ~40 GiB/s up from
  ~1.8 GiB/s). The header still declares `TUPLTYPE RGB_ALPHA` —
  Netpbm has no `BGR_ALPHA` on the wire — so on-disk files round-trip
  through `Rgba` on decode. Adds three helper-level unit tests
  (positional swap kernel, self-inverse property, byte-for-byte
  agreement with the per-pixel `out.push` reference path over a
  deterministic 32-pixel input covering every (pixel mod 8)
  alignment case) plus three encoder-level regressions
  (`encode_p7_bgra_swaps_to_rgb_alpha_body` for the wire-byte
  contract, `encode_p7_bgra_matches_canonical_rgba_after_swap` for
  byte-for-byte agreement with a pre-swapped `Rgba` plane, and
  `encode_p7_bgra_strided_plane_matches_unstrided` for the
  stride-tolerance contract). A dedicated `encode_p7_bgra_320x240`
  criterion bench joins the existing P7 `RGB_ALPHA` 8-bit and 16-bit
  benches so future SIMD passes can A/B-compare against this
  baseline.

- Round 250: Binary `P5` / `P6` / `P7` decode now dispatches a per-row
  byte-stream fast path when the wire sample layout is byte-for-byte
  identical to the destination plane (after at most a row-level u16
  LE↔BE swap). Eligible cases — `P5` 8-bit (`Gray8`), `P6` 8-bit
  (`Rgb24`), `P7` `GRAYSCALE` / `GRAYSCALE_ALPHA` / `RGB` / `RGB_ALPHA`
  at maxval 255 (`Gray8` / `Ya8` / `Rgb24` / `Rgba`); plus their 16-bit
  siblings at maxval 65535 (`Gray16Le`, `Rgb48Le`, `Rgba64Le`) — used
  to widen each wire byte into a `Vec<u16>` (`decode_binary`) and then
  run a per-sample `scale_to_*` / `to_le_bytes` loop in
  `samples_to_plane` even though both transforms collapse to identity
  (8-bit) or a single byte swap (16-bit). The new
  `try_decode_binary_bytewise` helper in `src/decoder.rs` runs upfront
  body-length validation (so a multi-billion-dimension header cannot
  OOM the destination allocation), then either does a single
  `data.copy_from_slice(&body[..total])` (8-bit) or walks rows through
  the existing round-217 `swap_bytes_u16_row` helper (16-bit) straight
  into the destination plane. PAM combinations involving channel
  re-arrangement (`BLACKANDWHITE` bit-pack, `BLACKANDWHITE_ALPHA`
  G→RGBA expansion, 16-bit `GRAYSCALE_ALPHA` widened to RGBA because
  the catalogue has no `Ya16`) and any non-natural maxval still fall
  through to the generic widen-then-rescale path unchanged. Mirrors
  the round-229 / round-248 P4 encode and decode memcpy rewrites and
  the round-217 16-bit encode-side row-helper refactor.
  Apple-silicon numbers:
  - decode `P5` 8-bit 640×480 ~6.1 µs (~48 GiB/s; was ~1.7 GiB/s
    headline → ≈28× faster)
  - decode `P5` 16-bit 640×480 ~11.6 µs (~45 GiB/s)
  - decode `P6` 8-bit 640×480 ~16.5 µs (~49 GiB/s; was ~1.7 GiB/s
    headline → ≈29× faster)
  - decode `P6` 16-bit 320×240 ~9.3 µs (~47 GiB/s)
  - decode `P7` `RGB_ALPHA` 8-bit 320×240 ~6.1 µs (~48 GiB/s)
  - decode `P7` `RGB_ALPHA` 16-bit 320×240 ~11.4 µs (~50 GiB/s; was
    ~6.9 GiB/s headline → ≈7.3× faster)
  Adds ten decoder-level unit tests covering the 8-bit
  identity-memcpy case for P5 / P6 / P7 (`RGB_ALPHA` and
  `GRAYSCALE_ALPHA`), the 16-bit row-swap case for P5 / P6 / P7
  `RGB_ALPHA`, the fall-through cases (non-natural maxval, 16-bit
  `GRAYSCALE_ALPHA` channel widen, `BLACKANDWHITE_ALPHA`), and the
  truncated-body and overflow-dimension rejection paths.

- Round 248: P4 (binary PBM) decode → `MonoBlack` rewritten as a per-row
  memcpy. The Netpbm wire format for P4 (1 bit per pixel, MSB-first
  packed, rows padded to a byte boundary, `1 = black` per `pbm(5)`) is
  byte-for-byte identical to the crate's `MonoBlack` plane convention,
  so the body is a straight per-row `copy_from_slice` with at most one
  trailing-bit mask on the last byte of each row when `w % 8 != 0`. The
  pre-r248 decode path ran two scalar bit loops — `decode_binary`
  allocated a `Vec<u16>` sized at `width * height` and walked each bit
  of the body into a one-per-pixel `u16` sample, then
  `samples_to_plane`'s `MonoBlack` arm walked every pixel again
  (`s.samples[y * w + x] != 0 → data[y * stride + x / 8] |= 1 << (7 -
  (x % 8))`) re-packing the bits into the destination plane. Both loops
  plus the `Vec<u16>` intermediate are gone for the P4 case; a
  dedicated `decode_p4_monoblack` fast path in `src/decoder.rs`
  dispatches inside `decode_pbm` right alongside the existing PFM
  dispatch and funnels through the round-229 `copy_p4_row_msb` row
  helper (the same kernel the P4 *encoder* uses, now driving both
  directions). Apple-silicon numbers at 640×480:
  - decode `P4` 1.077 ms → ~2.07 µs (≈ 520× faster, ~17.3 GiB/s up from
    ~34 MiB/s).
  P1 (ASCII bitmap) and P7 `BLACKANDWHITE` (which inverts the bit sense
  per `pam(5)` `TUPLE TYPE`) keep going through the generic
  `decode_binary` / `samples_to_plane` path; the fast path triggers
  only when the magic is `P4BinaryBitmap`. Adds five decoder-level
  unit tests covering byte-aligned widths (pure memcpy),
  unaligned-width trailing-pad masking, full-suite agreement with the
  pre-r248 generic re-pack for every `width % 8` case 1..=129 across
  multi-row inputs, the body-truncation rejection (mirrors the P4
  `binary_huge_dimension_does_not_oom` regression on the generic path),
  and an upfront OOM rejection on a multi-billion-height header.
  `decode_binary` itself is unchanged — it remains the path for P5 /
  P6 / P7 — so the round 171 OOM hardening + the round 210 / 217 /
  222 16-bit row-level helpers continue to apply unmodified. The
  existing four `MonoBlack` round-trip and PBM regression tests
  (including the round 229 `encode_p4` symmetry tests) continue to
  pass unchanged.

### Added

- Round 236: typed comment-iteration accessor
  `iter_pnm_header_comments(input: &[u8]) -> PnmHeaderComments<'_>`
  on the header surface. The man pages (`pbm(5)` / `pgm(5)` / `ppm(5)`
  / `pnm(5)` / `pam(5)`) permit `# … LF` comment lines anywhere in
  the PNM/PAM header, and the decoder already tolerates them silently
  — this accessor surfaces them as a non-allocating `Iterator<Item =
  &[u8]>` so a caller (image-tool round-trip, container-to-container
  metadata forwarding, "Created by …" provenance preservation) can
  read them without re-walking the header bytes. The iterator stops at
  the start of the pixel data (so a `#` byte that occurs as a valid
  P5 / P6 / P7 sample is never misread as a comment) and yields each
  comment body trimmed of surrounding ASCII whitespace. Portable
  FloatMap inputs (`Pf` / `PF`) yield zero items by spec — the
  Debevec reference forbids comments in the three-line PFM header.
  Unrecognised magics also yield zero items rather than erroring, so
  callers can treat the accessor as best-effort. New public types:
  `PnmHeaderComments<'_>` (the iterator) and `iter_pnm_header_comments`
  (the constructor); both are re-exported from the crate root. Adds
  six header-level unit tests covering single-comment P4 headers,
  multi-comment + inline-tail P3 headers, PAM-block-interleaved
  comments under P7, the PFM forbidden-comment + valid-no-comment
  pair, the unrecognised-magic empty path, and the
  pixel-data-with-`#`-byte boundary stop for binary P5 — confirming
  the iterator does not bleed past `data_offset` into pixel bytes.

### Changed

- Round 229: P4 (binary PBM) encode bit packer rewritten as a per-row
  memcpy. The crate's `MonoBlack` plane convention (`1 = black`,
  MSB-first packed, row stride `w.div_ceil(8)`) is byte-for-byte
  identical to the P4 wire format, so the body is a straight copy with
  a single trailing-bit mask on the last byte of each row when
  `w % 8 != 0`. The pre-r229 path had two scalar bit loops — an
  unpack-to-bytes pass over the input plane followed by a re-pack pass
  through `encode_p4_body`'s per-bit `row[x / 8] |= 1 << (7 - (x % 8))`
  OR — plus a `w * h`-byte intermediate `Vec<u8>` allocation. Both
  loops and the intermediate allocation are gone; the per-row work is
  now `copy_from_slice` + at most one `&= mask`. New row-level helper
  `binary::copy_p4_row_msb(&[u8], &mut [u8], width)` encapsulates the
  copy + trailing-pad mask. Apple-silicon numbers against the
  round-222 baseline:
  - encode `P4` 640×480 1.02 ms → 1.72 µs (≈ 590× faster,
    ~20.7 GiB/s up from ~36 MiB/s).
  Adds three new helper-level unit tests (byte-aligned width =
  pure memcpy, unaligned width = trailing-pad mask, full-suite
  agreement with the legacy `encode_p4_body` path for every
  `width % 8` case 1..=33) plus three encoder-level regressions
  asserting the byte-aligned, unaligned-padded, and strided-plane
  inputs all produce the same on-disk bytes the previous loop did.
  `encode_p4_body` stays public for callers that hold an unpacked
  bit plane (one byte per pixel); only `encode_p4` (the
  `MonoBlack`-plane fast path) bypasses it. The four `MonoBlack`
  round-trip and PBM regression tests continue to pass unchanged.

- Round 222: PAM `GRAYSCALE` 16-bit encode (`encode_p7_gray16`) now
  shares the round-217 `swap_bytes_u16_row` row-level helper instead
  of the per-sample `out.push(chunk[1]); out.push(chunk[0])` loop the
  path retained when its P5 / P6 / P7 RGB / RGBA siblings moved to the
  helper. The path is only reachable via the explicit `Pam7` encode
  selector with `Gray16Le` (the auto routing for `Gray16Le` goes to
  P5), so it was the lone 16-bit encode hot path still on the scalar
  pattern. Added a dedicated `encode_p7_gray16_320x240` criterion
  bench and a regression unit test asserting byte-equivalence against
  the canonical P5 16-bit body.
- Round 217: 16-bit encode LE→BE row swap factored through a dedicated
  `swap_bytes_u16_row(&[u8], &mut [u8])` helper in `binary.rs`,
  mirroring the round-205 PFM 32-bit helper's shape. The encode hot
  paths for `Gray16Le` / `Rgb48Le` / `Rgba64Le` planes hold an LE byte
  plane directly and need to write BE bytes without ever materialising
  a `Vec<u16>`, so they could not reuse round 210's
  `write_be16_row(&[u16], &mut [u8])` (which assumes `&[u16]` input).
  Pre-r217 the four encode paths (`encode_p5_gray16`,
  `encode_p6_rgb16`, `encode_p7_rgb16`, `encode_p7_rgba16`) ran
  `for chunk in row.chunks_exact(2) { out.push(chunk[1]);
  out.push(chunk[0]); }` — the per-sample `Vec::push` calls
  forced a scalar loop. The new helper walks `chunks_exact(2)`
  zipped with `chunks_exact_mut(2)` over a pre-resized destination,
  letting LLVM lower the swap to a vector lane (`REV16.16B` on
  aarch64; `pshufb` / `vpshufb` on x86). Apple-silicon numbers against
  the round-210 baseline:
  - encode `P5` 16-bit 640×480 208.5 µs → ~11.8 µs (≈18× faster,
    ~48 GiB/s).
  - encode `P6` 16-bit 320×240 154.6 µs → ~8.6 µs (≈18× faster,
    ~50 GiB/s).
  - encode `P7` `RGBA64` 320×240 207.4 µs → ~11.7 µs (≈18× faster,
    ~49 GiB/s).
  (`encode_p7_rgb16` shares the same kernel and gains the same
  speedup; it has no dedicated bench but is exercised by the P7 RGB
  16-bit roundtrip suite.) Adds three unit tests covering
  `swap_bytes_u16_row` (the swap kernel, a self-inverse property, and
  byte-for-byte agreement with the scalar
  `u16::from_le_bytes(…).to_be_bytes()` reference path). The existing
  P5 / P6 / P7 16-bit roundtrip suites already exercise the row layout
  end-to-end (`encode_p5_gray16_swaps_to_be`,
  `explicit_format_pam7_rgb16_be_swap`, etc.).

- Round 210: P5 / P6 / P7 16-bit binary body hot paths factored through
  row-level helpers (`read_be16_row` / `write_be16_row`), mirroring
  the shape of the round-205 PFM 32-bit helper. The decode loop now
  walks `chunks_exact(2)` zipped with `out.iter_mut()` and the encode
  loop writes into a pre-sized `vec![0u8; samples.len() * 2]` via
  `chunks_exact_mut(2)` instead of `Vec::extend_from_slice`. The inner
  load / `from_be_bytes` / store sequence lowers to a vectorised
  byte-swap lane (`REV16.16B` on aarch64, `pshufb` / `vpshufb` on x86)
  without any hand-rolled intrinsics. Measured on apple-silicon
  against the round-205 baseline:
  - encode `P5` 16-bit 640×480 217.7 µs → 208.5 µs (≈ -4 %).
  - encode `P6` 16-bit 320×240 157.8 µs → 154.6 µs (≈ -2 %).
  - encode `P7` `RGBA64` 320×240 204.1 µs → 207.4 µs (within noise).
  Decode 16-bit paths reuse the same `read_be16_row` helper and stay
  flat (~213 µs P5 / ~93 µs P6 / ~80 µs P7 at the same sizes). The
  win is largest on the encode side because the original
  `Vec::extend_from_slice` path inhibited the SIMD lowering; the
  pre-sized destination unlocks it. Adds three unit tests covering
  `read_be16_row`, `write_be16_row`, and their round-trip
  self-inverse property; the existing P5/P6/P7 round-trip suites
  already exercise the row layout end-to-end.

- Round 205: Portable FloatMap big-endian byte-swap hot path. The per-sample
  4-byte swap that round 199's PFM benches flagged as the obvious SIMD
  target (encode `Pf` BE ~1.86 GiB/s vs LE ~42 GiB/s, `PF` BE ~1.86 GiB/s
  vs LE ~45 GiB/s) is now routed through a row-level `swap_bytes_u32_row`
  helper. The inner loop walks `chunks_exact(4)` over a pre-resized
  `&mut [u8]` destination instead of pushing individual bytes onto a
  `Vec`, so the compiler can lower it to a vector `swap_bytes` lane
  (`REV32.16B` on aarch64, `pshufb` / `vpshufb` on x86) without any
  hand-rolled intrinsics. Same helper is shared by the decode BE path
  for symmetry. Measured on apple-silicon at 256×256:
  - encode `Pf` BE 1.86 GiB/s → ~27.8 GiB/s (≈15× faster).
  - encode `PF` BE 1.83 GiB/s → ~28.9 GiB/s (≈15.8× faster).
  - decode `Pf` BE 30.5 GiB/s → ~31.2 GiB/s.
  - decode `PF` BE 24.6 GiB/s → ~28.3 GiB/s (≈+15 %).
  LE paths (no swap) are unchanged. Adds two unit tests on the helper
  covering the swap kernel and self-inverse property; the existing PFM
  round-trip suite already exercises the row layout end-to-end.

### Added

- Round 199: Portable FloatMap coverage for the fuzz + bench
  matrices. A dedicated `pfm` cargo-fuzz target drives `decode_pfm`
  directly so the daily 30-minute fuzz budget exercises the strict
  three-line header (no comments, no CRLF, single-LF terminator,
  sign-of-scale endianness selector), the raster-size overflow guards,
  the body-truncation check, and the big-endian byte-swap kernel —
  none of which is reachable through the existing `decode` / `header`
  harnesses (PFM is disjoint from the PNM/PAM tokenizer). Twelve new
  Criterion benches (four each across `benches/{decode,encode,
  roundtrip}.rs`) cover `Pf` / `PF` × LE / BE at 256×256 with
  finite-valued synthetic float input (no NaN / inf), giving a stable
  baseline for a future SIMD byte-swap pass against the current
  per-sample loop. Indicative apple-silicon numbers at 256×256:
  decode `Pf` LE ~32 GiB/s, `Pf` BE ~30 GiB/s, `PF` LE ~27 GiB/s,
  `PF` BE ~21 GiB/s; encode `Pf` / `PF` LE ~42-45 GiB/s vs BE
  ~1.86 GiB/s (the BE encode is the clear bottleneck, dominated by
  the scalar 4-byte swap).

## [0.0.4](https://github.com/OxideAV/oxideav-pbm/compare/v0.0.3...v0.0.4) - 2026-05-29

### Other

- ASCII (P1/P2/P3) hot-path: direct digit writers + u32 accumulator
- Portable FloatMap (Pf/PF) decode + encode
- accept user-defined PAM TUPLTYPE names verbatim
- criterion harness for decode / encode / roundtrip hot paths
- cargo-fuzz harness + pre-allocation OOM hardening
- explicit ASCII-vs-binary format selector + parser hardening

### Changed

- Round 189: ASCII (P1 / P2 / P3) encoder and decoder hot paths
  rewritten to remove per-sample heap allocations and `str::parse`
  trips through UTF-8. `encode_ascii_body` now appends digits to the
  output buffer through stack scratch instead of `s.to_string()`; two
  new internal entry points (`encode_ascii_body_u8`,
  `encode_ascii_body_bits`) skip the temporary `Vec<u16>` widen for the
  common P2 `Gray8` / P3 `Rgb24` / P1 `MonoBlack` cases (samples are
  already u8 in the source plane). `next_uint` accumulates digits
  directly into a `u32` with `checked_mul`/`checked_add` overflow guards
  (still rejects malformed input with `InvalidData`). Measured against
  the r176 Criterion baseline on apple-silicon, 320×240 figures:
  - encode P1 7.3 MiB/s → ~139 MiB/s (≈19× faster).
  - encode P2 59.6 MiB/s → ~322 MiB/s (≈5.4× faster).
  - encode P3 58.4 MiB/s → ~295 MiB/s (≈5.1× faster).
  - decode P2 110.7 MiB/s → ~140 MiB/s (≈1.3× faster).
  - decode P3 118.8 MiB/s → ~168 MiB/s (≈1.4× faster).
  Binary paths (P4–P7, PFM) are untouched. Adds four targeted unit
  tests covering the new `write_u8_dec` / `write_u16_dec` digit-width
  branches and the overflow-rejection path on `next_uint`.

### Added

- Round 185: Portable FloatMap (`Pf` / `PF`) decode + encode — the
  floating-point member of the family, storing raw IEEE-754 binary32
  samples (1 channel for `Pf` grayscale, 3 interleaved R/G/B for `PF`
  colour). Reference: `docs/image/netpbm/pfm-portable-floatmap.md`
  (Debevec PFM reference). New `PbmPixelFormat::GrayF32` (4 B/px) and
  `PbmPixelFormat::RgbF32` (12 B/px) variants store float samples
  little-endian in memory. The PFM header is parsed by a dedicated strict
  reader: exactly three LF-terminated lines (magic, `width height`,
  scale) with **no comments** and **no CRLF** — embedded `#`, carriage
  returns, and missing LF terminators are rejected. The scale line's sign
  selects byte order (negative ⇒ little-endian, positive ⇒ big-endian)
  and its absolute value is preserved as an advisory scale factor
  (reported, not applied to the pixels). On-disk rows are bottom-to-top;
  the codec flips them to a conventional top-to-bottom in-memory plane
  and normalises big-endian samples to the little-endian in-memory
  contract. New public API: `decode_pfm` / `encode_pfm` /
  `encode_pfm_plane` plus the `PfmHeaderInfo` (byte order + scale +
  channels) and `header::PfmInfo` types; the unified `decode_pbm` /
  `encode_pbm` entry points route `Pf` / `PF` automatically (encoding
  defaults to little-endian, unit scale), and `PbmEncodeFormat::Pfm`
  pins the float form explicitly. The container probe/extension layer
  recognises the `Pf` / `PF` magics and the `.pfm` extension; because the
  two float formats have no `oxideav_core::PixelFormat` counterpart,
  `pbm_to_pixel_format` now returns `Option<PixelFormat>` (`None` for the
  float maps) and the demuxer advertises no pixel format for PFM streams
  (the decoder is self-describing from the byte stream). Adds header-level
  unit tests (PFM big/little-endian parse, CRLF rejection, comment
  rejection, NaN-scale rejection, zero-dimension rejection), body-level
  unit tests in `src/pfm.rs` (gray/RGB round-trips at both byte orders,
  non-unit scale, bottom-to-top flip, big-endian disk-byte swap,
  truncation/format/scale rejection), and `tests/pfm_roundtrip.rs`
  integration coverage through the public API. The standalone
  (`--no-default-features`) build compiles unchanged.

- Round 183: user-defined `TUPLTYPE` support. The PAM spec (pam(5))
  explicitly permits arbitrary tuple-type names beyond the six standard
  ones (`BLACKANDWHITE` / `GRAYSCALE` / `RGB` / `BLACKANDWHITE_ALPHA` /
  `GRAYSCALE_ALPHA` / `RGB_ALPHA`) — producers in HDR / depth-map /
  normal-map / scientific-imaging pipelines routinely emit names like
  `DEPTH_MAP`, `RGBE`, `NORMAL_MAP`, `OPACITY`, and arbitrary
  multi-channel volumes. The header parser previously rejected every
  such file with `Unsupported`; it now round-trips the name verbatim
  through a new `Tupltype::Custom(String)` variant and routes the
  channels through the existing depth-based fallback layout (the same
  table used when `TUPLTYPE` is omitted entirely). Standard names
  still pin their channel layout, and the consistency check
  (`TUPLTYPE RGB` with `DEPTH 4` etc.) is preserved for them. Empty
  `TUPLTYPE` values are rejected with `InvalidData` instead of being
  silently coerced into `Custom("")`. Drops `Copy` from `Tupltype`
  (the `Custom` arm holds an owned `String`); the type stays `Clone +
  PartialEq + Eq` and `Tupltype::name()` / `Tupltype::channels()` now
  take `&self`. Adds five header-level unit tests
  (`accepts_user_defined_tupltype`,
  `custom_tupltype_with_any_depth_in_range`,
  `rejects_empty_tupltype_value`,
  `standard_tupltype_channel_check_still_applies`) plus five
  integration tests in `tests/encode_roundtrip.rs` exercising the full
  `decode_pbm` pipeline at depths 1 / 3 / 4 at both 8-bit and 16-bit,
  including the depth-outside-range rejection. Closes the round-1
  deferral listed in the README.

- Round 176 (depth-mode benchmarks): three Criterion bench binaries
  under `benches/{decode,encode,roundtrip}.rs` covering every binary
  magic (P4/P5/P6/P7) at 8 and 16-bit plus the three ASCII magics
  (P1/P2/P3). Inputs are synthesised in-bench from a deterministic
  xorshift seed (no committed fixtures) and pushed through the public
  `encode_pbm` / `encode_pbm_ascii` / `encode_pbm_with_format` /
  `decode_pbm` API. Establishes the r176 throughput baseline so future
  optimisation rounds (SIMD byte-swap for 16-bit P5/P6, lookup-table
  ASCII writer for P2/P3, branch-free P4 bit packer) can A/B-compare.
  Run with `cargo bench -p oxideav-pbm --bench <name>`. `criterion =
  "0.5"` pinned to the same line as the other OxideAV crates with
  benches (png / flac / tiff / cinepak / tta / magicyuv / h264 /
  pixfmt). Standalone (`--no-default-features`) build still compiles
  unchanged — benches are dev-only and the `dev-dependencies` block
  carries no `oxideav-core` dependency.

- `fuzz/` cargo-fuzz harness with three libfuzzer targets covering the
  parser surface end-to-end (`decode`), the header-only state machine
  (`header`), and the encoder × every `PbmEncodeFormat` pair
  (`encode_roundtrip`). Seed corpus committed: 15 hand-curated
  `decode/`, 13 `header/`, and 6 `encode_roundtrip/` seeds covering
  every magic, both 8-bit and 16-bit depths, comment placement, CRLF
  line endings, PAM BLACKANDWHITE inversion, and PAM unknown-key
  tolerance. Local panic-freedom verified across 9.3M decode + 6.8M
  header + 0.4M encoder runs (>=30 s each) with no crashes after the
  OOM fix below. Daily CI workflow at `.github/workflows/fuzz.yml`
  (06:47 UTC, 30 min total budget split across the three targets) via
  the shared `OxideAV/.github` reusable `crate-fuzz.yml` workflow.

### Fixed

- Pre-allocation OOM in `decode_ascii` / `decode_binary`: a header
  claiming a multi-billion `width * height` (e.g.
  `P2\n2 200888808\n50\n…`) triggered an unchecked `Vec::with_capacity`
  / `vec![0u16; …]` and OOMed the process. Both decoders now compute
  the required body length first and reject the input upfront with
  `InvalidData` when the claimed dimensions exceed what the body could
  possibly contain. `samples_to_plane` adds a matching defence-in-depth
  `stride * height` overflow check before allocating the output plane.
  Regression tests committed in `src/ascii.rs` /
  `src/binary.rs` (`ascii_huge_dimension_does_not_oom`,
  `binary_huge_dimension_does_not_oom`); the original libFuzzer artifact
  is preserved as `fuzz/corpus/decode/regression_oom_huge_height.bin`.

### Added

- `encode_pbm_with_format(&PbmImage, PbmEncodeFormat) -> Result<Vec<u8>>`
  public API: callers can now pin the on-disk magic explicitly instead
  of relying on the auto-selected closest-match. The `PbmEncodeFormat`
  enum has one variant per Netpbm magic (`Pnm1` / `Pnm2` / `Pnm3` /
  `Pnm4` / `Pnm5` / `Pnm6` / `Pam7`) plus `AutoBinary` / `AutoAscii`
  convenience modes that match the existing `encode_pbm` /
  `encode_pbm_ascii` behaviour.
- P7 PAM encoder now handles `GRAYSCALE` and `RGB` tuple types (depths
  1 / 3) — previously the P7 encoder only emitted the alpha-bearing
  tuple types (`GRAYSCALE_ALPHA`, `RGB_ALPHA`) because the auto-format
  selector always preferred P5 / P6 for non-alpha pixel formats. The
  new `PbmEncodeFormat::Pam7` selector exercises the new path.

### Fixed

- Lenient parser hardening: added regression tests for MAXVAL=1 on
  ASCII PGM (`P2`) and binary PGM (`P5`) — the spec permits a
  degenerate "PBM-as-PGM" form, which the existing decode path scales
  correctly to `Gray8` (0 / 0xFF) but had no test coverage.
- Regression tests for header tolerances: every ASCII whitespace
  category (space / tab / CR / LF / VT / FF) accepted between samples,
  comments interleaved at every legal position in ASCII P2 bodies,
  blank + comment lines anywhere in the PAM header, CRLF line endings
  in PAM, and unknown PAM header keys silently ignored per the
  "implementations should ignore unknown keys" man-page guidance.
- `Tupltype::channels()` simplified: the awkward nested `match` arm
  that grouped `Rgb` with the 2-channel alpha types and then
  disambiguated inside has been flattened. No behaviour change.

## [0.0.3](https://github.com/OxideAV/oxideav-pbm/compare/v0.0.2...v0.0.3) - 2026-05-06

### Other

- drop stale REGISTRARS / with_all_features intra-doc links
- drop dead `linkme` dep
- re-export __oxideav_entry from registry sub-module
- auto-register via oxideav_core::register! macro (linkme distributed slice)
- unify entry point on register(&mut RuntimeContext) ([#502](https://github.com/OxideAV/oxideav-pbm/pull/502))

## [0.0.2](https://github.com/OxideAV/oxideav-pbm/compare/v0.0.1...v0.0.2) - 2026-05-04

### Fixed

- *(clippy)* replace needless_range_loop + useless_vec

### Other

- Standalone-friendly retrofit: gate oxideav-core behind `registry`

### Changed

- Standalone-friendly retrofit (#360): `oxideav-core` is now an
  optional dep behind a default-on `registry` cargo feature.
  Image-library consumers can depend on `oxideav-pbm` with
  `default-features = false` to get a framework-free build that
  exposes the standalone `decode_pbm` / `encode_pbm` /
  `encode_pbm_ascii` API plus crate-local `PbmImage` /
  `PbmPixelFormat` / `PbmError` types. The `Decoder` / `Encoder`
  trait surface and the container registration stay behind the
  `registry` feature.
- `encode_pbm` / `encode_pbm_ascii` signature simplified to take a
  `&PbmImage` (carrying width, height, pixel format inline). New
  `encode_pbm_plane` / `encode_pbm_ascii_plane` helpers expose the
  underlying plane-based API.

### Added

- Initial release: pure-Rust Netpbm codec + container covering all
  eight magic numbers (P1-P7).
- Decode: P1/P4 (1-bit `MonoBlack`), P2/P5 (`Gray8` / `Gray16Le`),
  P3/P6 (`Rgb24` / `Rgb48Le`), P7 PAM with the six standard
  `TUPLTYPE`s (`BLACKANDWHITE`, `GRAYSCALE`, `RGB`,
  `BLACKANDWHITE_ALPHA`, `GRAYSCALE_ALPHA`, `RGB_ALPHA`) at any
  `MAXVAL` 1..=65535.
- Encode: chooses the closest binary form (P4/P5/P6/P7) for the
  input `PixelFormat`. Plain ASCII output (P1/P2/P3) available via
  the dedicated entry point.
- Tolerates comments (`# … LF`) in headers and in P1/P2/P3 bodies.
- Container + codec registration matching every other image sibling.
