# tubio-home

A personal build of [Tubio](https://github.com/abdoatsss/tubio) (itself built on
[SmartTube](https://github.com/yuliskov/SmartTube)), signed with its own key for the owner's TVs.

Differences from Tubio:
- Lossless TIDAL playback through unofficial public proxies is switched off (YouTube audio only).
- The in-app updater, the Releases link and the Sources link point at this repository.
- `Sync with SmartTube and Tubio` (.github/workflows/sync-upstream.yml) runs daily: it moves SmartTube's core
  (MediaServiceCore, SharedModules) to yuliskov's latest commits, merges Tubio's latest release, and when
  anything changed bumps the version and starts the signed `Release` build. Problems open an issue and
  publish nothing.

Licence: AGPL-3.0, as Tubio (see LICENSE, LICENSE-SMARTTUBE and NOTICE).
