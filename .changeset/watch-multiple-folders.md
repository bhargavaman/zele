---
'zele': minor
---

`zele mail watch` can watch several folders at once. Repeat `--folder`, for example to catch a reply or a verification code that lands in spam:

```bash
zele mail watch --folder inbox --folder spam --filter 'subject:verification' --timeout 300
```

The first match from any folder (and any account) ends the watch. The output has a new `folder` field that says where the match arrived. Without `--folder` it still watches the inbox.
