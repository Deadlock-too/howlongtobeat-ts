---
'howlongtobeat-ts': patch
---

`getById` returns `releaseYear` as a number again. HowLongToBeat's game page now sends the release as a date (`"2022-02-25"`) where it used to send the year, and the library passed it through, so `releaseYear` held a string despite its `number` type. Both shapes now become the year, and 0 when there is none. `raw.release_world` is typed `number | string` to match what HowLongToBeat actually sends.
