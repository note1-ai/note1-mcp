---
name: note1-notes-and-trackers
description: Read and edit note1.ai meeting notes and agendas, and manage topic trackers, through the note1 MCP server. Use when the user wants to see, add to or rewrite the notes or shared agenda of a meeting, prepare talking points, or asks to track, watch, rename or stop tracking a phrase or topic across meetings.
---

# note1 notes and topic trackers

Every tool takes an optional `teamId` (omit it for the active team) and acts with the signed-in user's own permissions.

## Meeting notes and agenda

A meeting has two layers of notes:

- **Personal notes**: talking points and reminders, private to the user.
- **Shared agenda**: visible to the people in the meeting.

Refresh `tools/list` and check selectors. With Notes AI enabled, use `note1_get_note` and `note1_update_note` with exactly one nonblank `meetingId` (both readable layers) or `noteId` (standalone note, no `scope`). For a clean titled export use `noteId` and `format: "markdown"`; otherwise keep the editable refs. With Notes AI off, use only `note1_get_meeting_notes` and `note1_update_meeting_notes` for meetings. Never switch targets on a failed lookup.

Find a meeting with `note1_search_meetings` (omit the query to browse) or `note1_get_calendar`.

### Suggest an edit

**Always read first** (`meetings:read`). Confirm the target and any shared change before suggesting it (`meetings:write`). Review host approvals for the broader `note1_update_note`. For example, after approval:

```text
note1_get_note {"meetingId":"m42"}
note1_update_note {"meetingId":"m42","scope":"shared","operations":[{"op":"insert","text":"Confirm renewal date"}]}
```

- Meeting `scope`: `personal` (default) or `shared`. Shared edits change what other people see and need edit access to the meeting. Use `shared` only when the user says agenda, shared or team notes, and mention that others will see it. If it is refused for lack of access, say so and offer to put it in their personal notes instead.
- `operations` (1–60), each with `op` of `insert`, `update` or `delete`:
  - `update` and `delete` target a block by `ref` from the read.
  - `insert` places a block `after` a ref (or `"start"` / `"end"`), or `under` a heading's name so it lands at the end of that section (the heading is created when missing). `type` is one of `p`, `h2`, `bullet`, `number`, `todo`, `quote`, `code`, and defaults to `bullet`. `checked` is for `todo`.
- `replaceWith`: markdown (up to 60,000 characters) that replaces **every** block. Use it only when the user asked to rewrite everything, and show or summarize what will be lost first. Prefer operations otherwise.

Use either `operations` or `replaceWith` in one call. Describe the suggestion for the user to keep or undo in the editor. Never claim a final edit or replay a suggestion. Read again for fresh refs before another change.

## Topic trackers

A topic tracker is a named set of phrases note1 watches for across meetings. Each phrase is `broad` (matches variations) or `exact` (the words as written).

- **See what exists and what came up**: `note1_list_topic_trackers`. Optional `name` filter and `limit` (1 to 100, default 30 mentions). It returns the trackers the user can see and recent mentions with quotes, newest first. For a meeting-level view use `note1_get_meeting_insights` with `kind: "trackers"`.
- **Check before creating.** List trackers first. If one already covers the topic, extend it with `note1_update_topic_tracker` instead of creating a duplicate.
- **Create**: `note1_create_topic_tracker` with `name` and up to 40 `phrases`. It is **personal by default**. `scope: "team"` makes it visible to the whole workspace and takes a team admin, so use it only when the user asks for a team tracker, and if it is refused tell them an admin has to create it.
- **Update**: `note1_update_topic_tracker` takes `tracker` (id or exact name) and any of `name`, `addPhrases` and `removePhrases`.
- **Delete**: `note1_delete_topic_tracker`. It stops watching the phrases for good, so confirm the tracker name with the user before calling it. Do not delete to "tidy up" unless asked.

## Example requests

- "Show me my notes for the 2pm product review."
- "Add a talking point to my notes for tomorrow's board meeting: ask about the Q4 hiring plan."
- "Add 'Decide on vendor' as a todo to the shared agenda of Friday's planning meeting."
- "Start tracking mentions of pricing and discount across our meetings."
- "Where did 'churn' come up this week?"
- "Add 'renewal' to my pricing tracker and rename it to 'Pricing and renewals'."
