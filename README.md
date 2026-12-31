# brange

Inspect an APK's entry list and `AndroidManifest.xml` summary **without
downloading the whole file** — locally, over HTTP Range, or in the browser.
Written in [Blood](https://blood-lang.org) v0.0.28, porting the workflow of
`tools/range_apk.py` v2. MIT licensed.

Observed on a real 12.8 MB APK (`Djezzy-3.0.11.apk`): manifest summary in
**2 range requests, 72,401 of 12,777,846 bytes read (0.5666%)**. Entry list:
1 request, 65,536 bytes (0.5128%) — the central directory is sliced out of
the already-fetched 64 KiB tail.

Observed live over public HTTPS in [CI](https://github.com/marwanainaili2307-web/brange/actions/runs/52858925994): `./brange manifest https://f-droid.org/F-Droid.apk --json` → `org.fdroid.fdroid` 2.0.3, **149,018 of 12,774,751 bytes read (1.1665%) in 4 range requests**.

## Why a zero-capability core

`core/` (`brange_core`) declares `caps: []` in its `package.blood`, so the
Blood compiler itself rejects any filesystem/network authority in the
parser — ZIP/EOCD/ZIP64, raw-deflate, binary AXML (UTF-8/UTF-16 string
pools, resource-ID map, typed attributes, exported components), and
exact-or-glob name matching are pure functions over byte slices.
Zero `unsafe` across the workspace, zero dependencies outside Blood
stdlib + first-party `pkg/`. CRC32 is verified on every entry decompress.
Property tests (`std.Tape`) feed truncated/corrupted buffers to every
parser: failures are error values, never panics.

The same core powers all three front ends:

- `cli/` (`brange`) — `ByteRangeSource` service with local-file
  (`std.sys.Fs` seek/read) and HTTP-Range (`pkg/http`) layers: HEAD size
  probe with `Range: bytes=0-0` fallback, redirect following with Range
  re-sent, strict `206` enforcement (a `200` range-ignored reply on a
  >2 MiB file aborts instead of silently downloading it), ZIP64
  `NeedRange` exact fetch.
- `wasm/` (`brange_wasm`, also `caps: []`) — the browser demo in `docs/`
  drives `File.slice()` range reads into the identical parser.
  Zero upload; a 100+ MB APK is never read whole.

## CLI usage

```sh
export PATH="$HOME/.blood/bin:$PATH"   # blood 0.0.28+
blood build brange.main --release -o brange

./brange list     app.apk [--glob '*.dex'] [--json]
./brange manifest app.apk [--json]
./brange manifest https://f-droid.org/F-Droid.apk --json
./brange extract  app.apk AndroidManifest.xml -o out/
```

`manifest` fetches only the tail, central directory (sliced from the tail
when it fits), and the manifest entry (header+payload coalesced into one
range request). Stats — `bytes_fetched / total_bytes`, percent,
`range_requests` — go to stderr, or inside the JSON. `extract` rejects
zip-slip paths (`..`, absolute, drive prefixes) and verifies CRC32 before
writing.

## Benchmarks (observed, this VM)

5 runs, median wall time. `brange` is a fresh process each run; the Python
baseline is in-process `zipfile` (no process startup, and manifest read
without AXML parsing), so it is a floor, not a like-for-like race.

| APK | brange manifest | brange list | python read manifest | python namelist | bytes read (manifest) |
|---|---|---|---|---|---|
| Djezzy-3.0.11.apk (12.8 MB, 644 entries) | 2.12 ms | 3.14 ms | 3.16 ms | 2.68 ms | 72,401 / 12,777,846 = 0.5666%, 2 requests |
| config.arm64_v8a.apk (26.5 MB, 10 entries) | 2.04 ms | 1.43 ms | 0.21 ms | 0.09 ms | 66,112 / 26,493,682 = 0.2495%, 2 requests |

Release binary: 2,249,608 bytes. WASM core: 164,549 bytes (75,801 gzipped).

## Browser demo

`docs/index.html` + `docs/brange.wasm` (GitHub Pages ready, no external
dependencies) — live at https://marwanainaili2307-web.github.io/brange/ : drag-and-drop an `.apk`/`.zip`, see bytes read %, slice
count, manifest card (package, version, SDKs, `debuggable` / `allowBackup`
/ `usesCleartextTraffic` flags, permissions, exported components), and a
searchable entry list. Headless Node smoke test drives the exact same
exports and reproduces the CLI numbers (2 slices, 72,401 bytes, 0.5666%).

## Develop

```sh
blood check
blood test
blood lint
blood build brange.main --release -o brange
blood build brange_wasm --target wasm32-unknown-unknown --emit cdylib --release -o docs/brange.wasm
```

## Limitations

- HTTPS uses Blood's `tls.Unaudited` backend (the only `pkg/tls` option in
  v0.0.28) — unaudited, not for production.
- `pkg/http` v0.0.28 has no HTTP proxy support: on proxy-only-egress
  networks, public HTTPS range requests fail at the TLS handshake.
  Direct-egress hosts (and CI) are unaffected; loopback HTTP is verified.
- The CLI allows `http://` and private IPs because the target is
  user-supplied, like curl.
- Exported-component defaults follow the intent-filter rule; not yet
  diffed against `aapt2` (not installed on the build VM).
