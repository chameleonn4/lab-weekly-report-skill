# Report Images

## Find and propose useful visuals

- Review the confirmed work once before drafting. Look for an interface or demo screenshot, a workflow or architecture with multiple steps, a setup worth showing, or a comparison, trend, or result that is easier to read visually. For a candidate, name the visual and the specific thing it would help the audience see. A concrete readability benefit is enough to suggest it. Include each item's best visual when shortlisting, and keep decorative filler out of the shortlist.
- As part of an existing confirmation round, offer the strongest 1–3 unresolved candidates together in one short prompt. Offer the applicable choices for each candidate, such as `我提供` for a real screenshot, `生成示意图` for a conceptual illustration, `用已确认的数据画图` for a comparison, and `跳过`. Make `全部不配图` or `只配第 1 项` a complete reply. Example prompt: `这周建议两处配图。① Dify 工作流截图，方便看分支和模型节点。② Cordis 架构示意图，方便看各环节怎么接。你可以回「1 我提供，2 生成」或「全部不配图」。`
- Respect an explicit choice for the full report or a specific item. An image the author explicitly asked to include is already selected. If they decline, continue with the draft and leave the declined visuals out. Keep the decision in the conversation. If they give no image instruction in their reply, proceed with the visuals they already approved and skip the rest. If the scan finds no useful candidate, omit the prompt.

## Place approved visuals

1. If the author provides an image, use the supplied file as-is unless they ask for edits. Preserve its meaning and place it directly below that item's fields in the HTML. Embed the approved bytes in the HTML; do not deliver a separate image asset.
2. If the author chooses AI generation, create one image for that item using the built-in image-generation tool when available. Base it on confirmed content, do not invent measurements, UI details, people, results, or data. Prefer a clear explanatory illustration or diagram; if it is illustrative rather than a faithful record, label it `示意图`. Embed the final image in the HTML and inspect its rendered placement. Ask for a correction or omit it if it misrepresents the work.
3. Build a chart from confirmed data when the author chooses that option, keeping units and comparison labels legible. Show proposed image placement and any approved caption in the complete report draft for approval. Keep images below the corresponding item's fields and do not let them split or displace the required field blocks. Record a caption only when useful and approved.

If image generation is unavailable, explain that limitation and ask whether the author wants to provide an image or proceed without one. Do not silently switch to an API or another generation method.

Images illustrate the report; they are not evidence. Keep evidence in the `证据` field as a verifiable file, test result, commit, source, or author-provided reference. Do not put text-heavy factual claims into generated images; keep report wording as selectable HTML text.
