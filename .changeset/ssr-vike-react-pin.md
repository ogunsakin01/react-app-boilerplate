---
'create-atomic-react': patch
---

SSR: pin `vike-react` to `0.6.32`, the last release that accepts `vike@0.4.x`. Newer `vike-react` releases need `vike@0.5`, so `npm install` in a fresh `--ssr` scaffold failed with `ERESOLVE`.
