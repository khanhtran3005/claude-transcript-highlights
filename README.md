# claude-transcript-highlights

A Claude Code plugin that extracts **decisions**, **action items**, and **open questions** from meeting/call transcripts into a markdown summary — each item traceable back to its source timestamp and a verbatim quote.

Handles `.docx`, `.txt`, `.vtt`, and `.srt` transcripts (Zoom, Teams, Otter, Fireflies, Read.ai, etc. — the skill infers whichever speaker/timestamp convention is in use rather than assuming one fixed layout).

## What it does

- **Header & Related Sources** — date, duration, participants, links to transcript/deck/recording
- **Executive summary** — one-line purpose plus themed bullets, labelled as synthesis
- **Decisions** — tagged `Confirmed` (explicitly agreed/closed) vs. `Tentative` (floated, discussed, never ratified)
- **Action Items** — owner assigned only when explicitly claimed, otherwise `Unassigned`
- **Open Questions** — raised, never answered
- **Notes & Context** and **Transcript Limitations & ASR Resolution Notes** — account specifics, resolved/unresolved garbled terms
- Optional **Confluence publishing** with the same structure (info panel, status lozenges, @mentions for claimed owners, collapsible limitations section)
- Long transcripts (45+ min) are automatically chunked and merged so items aren't lost to attention dilution over a long single-pass read

## Example Output

Run against a ~40-minute product sync recording (fictional example, trimmed here to a few representative rows — a real run covers the entire transcript):

```markdown
# Weekly Product Sync — Meeting Summary (Aug 3, 2026)

**Date:** 2026-08-03 | **Duration:** 41m 12s
**Participants:** Alex Chen (facilitator), Priya Patel, Sam Rivera

## Related Sources
- **Transcript:** product-sync-2026-08-03.vtt

## Executive Summary
Review of the sign-up flow redesign ahead of next sprint.

- **Verification:** the team agreed to drop phone-number verification in favor of email-only, cutting a known drop-off point.
- **Tutorial overlay:** discussed at length but not finalized; the group wants funnel data first.
- **Open for follow-up:** instrument the sign-up funnel and draft a concrete overlay proposal.

*(Synthesis, not a sourced claim.)*

## Decisions
| ID | Status | Summary | Time | Quote |
|----|--------|---------|------|-------|
| **D1** | Confirmed | Drop **phone-number verification** from sign-up; keep email-only verification. | `12:04` | "Yeah, let's just cut it, we don't need both." — Priya Patel |
| **D2** | Tentative | Add an interactive **tutorial overlay** for first-time users. | `24:37` | "I think we should try an overlay, but let's see the data first." — Alex Chen |

## Action Items
| ID | Owner | Task | Time | Quote |
|----|-------|------|------|-------|
| **A1** | Priya Patel | Instrument funnel events to measure where users drop off during sign-up. | `31:15` | "I'll get the events added this week so we have real numbers." — Priya Patel |
| **A2** | Unassigned | Draft a concrete proposal for the tutorial overlay's content and design. | `26:02` | "Someone should sketch out what this overlay actually looks like." — Alex Chen |

## Open Questions
| ID | Raised By | Question | Time | Quote |
|----|-----------|----------|------|-------|
| **Q1** | Alex Chen | Should the tutorial overlay be **skippable**, and would that skew funnel metrics? | `27:48` | "If people can skip it, does that mess with how we read the funnel?" — Alex Chen |

## Transcript Limitations & ASR Resolution Notes
- **Source quality:** Zoom VTT, mostly clean.
- **Not resolved:** none.
- **Extraction method:** single pass.
```

Notice `D1` is `Confirmed` (explicit agreement in the transcript) while `D2` is `Tentative` (proposed, discussed, never explicitly ratified) — and `A2` has no owner because no one claimed it. That distinction is the point of the skill: it won't tell you something was decided or assigned unless the transcript actually says so.

## Install

From within Claude Code, first add the marketplace:
```
/plugin marketplace add khanhtran3005/claude-transcript-highlights
```

Then install the plugin:
```
/plugin install claude-transcript-highlights@claude-transcript-highlights
```

## Usage

Just hand Claude a transcript and ask for a summary, e.g.:

> "Summarize this transcript and pull out the action items: ./sprint-review.docx"

The skill will ask where to save the resulting markdown file (unless a project CLAUDE.md already defines the location).

## License

MIT
