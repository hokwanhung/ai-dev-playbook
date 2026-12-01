# Workflow writes

A workflow transition and a later save of the same in-memory record are two writes. If the record was loaded before the transition, its `WorkflowState` is the old value. Saving that object afterwards writes the old state back over the transition.

The command that should have disappeared stays available. Submit staying active after the officer submits is this failure: the meeting and checklist update ran after the transition and persisted the stale state.

Run the transition after the other updates to that record, or reload the record after the transition and do not assign `WorkflowState` from the earlier copy.

A blank `WorkflowState` on rows created before workflow was enabled is a real stored value. Do not treat it as “not loaded yet” and overwrite it with a default during an unrelated save.

The columns themselves (`WorkflowState`, `PublishedDate`, approver comments) are an ObjectClass schema change. See [ObjectClass tables](objectclass-tables.md).
