---
'howlongtobeat-ts': patch
---

Search and `getById` work again. Since December 2026 HowLongToBeat answers browser User-Agents with a bot challenge page instead of data, and the library rotated browser User-Agents, so every search failed with a JSON parse error. Requests now name the library (`HowLongToBeatService.USER_AGENT`), which HowLongToBeat serves; pass `userAgents` to name your own application instead. When the challenge page does come back, the failure is reported as a refusal (`kind: 'http'`, no `status`) rather than as a parse failure.
