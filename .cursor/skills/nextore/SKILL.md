---
name: nextore
description: >
  Apply NexTore ObjectClass, permission, and SQL rules when editing ObjectClass
  models, DbScripts, DBSet caller versus service account, TreeObject ACL,
  NQL or ZZ_OBJ SQL, child-list saves, or workflow state writes. Use when a
  change adds or widens a stored field, a save deletes TreeObjects, or a
  query mixes ObjectClass names with physical ZZ_OBJ columns.
---

# NexTore

## When to use

- An ObjectClass model, property, child class, or `DbScripts` change
- A `DBSet` constructed with the caller or the service account, or a TreeObject delete / `ReplaceList`
- NQL or direct `ZZ_OBJ` SQL
- A save that writes child ObjectClass rows
- A workflow transition saved back onto an in-memory record

Skip this skill for UI copy, frontend-only changes, and questions that do not touch the store.

## Steps

1. Read the reference that matches the change. Leave the others unread.
2. Apply the stack-free limits in `architecture-free-principles` when that skill is also loaded. This skill is the NexTore names and failure shapes.
3. Do not add `nextore` to `scripts/core-skills.txt`.

## References

- [objectclass-tables.md](references/objectclass-tables.md) — class row, property row, `ZZ_OBJ_*` column, install values, scripts when auto-update is off
- [permissions.md](references/permissions.md) — functional right, TreeObject `CanDelete`, service account, folder sets
- [query-paths.md](references/query-paths.md) — NQL names versus direct SQL
- [child-saves.md](references/child-saves.md) — scoped retrieve, keep ids, do not wipe every child
- [workflow-writes.md](references/workflow-writes.md) — do not write a stale `WorkflowState` back after a transition

## Install into another repo

Copy this folder to that repo's `.cursor/skills/nextore/`. The references travel with the skill.
