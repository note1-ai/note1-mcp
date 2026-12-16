---
name: note1-meetings
description: Find, read and cite note1.ai meetings through the note1 MCP server. Use when the user asks what was said or decided in meetings, wants a meeting summary, transcript, export or participants, asks who spoke the most or what questions were asked, or wants to list meetings by date or status. Covers search versus analysis mode, source citations, batch reads and exports, insights, teams and private meetings.
---

# note1 meetings

note1.ai records meetings, transcribes them and writes summaries and action items. You reach a user's meetings through the note1 MCP tools. Every tool acts with the signed-in user's own permissions.

## Pick the right tool

Refresh `tools/list` first. Use these calls when the expanded schemas are available. Keep `teamId` fixed.

- **Browse**: omit `query` from `note1_search_meetings` (never send blanks). Up to 20 meetings, newest first; `oldest` also works. Filter by `mine`, comma-separated `status`, `participant` (email or part of a name), `sameSeriesAs` (other occurrences), `callAtAfter` inclusive and `callAtBefore` exclusive (UTC dates or zoned instants).
- **Find evidence**: pass `query` and `grouped: true` for `meetings` with up to three hits each in `evidence` (10 meetings by default, max 40). Narrow `kind` to `title`, `summary`, `transcript`, `action_item`, `topic` or `question`; leave `all` for visible note hits too. For browse or grouped search, copy `nextPage` into `page` without changing filters. Narrow if `truncated`.
- **Answer a question**: relevance with `mode: "analysis"` adds an `answer` (up to 40 meetings, no paging, uses Ask allowance). Date sort overrides analysis. Queries default to flat `matches` during compatibility, grouped after cutover. Explicit `grouped: false` keeps flat results without paging or summary/count options.
- **Compare**: use `note1_get_meeting` with `meetingIds` (1–5 distinct IDs, compact by default) or `meetingId` (standard by default). Ask for `content: "summary"` for full text; retry `fetch_individually` results singly. Summary tasks are historical. For current status include `actionItems` (5 by default, up to 20 per meeting), then `note1_list_action_items` with `meetingId` and `status: "all"` for the rest.
- **Who spoke, what was asked, topics, tracker hits, highlights**: `note1_get_meeting_insights` with `kind` (`speakers`, `questions`, `topics`, `trackers`, `highlights`, `all`). Never read the transcript for "who spoke the most" or "which questions went unanswered".

## Always cite sources

Link the title and time, e.g. [Launch review, 12:34](https://note1.ai/dashboard/meeting/m42), with date and available segment ID. For untimed evidence cite linked title, date and source. Flag partial matches. A snippet is a lead: read the passage before quoting. Say when evidence is missing.

## Transcript passages and long exports

For a quote, use `note1_get_meeting` with a single `meetingId` and `content: "transcript"`, for example `from: "12:20"`, `to: "13:00"`. Both bounds include lines starting exactly there. Omit `from` to retain untimed lines. Bounds also work with `both`, never `summary`.

Follow the returned `nextCall` or Markdown instructions until the requested passage is complete. Keep the team, meeting, format and `to`, with `content: "transcript"`. Copy `continueFrom` exactly into `from` (including fractions like `12:48.25`), or pass `nextPage` unchanged as `page` instead of `from`. If the page is stale, restart the original export. Never present a partial transcript as complete.

## Teams

Every tool takes an optional `teamId`. Omit it and the user's active team is used. When the user names another team or workspace, pass its `teamId` (`note1_get_account` lists their teams when it is available). Meeting ids belong to a team: use the same `teamId` for every related call about that meeting, and when a meeting is "not found" consider that it may sit in another team before concluding it does not exist.

## Private meetings

Results match exactly what the user sees in the note1 dashboard. A meeting you cannot find may be private to someone else, so an empty result means "not visible to you", not "it did not happen". Do not try to work around access. In an export, the header says whether the user spoke in the meeting, and the transcript marks their own lines "(you)".

## Browse, compare, then quote

Use IDs and times from results:

```text
note1_search_meetings {"mine":true,"status":"ready","callAtAfter":"2026-12-01","limit":5}
note1_search_meetings {"query":"pricing","grouped":true,"participant":"Ada Chen","callAtAfter":"2026-12-01","callAtBefore":"2027-01-01","sort":"newest","limit":2,"includeSummaries":true,"includeActionItemCounts":true}
note1_get_meeting {"meetingIds":["m42","m37"],"content":"standard","include":["participants","metadata","actionItems"],"actionItemLimit":3}
note1_get_meeting {"meetingId":"m42","content":"transcript","from":"12:20","to":"13:00","format":"markdown"}
```

## Example requests

- "What did we decide about pricing in last week's meetings?"
- "Export yesterday's standup transcript as markdown."
- "Who spoke the most in Monday's planning meeting, and which questions went unanswered?"
- "List my failed recordings from this month."
- "Summarize all my meetings with the design team since the first of the month, with links."
