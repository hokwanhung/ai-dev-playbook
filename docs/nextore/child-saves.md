# Child saves

Each ObjectClass row is a TreeObject. `Add`, `Update`, `DeleteByIds`, and each insert, update, or delete inside `ReplaceList` is its own TreeObject round-trip. Deleting every child and adding the list again also throws away the TreeObject ids that attachments, permissions, search, and audit rows point at.

## What goes wrong

| Call | What happens |
|---|---|
| `RetrieveObjects()` with no predicate, then filter in memory | Loads the whole class, not the parent’s children |
| Delete every child, then `Add` each row | One delete and one add per row, and every id changes |
| `ReplaceList` with new rows that have no ids | The diff treats every row as new and deletes every old row |
| `ReplaceList` against `RetrieveObjects()` with no predicate | The old list is the entire table |

## What to do

- Retrieve with a parent predicate (`ParentID` equals this parent, or is in this parent’s ids). If the child declares `[ParentObjectIDBy(...)]`, deleting the parent cascades. Do not also load every child and delete them after the parent delete.
- When the client sends the same attachment id again, return. Do not parse and `Add` those rows again.
- Upsert on a stable business key. Same values: no write. Different values: `Update` that row. Missing: `Add`. Extra: delete those orphan ids only.
- When using `ReplaceList`, load the old list with the parent predicate and copy the existing entity id onto each new row whose business key already exists.
- Do not replace ObjectClass children with a raw SQL bulk insert. That skips TreeObject permissions, attachments, and schema sync.

Leave a small collection that is already correct alone. Fix one save method at a time. A green compile does not show the id change or the extra deletes.
