---
'@vercel/board': patch
---

Reading and rewriting mentions in long messages with many JSON blocks now takes one pass over the blocks instead of rebuilding the message for each one. Mentions inside the blocks remain ignored.
