# ObjectClass tables

A C# property on an ObjectClass model is not stored in one place. Three stores have to agree, and the row’s identity lives in a fourth.

| Store | What it holds |
|---|---|
| `ObjectClass` | One row per class. `KeyName` is the class name (`ProjectPreTenderEstimation`). |
| `ObjectClassProperty` | One row per field. `KeyName` is the property name. `ObjectClassID` points at the class. Label, field type, length, and search flags live here. |
| `ZZ_OBJ_<ClassName>` | The values. Each property is a column `F_<PropertyName>` (`F_ReusePreviousData`, `F_Category`). |
| `TreeObject` | The row identity and the ACL object. On the direct SQL path the class table’s `ObjectID` is that TreeObject id. In the C# model, `BaseModel.ID` is `int?`. |

NQL calls the class by its ObjectClass name and the column by the property name. Direct SQL uses the physical names above. Mixing the two is a separate failure, covered in [query paths](query-paths.md).

A model change that compiles is not a schema change. If code reads a column the database never received, SQL Server reports `Invalid column name 'WorkflowState'` (or whichever property is missing) even though the build succeeded.

## How install writes a property

Startup install (`GetInstallData` on the ObjectClass helper) builds an `ObjectClassProperty` from attributes:

| C# | Stored value |
|---|---|
| Property name | `KeyName` |
| `[Label("Reuse Previous Data")]`, or the property name when there is no label | `Label` |
| `string` | `FieldType` 0 (text) |
| `int`, `long`, `float`, `double`, `decimal`, including nullable | `FieldType` 1 (numeric) |
| `DateTime`, including nullable | `FieldType` 3 (datetime). Date-only type 2 is a different field type and is not what a `DateTime` property installs as. |
| `bool`, including nullable | `FieldType` 4 (true/false) |
| `[Nvarchar4000]` on a string | `FieldType` 8 (single-line text), not 0 |
| `[MaxLength(n)]` | `MaxLength` = n. Text stays field type 0. |
| No `[MaxLength]` | `MaxLength` = 2147483647 (`int.MaxValue`) |
| No `[UIVisible]` | `IsUIVisible` 0 |
| `[UIVisible]` | `IsUIVisible` 1 |
| No `[NotSearchable]` on the class or the property | `IsSearchable` 1 |
| `[NotSearchable]` on the class or the property | `IsSearchable` 0 |
| No `[Sequence]` | `Sequence` 0 |
| No read-only attribute in this installer | `IsReadOnly` 0 |
| Installer does not set required | `IsRequired` 0 |
| No `[ViewCode]` | `ViewCode` null |
| `MinLength` | 0 |

Physical columns that match that install:

- A non-nullable `bool` is `BIT NOT NULL` with a default of 0.
- `DateTime?` is `DATETIME NULL`.
- A widened string is `NVARCHAR(n) NULL`.

## When auto-update is off

Local debug often has `AutoUpdateObjectClass` true. Install then runs on process start and can add columns and property rows. A rebuild of the module does not do that by itself. The host process has to restart.

Shared and production hosts often leave auto-update off. A restart there does not create columns or `ObjectClassProperty` rows. Ship a SQL script and have it applied before testing.

Each new or widened field updates both halves:

- The `ZZ_OBJ_*` column (`F_*`).
- The `ObjectClassProperty` row (insert, or `MaxLength` update when the field already exists).

A column without the property row is the gap that has already shipped once: the table accepted the value shape, and NexTore still enforced the old metadata (length 50, or no field at all).

### New property row

Copy one sibling property on the same class (`VersionNo` on that class, `ApplicationDate` on that class). That keeps columns the installer does not mention the way NexTore already stored them. Then overwrite the install values: `KeyName`, `Label`, `FieldType`, `MinLength`, `MaxLength`, `IsUIVisible`, `IsReadOnly`, `IsSearchable`, `Sequence`, `IsRequired`, `ViewCode`.

Leave the identity `ID` out of the insert. Skip the insert when that class already has this `KeyName`. If the class row or the sibling row is missing, do not invent a partial property row.

### Widen an existing string

`ALTER COLUMN` the `F_*` column to `NVARCHAR(n)`. Then set `ObjectClassProperty.MaxLength` to `n` for that class `KeyName` and property `KeyName`, only where it is not already `n`. Leave `FieldType` alone.

### Script shape

These shapes have already failed on the SQL Server versions these hosts use:

- `STRING_AGG` is not available on SQL Server older than 2017. Build a column list with `STUFF` and `FOR XML PATH`.
- Create a temp copy of `ObjectClassProperty` once (`SELECT TOP 0 * INTO`), then `TRUNCATE` and insert inside the loop. `SELECT INTO` inside the loop fails on the second class.
- Do not `DECLARE` a variable inside `WHILE`. Declarations are batch-scoped and the second iteration errors.
- Guard with `COL_LENGTH` and `NOT EXISTS` so the script can be run again.

## What a missing half looks like

| Symptom | Missing piece |
|---|---|
| `Invalid column name 'FirstReminder'` | `ZZ_OBJ_*.F_*` was never added |
| Save still rejects length 50 after the column is `NVARCHAR(100)` | `ObjectClassProperty.MaxLength` is still 50 |
| A new field is ignored, or install never shows it | The property row was not inserted |
| Workflow save fails after a model starts inheriting the workflow base | `WorkflowState`, `PublishedDate`, and the approver comment columns were not added |

## Often forgotten with the model

- Turning workflow on for an existing class adds `WorkflowState`, `PublishedDate`, and the approver comment columns, on the parent and on any new child table.
- A new child class (`*Item`, `*ActionLog`) is a new `ZZ_OBJ_*` table, a new set of property rows, a `[ParentObjectIDBy(...)]` attribute, and a parent entry in the module’s ObjectClass helper map.
- A new role or assignment field is a new `*MemberID` or `*MemberIDs` column, not only a DTO.
