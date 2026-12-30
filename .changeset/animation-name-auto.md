---
'cssnano': patch
---

fix(cssnano): keep the order of `animation` with a name `auto`

`animation:1s auto` became `animation:auto 1s`, where browsers that support `animation-duration:auto` read `auto` as the duration and `1s` as the delay.
