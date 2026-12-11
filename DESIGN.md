# English Family design foundation, version 2

English Road follows the English Ladder editorial style, using the family design guide and the live English Ladder homepage and grammar page inspected on December 11, 2026. The current reference is its compact navy masthead, cream canvas, gold accents, rounded feature panels, and a mix of bold sans-serif and serif display headings. English Road uses an evergreen counterpart and keeps its distinct assessment and practice flows.

`family.css` is the common foundation for Home, Level Check, Practice, and their reports. Load it before the relevant page stylesheet (`hub.css`, `styles.css`, or `practice.css`). It contains the neutral palette, system font stack, header, spacing, controls, answer states, focus treatment, and basic print rules. Page styles contain only the layout and components particular to each tool.

| Role | Shared value |
| --- | --- |
| Canvas / surface | `#FAF9F6` / `#FFFFFF` |
| Text / secondary text | `#20242B` / `#555E6B` |
| Divider / control edge | `#D4DCD5` / `#6C7A70` |
| Typeface | Avenir Next, Segoe UI, Arial, sans-serif |
| Feature display type | Georgia, Times New Roman, serif |
| Masthead / feature panel | `#203B31` with `#F9F7EF` text |
| Warm accent / supporting panel | `#F3CF95` / `#F4ECDF` |
| Outer width / question width | 1200 px / up to 760 px |
| Side padding | 32 px desktop / 20 px mobile |
| Spacing scale | 4, 8, 12, 16, 24, 32, 48, 64 px |
| Primary button / answer option | At least 46 px / 52 px high |
| Focus | 3 px primary-color outline, 4 px separation; gold on dark panels |

English Road uses `#315B45` for primary actions, `#203D2E` on hover, and `#EAF0E7` for unchecked selections and supporting panels. The optional `[data-family-theme="ladder"]` setting documents the blue counterparts (`#234DEB`, `#193CC2`, `#EDF1FF`, with `#193346` for the masthead). This repository does not deploy English Ladder or change its stylesheet. Coordinate future shared changes deliberately across the two repositories rather than assuming they share a deployed file.

The full-width sticky header aligns its content with the 1200-pixel page shell. It is 57 CSS pixels high on desktop and 53 pixels on small screens at the default text size. Navigation switches to the compact Menu button at 820 pixels. Keep that breakpoint in sync in `family.css` and `site-header.js`; enlarged text can increase the measured header height. Keyboard focus and question scrolling use the actual header height.

On the homepage, the assessment card uses a dark green panel, a gold top edge and button, and a serif heading. Practice uses a light sage panel. Topic links form an editorial grid, and study guidance uses warm cream panels. Quiz questions stay on white cards with clear answer states; reports use pale green supporting cards. Headings and navigation share English Ladder's slightly open letter spacing. The missing-page screen uses the same header and typography.

The existing green ER favicon is reused as the compact brand mark. No new image, image service, or web font dependency is required. Large illustrated title banners remain as legacy assets but are no longer used in page headers.

## Behavior to preserve

The audit implementation supersedes the first design release’s scoring and storage behavior:

- Display observed performance and small-sample cautions. Do not restore unvalidated confidence percentages, examination conversions, or measured CEFR claims.
- Draw both tools from the same balanced bank and explanation engine. Practice bands describe content, not certified learner ability. Every topic in every practice band must have at least five active items.
- Keep native radio controls, clear focus, locked checked answers, and explicit correct/incorrect feedback. Keep feedback stationary; scroll the new question into view when Next is chosen.
- New Level Checks show a report after 25 questions and offer an extension to 50; legacy 100-question saves remain resumable; mixed Practice has 25; focused Practice can be shorter. Both tools show truthful saving status, offer an always-visible Delete my data button, and can resume compatible browser-saved attempts.
- Ask before replacing unfinished attempts. Make obsolete/corrupt data notices visible and clear old incompatible data without offering downloads.
- Show fully written AI prompts at the assessment report checkpoint and directly before completed practice reviews, including the learner’s choices. Provide topic/item focus and targeted follow-up questions. Copying writes to the clipboard only.
- Report topic links carry a practice band and topic, without individual answers. English Ladder links are broad reading-track suggestions with no personal data in the URL.
- Load question text on demand in verified topic/band files; keep saved progress intact when a download fails. Loading failures offer recovery and never silently leave a permanent disabled button.

## Verification

Use the checks in README.md and `node scripts/check.cjs`. Browser verification covers complete sessions, mobile Next positioning, narrow widths, save/restore/failure states, loading errors, translated language metadata, focused topic sets, clipboard, and screenshots. Accessibility scans supplement manual checks; they do not prove complete accessibility.

Use `output/playwright/` for local screenshots. The shared social card is a browser capture of the updated homepage, not generated artwork. The existing legacy banner files are no longer referenced by active page metadata.

The mobile navigation remains a native link list, with Escape and outside-click dismissal. Without JavaScript, the links remain visible.

## December 2026 verification

- Compared the live [English Ladder homepage](https://englishladder.com/) and [grammar page](https://englishladder.com/grammar.html), including their current `editorial.css` and `site.css`.
- Checked Home, Practice, Level Check, About, and the missing-page screen at 320 pixels; the homepage and completed report at 390 pixels; the homepage menu at 768 pixels; and the homepage, question view, and report at desktop width.
- Checked Menu open/Escape dismissal, focused topic selection, answer feedback, Next-question focus below the sticky header, and a complete 25-question assessment with its report and AI study controls. Browser console showed no warnings or errors during these checks.
- All automated question-bank, saved-progress, loading, and SEO checks passed. The primary button contrast is 7.74:1; header text is 11.31:1; gold on evergreen is 8.18:1. Secondary text on the pale green and cream panels exceeds 5.6:1. These checks do not replace a full accessibility audit.
- No new fonts, images, dependencies, or paid services were added. Question content, scoring, and saved-progress formats were not changed.
