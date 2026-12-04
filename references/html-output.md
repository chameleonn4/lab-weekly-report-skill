# HTML Output

Create one self-contained weekly-report presentation in `YYYY-MM-DD-Author-周报.html`. The author-approved wording is the content source of truth. Do not create Markdown, PDF, DOCX, or separate image/source-asset deliverables. Ask once for the output directory and never overwrite an existing report.

## Presentation style

- Follow the visual language of the user's approved ACE presentation: near-black graphite background (`#090a0b`), warm light text (`#f4f3f1`), muted gray secondary text, and restrained red emphasis (`#ee3546`). Use thin dividers, restrained gradients, and compact navigation.
- Provide a consistent top navigation, current-section indication, progress and slide count, previous/next controls, a contents dialog, and fullscreen control. Support keyboard navigation and touch swipes. Provide visible labels and focus states; respect reduced-motion preferences.
- Present the report as a short opening summary/index followed by the verified work, Gantt progress, and other applicable sections. Keep each work item's heading with its first field. Give each required field its own visually distinct block. When an item does not fit legibly, continue it on a titled follow-up slide; preserve its wording and field order.
- Keep the weekly report focused on the author's work. Reuse the ACE presentation's visual system, not its unrelated ACE explanatory content. Do not add unsupported interpretations, claims, slogans, or decorative illustrations.

## Projection layout

- In desktop normal and fullscreen modes, give the active slide the full available viewport width and place it directly below the navigation. Derive width from the viewport. Fixed aspect ratios and height-derived widths cause side gutters on wide screens. Keep side padding in the 2–4% range per side as a starting point and keep main content regions at least 92% of the slide width at desktop evaluation sizes.
- On a 1280 × 720 projector, use at least 24 CSS px for body text and field labels and 22 CSS px for table headers and cells, including dense slides. Measure effective on-screen sizes after any scaling. At wider sizes, increase body and table text where the layout supports it. Keep supporting evidence legible and use the actual readable rendered size on mobile.
- Use available width for tables, images, and independent field blocks. A two-column grid can be useful for distinct fields when their row-by-row reading order still follows the approved order. Keep fields grouped, give table rows comfortable vertical padding, and put the footer shortly after the content. Use any remaining height to give text and approved images more room. For dense work, wrap text and continue on a titled slide when needed to meet the readability floors and avoid clipping. Narrow screens use a single-column scrollable layout.

## Choose a layout that fits the content

- Start with how the audience will read the page. Use one item per row for short ordered lists and contents pages, including a list of five entries. Give numbers a consistent measure and align titles on a shared left edge. Use multiple columns when the content benefits from side-by-side comparison, independent groups, or a list that would otherwise overflow at readable sizes. Preserve the reading order when the viewport changes.
- Give sparse pages their own type and spacing. At the actual display size, compare the title, body, and secondary text, then tune the type scale, line height, and row or group padding to the amount of content. A short contents page can use larger entries and taller rows across the full content width. Keep related elements close, keep repeated rows regular, and scale comfortably down on mobile. Use deliberate breathing room around groups and compact spacing between a group and its footer.

## Single-file and offline behavior

- Inline all CSS and JavaScript. Do not load fonts, scripts, stylesheets, images, charts, or libraries from a CDN or remote host. Use system font stacks.
- Embed each author-approved image, chart, or source file that should be available from the report. Use data URLs or an inline payload and create download links at runtime when appropriate. Preserve the exact approved file bytes and a useful filename for downloads. Do not emit sidecar assets.
- Do not embed every discovered source file by default. Embed only items selected/approved for the report or explicitly made available as report downloads. Keep evidence references visible in the relevant `证据` field even when a source file is also downloadable.
- Avoid making unapproved local machine paths appear to be portable links. Show them as text, or embed an approved file and provide a working download.
- Keep report copy separate from interface text in implementation so all authored content can be checked for completeness. Interface-only labels may include navigation, slide numbers, controls, and download action labels; they must not rewrite report wording.

## Verify

1. Confirm that the saved filename uses the generation date and confirmed author name. If it already exists, choose another name or ask the author; never overwrite it.
2. Compare the visible report content and field order against the approved draft. Confirm all approved wording, evidence, links, images, and placements are present. The HTML is the only delivered file.
3. Open the final file in a local browser with network access disabled or monitor requests. Confirm it works from `file:` without remote dependencies.
4. Render the saved HTML offline in a real browser. Inspect every slide at 1280 × 720 in fullscreen (or the agreed projector size), at a wide desktop size in normal mode (e.g. 1920 × 1080 or the user's actual size), and at a narrow viewport (e.g. 390 × 844). Inspect screenshots of the rendered pages as well as element geometry. Record slide and content widths, minimum rendered body and table font sizes, and any clipping or horizontal overflow. Review each visible page for reading order, title-to-body hierarchy, comfortable line and row spacing, and the share of the usable frame occupied by the main content. A sparse contents page compressed into parallel columns, rows packed under the title, or a prominent empty band that could be reduced by increasing type or spacing are rework triggers even when overflow is zero. Check actual Chinese glyphs, table rows, image containment, and separate field blocks. Fix affected slides and rerun the checks before delivery.
5. Exercise previous/next, keyboard, touch navigation where available, contents jump, fullscreen, and any embedded-file downloads. In the delivery message, identify the sizes actually checked and disclose checks that could not be performed. Deliver the HTML as the only report file and keep verification screenshots or logs temporary.
