---
title: CoreProtect (history and rollback)
---

# CoreProtect (history and rollback)

[All plugins](index.md)

Records block and inventory changes so staff can see who did what and roll it back. Works like CoreProtect. Root command: `/coreprotect` or `/co`.

| Command | Aliases | What it does |
|---|---|---|
| `/co help` |  | Show help |
| `/co inspect` | `i`, `inspector` | Toggle inspect mode: click a block to see its history |
| `/co lookup` | `l` | Search the history |
| `/co page` |  | Show another page of the last lookup |
| `/co near` |  | History within 5 blocks of you |
| `/co history` |  | History of one player |
| `/co rollback` | `rb`, `ro` | Undo matching changes |
| `/co restore` | `rs`, `re` | Redo rolled-back changes |
| `/co status` | `stats`, `version` | Version and database info |
| `/co reload` |  | Re-read the config |
| `/co purge` |  | Delete old data |
| `/co teleport` | `tp` | Go to the last lookup result |
| `/co give` |  | Give an item (needs an explicit grant) |
| `/co import` |  | Import a CoreProtect database |

## Example

`/co rollback u:Steve t:1h r:10` undoes what Steve changed in the last hour within 10 blocks. `u:` player, `t:` time, `r:` radius.
