# brange

Zero-download APK / ZIP / AXML inspector written in [Blood](https://blood-lang.org)
(v0.0.28+), porting the workflow of `tools/range_apk.py` v2: inspect an APK's
entry list and `AndroidManifest.xml` summary by fetching only the ZIP tail,
central directory, and the manifest entry — never the whole file.

Status: **M1 done, M2/M3 not started** (stop-and-report gate after M1).

## M1 — pure zero-capability core (`src/`)

- `src/zip.blood` — EOCD + ZIP64 locator/record + central-directory parser
  over byte slices + logical file size; local-header payload range;
  stored/raw-deflate decompression via `std.compress` with a hard output cap
  and exact uncompressed-size check. `NeedRange` error carries the exact
  byte range a transport must fetch when the ZIP64 record is outside the tail.
- `src/axml.blood` — binary `AndroidManifest.xml` parser: header, UTF-8 and
  UTF-16 string pools, resource-ID map, namespace/element chunks, typed
  attributes. Summary: package, versionCode, versionName, min/target SDK,
  debuggable, allowBackup, usesCleartextTraffic, permissions, and exported
  activities/services/receivers/providers (explicit `exported`, else
  intent-filter presence, else provider targetSdk<17 default).
- `src/glob.blood` — exact-or-glob name matching (`*`, `?`, `[...]`):
  a pattern without metacharacters matches only the identical name,
  never a substring.
- `src/brange_tests.blood` — synthetic ZIP/ZIP64/AXML (UTF-8 + UTF-16 pools)
  tests plus `std.Tape` property tests feeding truncated/corrupted/random
  buffers to every parser: failures are `Error` values, never panics.

No `Fs`/`Net` capability appears in any M1 signature; zero `unsafe`,
zero dependencies outside Blood stdlib.

## Planned

- M2 — `ByteRangeSource` service (`LocalFileSource`, `HttpRangeSource` via
  `pkg/http` Range fetches with exact bytes-fetched accounting) + CLI
  (`list` / `manifest` / `extract`, exact-or-glob, `--json`).
- M3 — parity vs `range_apk.py`/aapt2 on local + HTTPS APKs, bytes-fetched %
  and wall time; `--target wasm32` core + single-file HTML demo (`File.slice()`,
  zero upload).

## Develop

```sh
export PATH="$HOME/.blood/bin:$PATH"   # blood 0.0.28+
blood check
blood test
blood lint
```

MIT licensed.
