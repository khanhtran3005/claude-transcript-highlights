---
name: extracting-transcript-highlights
description: Use when the user provides a meeting or call transcript (docx, txt, vtt, srt, or pasted text with speaker names and timestamps) and asks to summarize it, or to pull out decisions, action items, or open questions — e.g. "summarize this transcript", "what did we decide on this call", "extract action items from this recording", "what's still unresolved from this meeting".
---

# Extracting Transcript Highlights

## Overview
Pulls decisions, action items, and open questions out of a meeting/call transcript into a markdown summary. Every item traces back to its source timestamp and a verbatim quote. Built for messy real-world transcripts — people float ideas that never get agreed on, walk back earlier statements, talk over each other.

## When to Use
- User shares a transcript file (`.docx`, `.txt`, `.vtt`, `.srt`) or pastes transcript text and asks to summarize it, extract decisions, pull action items, or find what's still unresolved.
- NOT for structured meeting notes someone already wrote by hand — this is for raw speaker-by-speaker transcripts.

## Workflow

1. **Normalize input to plain text.**
   - `.docx` → convert first (the Read tool cannot open binary docx): macOS `textutil -convert txt -stdout <file>`; fall back to `pandoc` or `docx2txt` if unavailable.
   - `.vtt` / `.srt` / `.txt` → read directly.
   - Don't assume one speaker/timestamp layout — Zoom, Teams, Otter, Fireflies, Read.ai all format `speaker + timestamp` differently. Read the converted text and infer the convention in use rather than regex-matching one fixed pattern.

2. **For long transcripts** (either condition alone triggers it: >45 min OR >8k words — don't require both), split into chunks and extract each separately (subagents in parallel where available), then merge and de-duplicate before final output. A long single-pass read dilutes attention and drops items. Cut chunks at topic transitions if they're identifiable from the discussion; otherwise use fixed ~20-minute windows. Never split mid-topic if you can tell where a topic starts/ends.

3. **Extract three categories.** Each item gets a stable ID (D1, D2… / A1… / Q1…) and a timestamp in the transcript's own label format (don't convert to seconds):
   - **Decisions** — tag `Confirmed` only if someone explicitly agreed to or closed it. Tag `Tentative` if it was floated, discussed, or met with enthusiasm but never explicitly agreed — including cases where a speaker later says "we haven't finalized this." Never upgrade tentative to confirmed based on tone alone. A hand-off or next step (e.g. "I'll send this to design," "I'll write a ticket for it") can itself be `Confirmed` as an Action Item even while the underlying design question it relates to stays `Tentative` as a Decision — don't conflate agreeing to figure something out later with agreeing on the answer.
   - **Action Items** — assign an owner ONLY when someone explicitly claims it ("I'll check X"). Otherwise `Unassigned`. Do not infer an owner from who was discussing the topic.
   - **Open Questions** — only count something as open if a direct question was posed AND never given a substantive answer. A trailing non-committal reply ("yeah, maybe," "yeah, yeah") does not count as an answer, but don't manufacture a question where no one actually asked one — a topic that was merely discussed and dropped is not an open question.
   - Consolidate recurring topics into one item at their first substantive mention. If status changes later (e.g., tentative → confirmed), update that same row's status in place and note the earlier float in its summary/quote — don't create a second row for the same topic.
   - The source transcript may be machine-transcribed and garbled in places. Quote it as-is; only add a bracketed `[likely word]` where the intended word is clearly inferable and the garbled text would otherwise be confusing. Never invent or smooth over meaning that isn't actually inferable.

4. **Write the output** using the template below. Ask the user for the save path each run unless a project instruction (e.g. a CLAUDE.md) already defines one — don't assume a destination.

