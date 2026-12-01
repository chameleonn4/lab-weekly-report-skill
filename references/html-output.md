# HTML Output

Create one self-contained weekly-report presentation in `YYYY-MM-DD-Author-周报.html`. The author-approved wording is the content source of truth. Do not create Markdown, PDF, DOCX, or separate image/source-asset deliverables. Ask once for the output directory and never overwrite an existing report.

## Presentation style

- Follow the visual language of the user's approved ACE presentation: a 16:10 slide canvas, near-black graphite background (`#090a0b`), warm light text (`#f4f3f1`), muted gray secondary text, and restrained red emphasis (`#ee3546`). Use thin dividers, restrained gradients, and compact navigation.
- Provide a consistent top navigation, current-section indication, progress and slide count, previous/next controls, a contents dialog, and fullscreen control. Support keyboard navigation and touch swipes. Provide visible labels and focus states; respect reduced-motion preferences.
- Present the report as a short opening summary/index followed by the verified work, Gantt progress, and other applicable sections. Keep each work item's heading with its first field. Give each required field its own visually distinct block. When an item does not fit legibly, continue it on a titled follow-up slide; preserve its wording and field order.
- Keep the weekly report focused on the author's work. Reuse the ACE presentation's visual system, not its unrelated ACE explanatory content. Do not add unsupported interpretations, claims, slogans, or decorative illustrations.

## Projection layout

- Fit a fixed 16:10 canvas to the available desktop viewport in normal and fullscreen modes. Reserve space outside the slide for navigation and letterboxing. Use a flowing, scrollable layout on narrow screens so text stays legible and controls remain touch-operable.
- Use 24 CSS px for body text and field labels and 22 CSS px for table headers and cells as starting points, checked at the rendered fullscreen size on a 1280 × 720 viewport or the author's target projector size. Check the effective size after any scaling. Treat these as readability targets and use the visual check to guide larger type where space allows. Keep essential evidence readable too.
- Tune each slide's type, spacing, and content allocation according to its density. For sparse work slides, enlarge the text, give approved visuals more room, or rebalance adjacent content at field boundaries. Keep fields in order. Keep the footer compact with a consistent gap, and keep related blocks grouped. Avoid stretching the content column or pushing the footer down with auto margins when that creates a large empty band. Purposeful whitespace on title or section slides is fine.
- On dense slides, reclaim space from decorative chrome and excess padding, wrap long evidence and table cells, and let rows grow. Continue content onto a titled slide when necessary for readability. For a layout revision, keep the approved wording, field order, and placements. Preserve an agreed slide count where it fits legibly, and flag any needed pagination change if the author explicitly fixed the count.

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
4. Inspect every slide at projector resolution in fullscreen (use 1280 × 720 if unspecified), at a second desktop size in normal mode, and at a narrow mobile viewport. Check body and table text at the actual rendered size, intact Chinese glyphs, separate field blocks, and avoidable blank areas below or between content blocks. Check long text, tables, and images for overflow, clipping, or overlap, including scroll-only content on projection slides. Adjust type, spacing, or pagination and recheck affected slides. Test previous/next, keyboard and touch navigation where available, contents navigation, fullscreen, and each embedded-file download.
5. If browser rendering or interaction checks are unavailable, disclose what could not be verified. Do not substitute Markdown/PDF or claim the single-file report is fully checked.
