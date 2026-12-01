# NexTore

How NexTore stores an ObjectClass and who is allowed to change a row. These notes are stack-specific. The stack-free versions of the same lessons stay in [architecture-free principles](../architecture-free-principles.md).

Learned from application modules that persist through NexTore (ObjectClass models, `DBSet`, TreeObject ACL, and SQL scripts run when auto-update is off). The app rules that first recorded each failure stay in that app. This folder is the copy you paste into the next NexTore project.

## Main

- [ObjectClass tables](objectclass-tables.md) — class row, property row, and `ZZ_OBJ_*` column, and how install writes them
- [Permissions](permissions.md) — functional right, TreeObject ACL, and the member a `DBSet` runs as

## Related specialities

- [Query paths](query-paths.md) — NQL names versus direct `ZZ_OBJ` SQL
- [Child saves](child-saves.md) — why wiping every child TreeObject and adding the rows again loses ids
- [Workflow writes](workflow-writes.md) — a stale in-memory workflow state written back after a transition

The agent skill that carries the same text is `.cursor/skills/nextore/`. Copy that folder into a consuming repo. Do not add `nextore` to `scripts/core-skills.txt`.
