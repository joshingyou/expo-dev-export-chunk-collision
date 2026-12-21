# Minimal repro: `expo export --dev` chunk filename collision

Runnable reproducer for the bug reported in https://github.com/expo/expo/issues/55860
(auto-closed pending a minimal reproducible example).

## Summary

`npx expo export --platform web --dev` gives **every** async chunk the same filename hash
(`md5('')`), because `Chunk.getStableChunkSource()` returns `''` in dev mode. Async chunks
that share a basename — e.g. two `_layout.tsx` route-group layouts, a pattern the standard
tabs/groups guidance produces — therefore serialize to the **same output file**, each write
overwriting the previous one. The export completes with no warning; serving the output
crashes at runtime with `Requiring unknown module "<id>"`.

## Setup

This repo is a **stock** `create-expo-app` default template (SDK 58) with **one** addition:
a route group with its own `_layout.tsx`, plus a nested screen with the same basename as the
root screen. Three files added, zero config changes other than `web.output: "single"`:

```
src/app/_layout.tsx            (template, unchanged)
src/app/index.tsx              (template, unchanged)
src/app/explore.tsx            (template, unchanged)
src/app/(tabs)/_layout.tsx     (added: export default () => <Stack />)
src/app/(tabs)/home.tsx        (added: a <Text> screen)
src/app/settings/index.tsx     (added: a <Text> screen)
```

Two same-basename pairs now exist: `_layout` ×2 and `index` ×2.

## Reproduce

```bash
npm install
npx expo export --platform web --dev --output-dir dist
ls dist/_expo/static/js/web/
```

## Expected

Distinct output files per async chunk (prod exports produce content-derived filenames):

```
_layout-<hash-A>.js
_layout-<hash-B>.js
index-<hash-C>.js
index-<hash-D>.js
...
```

## Actual

One file per basename — the chunk pairs have collapsed (observed on `expo ~58.1.4`,
`@expo/metro-config 58.0.28`):

```
_layout-d41d8cd98f00b204e9800998ecf8427e.js   (25KB — root _layout survived)
index-d41d8cd98f00b204e9800998ecf8427e.js     (768B — settings/index survived!)
entry-079c20176d40985141b060bc381435fa.js
```

`d41d8cd98f00b204e9800998ecf8427e` is **MD5 of the empty string** — `getStableChunkSource()`
returned `''` for every chunk.

The `settings/index.tsx` screen (768 bytes) overwrote the **root** `index.tsx` (the app's
home screen). Inspecting the entry chunk's async route map shows two different route modules
pointed at each colliding URL:

```json
"paths": {
  "63":  ".../_layout-d41d8cd9....js",
  "745": ".../_layout-d41d8cd9....js",
  "1283": ".../index-d41d8cd9....js",
  "1289": ".../index-d41d8cd9....js"
}
```

and the surviving `_layout` file registers only `src/app/_layout.tsx` — the
`src/app/(tabs)/_layout.tsx` module's code is gone from the bundle.

A sample `dist/` output is checked in under [`dist/`](./dist) so the collision can be
inspected without running the export. The checked-in bundle was produced by the exact
command above.

## Runtime failure

Serving `dist/` and opening `/` throws:

```
Error: Requiring unknown module "845". If you are sure the module exists,
try restarting Metro. You may also want to run `yarn` or `npm install`.
```

(The route chunk that was fetched contains the *surviving* module's registration only, so
the require for the overwritten module id throws. Loading the same output in jsdom —
runtime, common, and entry chunks evaluated in order, async chunks fetched from `dist/` —
reproduces this deterministically.)

## Notes

- Dev-server serving is unaffected: `precomputeChunkFilenames` early-returns with
  `chunk.name` when `!exporting`, so `getStableChunkSource` is only ever called during
  exports.
- Prod exports are unaffected: the non-dev branch hashes the serialized chunk code and
  produces content-derived (unique) filenames.
- Verified present in published `@expo/metro-config` 57.0.14 through 59.0.0 and on `main`.

## Workaround

Patch `@expo/metro-config`'s `getStableChunkSource` to hash the serialized chunk code when
`serializerOptions.exporting` is set (dev server keeps the short-circuit; it never calls this
method). The `patch-package` patch used in production can be found in the issue thread.
