---
"@cotal-ai/core": patch
"@cotal-ai/workspace": patch
"@cotal-ai/manager": patch
---

`ps` no longer shows a live seat as offline or idle when the roster also holds its old offline copies. An offline row is ignored only when a live row has the same principal owner and the same display name. In chat, those heard copies no longer make the name ambiguous. Core exports `hideShadowedOffline` and `shadowedByLive`.
