# Dependency Resolutions

This file documents forced dependency resolutions and their reasons.
The goal is to minimize resolutions and remove them when no longer needed.

## Active Resolutions

### serialize-javascript

- **Forced version**: `7.1.3`
- **Reason**: RCE + DoS fixes from `7.0.5`, plus the serialized-function XSS fix in `7.1.3` ([Dependabot #226](https://github.com/Axinom/mosaic-frontend-samples/security/dependabot/226)).
- **Parent packages**: `terser-webpack-plugin`, `css-minimizer-webpack-plugin`, `@rollup/plugin-terser` — all build-time only.
- **Original selector**: `^6.0.0` / `^6.0.1` / `^6.0.2` (caps at 6.x, patch is the 7.x major)
- **Date added**: 2026-07-13
- **Can be removed when**: `css-minimizer-webpack-plugin` (direct dep, 3.x still `^6.0.0`; 8.x uses `^7.0.3` but needs Node >= 20.9) and `@rollup/plugin-terser` (0.4.x via `shaka-player-react`, 1.0.0 uses `^7.0.3`) both admit `^7`. `terser-webpack-plugin` 5.6.x no longer depends on `serialize-javascript` at all (checked 2026-09-22).
- **Last updated**: 2026-11-04

### uuid

- **Forced version**: `11.1.1`
- **Reason**: Buffer bounds issue in `uuid` (Dependabot alert, vulnerable `< 11.1.1`). uuid 11 still ships a CJS build exporting `.v4`, which is how `sockjs` consumes it, so it remains compatible.
- **Parent packages**: `sockjs` (via `webpack-dev-server`) — dev/build-time only. `sockjs` has no upstream release that widens the range.
- **Original selector**: `^8.3.2` (caps at 8.x, patch is the 11.x major)
- **Date added**: 2026-07-13
- **Can be removed when**: `sockjs` updates its `uuid` dependency to a non-vulnerable major, or removes the dependency; or when `webpack-dev-server` moves to 6.x, which drops `sockjs` (see `websocket-driver` below).

## Waiting for Upstream Fix

The entries below were left unfixed by the unattended 2027-01 run. **Decision pending**: nobody has accepted these risks yet; the options are in the 2027-01 PR.

### websocket-driver

- **Vulnerability**: 8 alerts (1 critical, 7 high), e.g. [GHSA-v36f-rjg3-3v46](https://github.com/advisories/GHSA-v36f-rjg3-3v46); all fixed in `0.8.3`.
- **Blocked by**: `sockjs@0.3.24` (latest) requires `^0.7.4`; it comes from `webpack-dev-server@5`. The second copy (via `faye-websocket`) is already on `0.8.3`.
- **Reachability**: dev server only. `webpack-dev-server` loads `sockjs` only when `webSocketServer.type` is `"sockjs"`; this repo uses the default (`ws`).
- **Date**: 2027-01-01
- **Attempted fix**: `webpack-dev-server@6.4.1` drops `sockjs`. `yarn build` and the tests passed, but `yarn dev` failed with `Can't import the named export 'Logger'` on `webpack@5.105.2`. A retry with `webpack@5.114.4` did not finish compiling before the check timed out (inconclusive, the machine was overloaded).
- **Check again when**: someone can work on the `webpack-dev-server` 6 upgrade interactively, or `sockjs` widens its range.

### domutils, css-what

- **Vulnerability**: 5 `domutils` alerts (fixed in `4.1.0`) and 3 `css-what` alerts (fixed in `8.1.0`): stack overflow or quadratic time on deeply nested input, and selector injection.
- **Blocked by**: `css-select` 4.x/5.x, `htmlparser2` 6.x/8.x, `cheerio`, `cheerio-select` and `svgo` 2.x/3.x all cap at older majors. Even the latest `svgo` (4.1.0) and `cheerio` (1.2.0) do not admit the patched versions.
- **Reachability**: build-time only, on the repo's own HTML, CSS and SVG. Parents: `html-webpack-plugin` (error output), `css-minimizer-webpack-plugin` (inline SVG), `@svgr/webpack` (svgo disabled), and `rollup-plugin-bundle-html` (declared by `shaka-player-react`, never run here).
- **Date**: 2027-01-01
- **Check again when**: `svgo`, `renderkid` and `cheerio` release versions that admit `domutils@>=4.1.0` and `css-what@>=8.1.0`.

### html-minifier-terser

- **Vulnerability**: 8 alerts (2 high, 6 medium) affecting `<=8.0.0`.
- **Blocked by**: No patched release exists; latest is `8.0.0`. Used by `html-webpack-plugin@5`.
- **Reachability**: production build only; its one input is this repo's `public/index.html` template.
- **Date**: 2027-01-01
- **Check again when**: a release newer than `8.0.0` is published and `html-webpack-plugin` admits it.
