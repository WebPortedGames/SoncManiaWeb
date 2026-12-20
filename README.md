# Sonic Mania — Web (standalone)

A browser/WebAssembly build of the [RSDKv5U Sonic Mania decompilation](https://github.com/RSDKModding/Sonic-Mania-Decompilation),
rendered through SDL2 (WebGL + Web Audio). This is a **standalone** page: the WebAssembly engine is
served straight from this repo via the [jsDelivr](https://www.jsdelivr.com/) CDN, so `index.html`
runs anywhere it's hosted over HTTP.

> **Bring your own `Data.rsdk`.** No game assets are included or distributed here — only the
> open-source engine compiled to WASM. Use `Data.rsdk` from a copy of Sonic Mania you own
> (Steam: `…/steamapps/common/Sonic Mania/Data.rsdk`). It is stored locally in your browser and is
> never uploaded anywhere.

## Play

Host the page over HTTP and open it (WASM won't load from a `file://` URL). The easiest option is
**GitHub Pages**: repo **Settings → Pages → Deploy from branch → `main` / root**. Your game is then at:

```
https://webportedgames.github.io/SoncManiaWeb/
```

On first run, drop your `Data.rsdk` onto the page (or use the picker). It's cached in your browser
(IndexedDB); saves persist automatically and can be exported/imported as a backup.

## How the CDN wiring works

`index.html` loads the Emscripten loader from jsDelivr and points the `.wasm` lookup at the CDN too:

```html
<script async src="https://cdn.jsdelivr.net/gh/WebPortedGames/SoncManiaWeb@main/RSDKv5U.js"></script>
```
```js
Module.locateFile = (path, prefix) =>
  path.endsWith('.wasm')
    ? "https://cdn.jsdelivr.net/gh/WebPortedGames/SoncManiaWeb@main/" + path
    : (prefix + path);
```

jsDelivr sends permissive CORS headers, so the cross-origin `.wasm` streams and compiles fine.

## Controls (default keyboard bindings)

| | | | |
|---|---|---|---|
| Up `↑` | Down `↓` | Left `←` | Right `→` |
| Jump (A) `A` | Back (B) `S` | Delete `Q` | Aux `H` |
| Start / Pause `Enter` | | | |

Remap them in-game (Options → Controls). Gamepads work via the browser Gamepad API.

## Updating the build

Replace `RSDKv5U.js` / `RSDKv5U.wasm` and push. jsDelivr caches branch refs, so purge the CDN after
an update (or reference an immutable tag like `@v1` instead of `@main`):

```
https://purge.jsdelivr.net/gh/WebPortedGames/SoncManiaWeb@main/RSDKv5U.wasm
https://purge.jsdelivr.net/gh/WebPortedGames/SoncManiaWeb@main/RSDKv5U.js
```

## Notes

- Video cutscenes are skipped (no libtheora on the web); music and SFX work.
- The engine + game are built from the RSDKModding decompilation; see that project for source and license.

## Offline single-file build

`offline.html` is the same page with the engine **embedded** — one file, no CDN, no server, no
network. Download it and open it directly (double-click, `file://`) and it runs; you still supply
your own `Data.rsdk` via the picker (never uploaded). ~6.9 MB.