5. **If publishing to Confluence**, follow [Publishing to Confluence](#publishing-to-confluence) so the page matches the markdown structure.

## Output Template

Section order is fixed. Omit **Related Sources** or **Notes & Context** only when there is nothing to put in them; the other sections always appear (write "None identified." in an empty table section rather than dropping it).

```markdown
# <Meeting Title> — Meeting Summary (<Mon D, YYYY>)

**Date:** <YYYY-MM-DD> | **Duration:** <as stated, e.g. 54m 29s or ~1h 24m>
**Participants:** <Full Name> (facilitator), <Full Name>, ...

## Related Sources
- **Transcript:** <file name or link>
- **Slide deck / sheet / recording:** <link, or "shown on screen; not attached">

## Executive Summary
<One sentence: purpose of the meeting.>

- **<Theme>:** <1–2 sentences.>
- **<Theme>:** <1–2 sentences.>
  - *<Sub-point, e.g. an account or example>:* <detail>
- **Open for follow-up:** <what is still unresolved>

*(Synthesis, not a sourced claim.)*

## Decisions
| ID | Status | Summary | Time | Quote |
|----|--------|---------|------|-------|
| **D1** | Confirmed | <What was decided; **bold** the key phrase.> | `mm:ss` | "..." — Full Name / "..." — Full Name |
| **D2** | Tentative | <...> *(caveat or later walk-back, with its own `mm:ss`)* | `mm:ss`, `mm:ss–mm:ss` | "..." — Full Name |

## Action Items
| ID | Owner | Task | Time | Quote |
|----|-------|------|------|-------|
| **A1** | Full Name | <Task; include any stated deadline with its date.> | `mm:ss` | "..." — Full Name |
| **A2** | Unassigned *(requested of Full Name; not claimed)* | <...> | `mm:ss` | "..." — Full Name |

## Open Questions
| ID | Raised By | Question | Time | Quote |
|----|-----------|----------|------|-------|
| **Q1** | Full Name | <Question; **bold** the subject.> *(what partial answer, if any, was given)* | `mm:ss` | "..." — Full Name |

## Notes & Context
- **<Topic, e.g. who does what today / resolved point / data mentioned>:** <detail with `mm:ss`>
- **<Account / entity specifics>:**
  - **<Name>:** <specifics captured in the discussion>

## Transcript Limitations & ASR Resolution Notes
- **Source quality:** <tool/format, length, how garbled; screen shares not captured, etc.>
- **Resolved abbreviations & ASR variants:**
  - **<ABBR>** (<Full name>): `<variant>`, `<variant>`
  - **Customers:** <Name> (`<variant>` / `<variant>`)
  - **People:** <Full Name> (`<variant>`)
- **Not resolved:** `<variant>` (<context, `mm:ss`>)
- **Extraction method:** <single pass, or N chunks merged>
```

### Formatting rules
- **Column order is deliberate:** substance first (status/owner/summary), timestamp and quote last — those exist only to trace back to source, not for scanning.
- **IDs** are bold (`**D1**`). **Timestamps** are in backticks, in the transcript's own format; ranges use an en dash (`` `33:49–34:41` ``), multiple times are comma-separated.
- **Speakers** are attributed by full name (`— Priya Patel`), not first name or role. Several quotes in one cell are separated by ` / `.
- **Status** is exactly `Confirmed` or `Tentative`. If a decision's approach is confirmed but its specific option is not, show both: `Confirmed approach` / `Tentative option`, and explain in the summary.
- **Annotations** (caveats, who was asked, partial answers, later walk-backs) go in italics in parentheses: `*(Priya later caveated at `37:51` that …)*`.
- **ASR fixes** in quotes use brackets right after the garbled word: `Lt. [LT]`, `seed [seat]`. Never bracket a guess that isn't clearly inferable.
- **Dates** in tasks are absolute (`Friday EOD (2026-12-04)`), not relative.

## Publishing to Confluence

When the user asks to publish the summary to Confluence, keep the same section order and map the markdown as follows (HTML body via the Atlassian connector; fetch its format guide first):

| Markdown element | Confluence element |
|---|---|
| Title line | Page title: `<Meeting Title> — Meeting Summary (<Mon D, YYYY>)` (don't repeat it as an H1 in the body) |
| Date / Duration / Participants | `panel-info` panel; date as `<time datetime="YYYY-MM-DD">`; participants as @mentions |
| Related Sources → Transcript | Uploaded transcript as an attachment (`media-inline`), recording as a block card. If you can't upload files, tell the user to attach the transcript themselves; don't paste the raw transcript into the page instead. |
| Status values | Status lozenges: `Confirmed` green, `Tentative` yellow, `data-status-style="bold"` |
| Owners who explicitly claimed a task | @mentions. `Unassigned` stays plain text. |
| Tables | `data-layout="wide"` by default (`full-width` if the user asks for wider). When updating an existing page, keep every cell's `data-colwidth` and the table layout exactly as fetched; the user may have resized them. |
| Transcript Limitations & ASR Resolution Notes | A collapsed expand (`<details data-breakout="wide">`) at the bottom of the page |

- **Mentions need real account IDs.** Look each person up with the user-lookup tool; if a lookup fails or is ambiguous, write the plain name. Never invent an ID. @mentions notify people, so tell the user who was mentioned.
- **Before updating an existing page**, fetch it and keep anything the user added or changed in Confluence (attachments, column widths, extra sections).
- **Ask for a reference page** if the user's space has an established summary format, and match that page over this default.

## Common Mistakes

| Mistake | Fix |
|---|---|
| Marking a floated idea "Confirmed" because everyone sounded positive | Require an explicit agreement/close statement |
| Guessing an action item owner from context | Leave "Unassigned" unless explicitly claimed |
| One row per every mention of a topic | Consolidate; new row only on status change |
| Treating the executive summary as a sourced claim | Label it synthesis; only table rows carry quotes/timestamps |
| First names or roles in quote attributions | Use full names (`— Alex Chen`) |
| Dropping an empty section | Keep the heading; write "None identified." |
| Overwriting a Confluence page the user has edited | Fetch it first; keep attachments, column widths and added sections |
