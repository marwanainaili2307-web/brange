# brange

Zero-download APK / ZIP / AXML inspector written in [Blood](https://blood-lang.org)
(v0.0.28+), porting the workflow of `tools/range_apk.py` v2: inspect an APK's
entry list and `AndroidManifest.xml` summary by fetching only the ZIP tail,
central directory, and the manifest entry — never the whole file.

Status: **M1 + M2 done, M3 not started** (stop-and-report gate after M2).
GitHub repo not created/pushed yet.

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

## M2 — transport + CLI (`cli/`, workspace split)

- `core/` is `brange_core` with `caps: []` compiler-enforced; `cli/` is
  `brange`, depending on `brange_core` + `pkg/http` + `pkg/tls`
  (grants declared in `workspace.blood`, deps pinned in `package.lock`).
  CRC32 is verified on every entry decompress (mismatch fails).
- `ByteRangeSource` service (`size`, `read_range`, `stats`):
  `LocalFile` via `std.sys.Fs` seek/read; `HttpRange` via `pkg/http` with
  HEAD size probe, `Range: bytes=0-0` fallback on HEAD 405/403/no-length,
  manual 301/302/303/307/308 redirect following (max 5, Range re-sent),
  strict 206 enforcement — a 200 range-ignored response on a >2 MiB file
  aborts, and the response-body cap stops any silent whole-APK download.
  ZIP64 `NeedRange` fetches exactly the 56-byte record; a max-size EOCD
  comment triggers one wider tail fetch.
- CLI via `@derive(cli.Command)`: `list <file|url> [--glob P] [--json]`,
  `manifest <file|url> [--json]`, `extract <file|url> <exact-or-glob> [-o DIR]`
  (zip-slip rejected, CRC verified before writing). Stats
  (`bytes_fetched/total_bytes`, percent, `range_requests`) print to stderr,
  or inside JSON. Example: Djezzy APK manifest = 136158/12777846 bytes
  (1.0655%, 4 range requests).
- Known gap: `pkg/http` v0.0.28 has no env-proxy support, so on a
  proxy-only-egress VM public HTTPS fails (`tls protocol: BadRecord at
  ServerHello`); loopback HTTP range flow is fully verified. `tls.Unaudited`
  is Blood's unaudited TLS backend — not for production.
  The CLI allows `http://` and private IPs because the target is
  user-supplied, like curl.

## Planned

- M3 — parity vs `range_apk.py`/aapt2 on local + HTTPS APKs, bytes-fetched %
  and wall time; `--target wasm32` core + single-file HTML demo (`File.slice()`,
  zero upload).

## Develop

```sh
export PATH="$HOME/.blood/bin:$PATH"   # blood 0.0.28+
blood check
blood test
blood lint
blood build brange.main --release -o brange
./brange manifest https://f-droid.org/F-Droid.apk --json
```

MIT licensed.
