# Changelog

## 3.0.8 — 2026-12-08

- Accept the prefilled Jira issue key as the required activity description when starting a timer. Keep the issue tag and preserve any additional comment.
- Fit classic subtask tables to the available width and retain horizontal scrolling for narrow panes.

## 3.0.7 — 2026-12-04

- In the optional classic view, align issue detail fields and use consistent text sizes and column spacing. Keep the epic icon before its key and move the parent link below the label when space is tight.
- Add subtle borders around the description and the activity feed, with a shaded header for each comment.

## 3.0.6 — 2026-12-04

- In classic appearance, expand long descriptions and subtask lists by default, preserve manual collapse, and visually group comments. Preserve native subtask cell dimensions and remove the fade over the last visible priority.
- For incomplete Jira mappings, offer the validated last project/service pair supplied by MOCO for the same ticket.

## 3.0.5 — 2026-12-04

- Compact the issue details sidebar, including field rows, status controls and collapsible sections, when classic appearance is enabled. Narrow panes keep labels above the values.

## 3.0.4 — 2026-12-04

- Add an optional classic Jira appearance with classic colors and compact issue rows. The profile-local switch is off by default and updates open Jira tabs.

## 3.0.3 — 2026-12-04

- Recognize Jira Cloud ticket URLs under `/jira/browse/KEY` alongside existing `/browse/KEY` links, including comments and query parameters.
- Offer all available numeric Jira custom fields by name and ID in settings, with a reload button and manual fallback.
- Preserve the saved field ID and retain conservative automatic detection of a uniquely named numeric MOCO field.
- No additional permissions; no changes to Jira fields or automatic bookings.

## 3.0.2 — 2026-10-26

- Separate page roots, CSS classes and click handling from the original MOCO extension so neither eye or time dialog replaces the other.
- Position the AB3 eye above a visible original eye; keep bottom-right placement when used alone.
- Read timer status immediately when a Jira page loads, retaining the existing visible-tab refreshes.
- Preserve existing configuration, permissions and explicit booking controls.
- Clarify private publisher details and DE/EN instructions for parallel comparison.

## 3.0.1 candidate — 2026-10-23

- Original AB3 eye: yellow ready, red with recording dot while tracking, grey disconnected/unreachable.
- Matching toolbar, ticket button, dialog header and error graphics, with accessible status labels and setup legend.
- Read-only status refresh on visible Jira tabs every 30 seconds and on visibility return.
- Serialize indicator updates and invalidate reads after account/site changes; reset old per-tab icons on disconnect.
- Production build and installed-browser validation remain separate checks; no automatic time booking.

## 3.0.0 candidate — 2026-10-23

- Public multi-agency Jira-focused fork, original connector branding, DE/EN documentation.
- Explicit Epic/project, Task/service and inherited Subtask mapping with manual fallback.
- Toolbar-based Jira origin and unique numeric MOCO field discovery; isolated settings overlay.
- Personal credentials local only; exact optional domain grants and dynamic injection.
- Sender-tab, current-ticket, request-generation and connection-revision checks.
- Timeouts, visible start/stop errors, duplicate-start protection, no automatic write retries.
- Compatible dependency security updates, pinned-action CI, security reporting policy.
- Installed-Chrome live booking acceptance remains open; this entry is not a Store release announcement.

Based on upstream 2.19.0, commit 1254670424556d359ffe7748e35338ab18c8e23f. Upstream authors retain their original MIT copyright.
