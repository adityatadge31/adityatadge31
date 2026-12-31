[← Aditya Tadge](../README.md)

# LipiSutra

**Open source** · JavaScript · React · Gemini · Firebase Storage · Firestore

A plausible word in a torn manuscript can be mistaken for historical evidence. I designed the path from scan to archive so a historian can see what the model read, what it inferred and what a reviewer changed.

## Which words survived on the page?

A faded word and a hole in the paper look similar in a finished transcript. They need different treatment. I designed the review workflow around that distinction.

### From a scan to a verified archive entry

<picture><source media="(prefers-reduced-motion: reduce)" srcset="../media/lipisutra.svg"><img src="../media/lipisutra.gif" alt="A scan goes through a condition check, literal transcription or marked reconstruction, historian review, a Firestore transaction and the verified archive." width="100%"></picture>

[Still diagram](../media/lipisutra.svg) · [Open the animation](../media/lipisutra.gif)

### Route by condition

A first model call checks the physical condition of the scan. Clear pages go to literal transcription. A damaged page gets a separate prompt that marks partially legible words and missing passages differently. The model can make a mistake at this stage, which is why a human review follows.

### Show the uncertainty

The React reader displays the marked text alongside the source material. A historian can inspect the scan, compare the proposed reading and correct individual fields. The output of the model remains available after the review.

> For example, imagine the fictional line “The grant was recorded in May.” If traces of the last word remain, the model can mark “May” as a prediction. If that part of the page is gone, the same word is a reconstruction. A reviewer sees which claim the model is making.

### Keep both readings

I put the verification and the correction record in one Firestore transaction. It reads the current document again before writing. When two reviewers open the same scan, the second save cannot silently replace a completed review.

### Decide what reaches the archive

The archive query filters for verified records. Keeping the original output with the correction lets a reviewer inspect how a reading changed even after the accepted version enters the public collection.

## Follow the code

Compare the analysis prompt with the review transaction and the archive filter. Each step answers a different question about what the reader is allowed to conclude.

[Repository](https://github.com/vedantsur09/LipiSutra-Live) · [Analysis logic](https://github.com/vedantsur09/LipiSutra-Live/blob/a4f7d1a6a32f94f5a5f2cd72e7bd91e79a166976/api/_lib/analyzePipeline.js#L93-L142) · [Review transaction](https://github.com/vedantsur09/LipiSutra-Live/blob/a4f7d1a6a32f94f5a5f2cd72e7bd91e79a166976/src/components/HistorianView.jsx#L205-L239) · [Archive filter](https://github.com/vedantsur09/LipiSutra-Live/blob/19ac88461288ed028279416c1862076033f0d217/src/components/ArchivesView.jsx#L50-L71)

---

[Back to selected work](../README.md#selected-work) · [Portfolio](https://adityatadge31.github.io/)
