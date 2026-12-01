# Query paths

NexTore has two SQL execute paths. The flag on the call and the names inside the SQL string have to be the same path. A query that builds in C# still fails at runtime when they differ.

| Path | Typical call | Names in the SQL string |
|---|---|---|
| NQL | `RetrieveData` returning a `DataTable`, raw NQL, paged load without the direct flag | ObjectClass names: `TrainingRecord`, `Staff.ID`, `Staff.StaffRank` |
| Direct | `zzObjDirectQuery: true` on typed retrieve, page, or load | Physical names: `ZZ_OBJ_TrainingRecord`, `ObjectID`, `F_StaffRank` |

Copy the surrounding method. Do not flip the direct flag, and do not replace NQL with another SQL runner, unless the SQL string is rewritten in that same change.

## Direct SQL

```csharp
bool directZZObjQuery = true;
string f(string column) => directZZObjQuery ? $"F_{column}" : column;
string t(string table) => directZZObjQuery ? $"ZZ_OBJ_{table}" : table;
string objectId = directZZObjQuery ? "ObjectID" : nameof(BaseModel.ID);
```

- Use a short alias (`s`, `p`).
- Join `TreeObject` with `IsHidden` on the join, not only in `WHERE`. Paged direct SQL wraps the caller’s statement, and a `TreeObject.IsHidden` predicate outside that join becomes an unbound name.

```sql
JOIN TreeObject sto WITH (NOLOCK) ON s.ObjectID = sto.ID AND sto.IsHidden <> 1
```

- Soft-delete uses the same alias as `FROM ZZ_OBJ_*` (`ISNULL(s.F_IsDeleted, 0) <> 1`).
- The platform login table is `Member`. Older NQL text says `Members`. That spelling on the direct path raises `Invalid object name 'Members'`.
- Prefer the existing typed retrieve or page helpers. Do not add a new query wrapper when those already fit.

## Paged direct SQL

The page helper wraps the caller SQL in a subquery and runs it as raw SQL.

- Do not run the NQL query processor on that composed SQL. The processor rewrites selects and can leave `ZZ_OBJ_*.F_*` and `TreeObject.*` unbound.
- The risky shape is a fully qualified name in `WHERE` (`ZZ_OBJ_Staff.F_IsDeleted`, `TreeObject.IsHidden`) after that wrap. Aliases and `IsHidden` on the join avoid it.
- If a custom column has to be selected with `selectAllColumns`, list those columns in the inner SQL. A star on an inner join of `Member` and `TreeObject` repeats `ID` and drops aliases.

## NQL

NQL maps ObjectClass names onto `ZZ_OBJ_*` and `F_*`. That mapping does not run on the direct path.

NQL can treat text such as `CTO(BS)` as a function, including inside a quoted `IN` list. The error is a non-boolean expression near `(`. Do not hide the parentheses with `CHAR` or `REPLACE`. Move that query to the direct path and write `ZZ_OBJ` SQL.

## Errors

| Error | What was mixed | What to do |
|---|---|---|
| `Invalid object name 'TrainingRecord'` | An ObjectClass name on the direct path | `ZZ_OBJ_*` |
| `Invalid column name 'StaffRank'` or `'ID'` on a `ZZ_OBJ` query | Missing `F_` or `ObjectID` | `F_*` and `ObjectID` |
| Non-boolean type near `(` | Parentheses in NQL | Direct path and physical names |
| Multi-part identifier could not be bound | A qualified predicate outside the join after paging, or the NQL processor on direct SQL | Aliases, `IsHidden` on the join, no NQL rewrite |
| `Invalid object name 'Members'` | NQL spelling on direct SQL | `Member` |
| Column `ID` specified more than once | `selectAllColumns` starred an inner join | Explicit inner column list |
