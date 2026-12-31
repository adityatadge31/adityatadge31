[← Aditya Tadge](../README.md)

# Refinix

**Desktop beta** · Python · JavaScript · SQLite FTS5 · Ollama · llama.cpp

I wanted engineers to be able to question an internal report or review a code change without uploading their files. I designed the desktop app so a local model can propose work while a Python coordinator controls access to files.

## Can the reader check the citation?

An engineer has an inspection report and a procedure open. The report says an alarm triggered at 7.1 °C. Did the equipment behave as specified? The answer depends on whether the procedure says “at” or “above” the limit. The engineer needs both passages.

### How a question moves through Refinix

<picture><source media="(prefers-reduced-motion: reduce)" srcset="../media/refinix.svg"><img src="../media/refinix.gif" alt="Selected report, page extraction, SQLite keyword search, local inference, citation checks, then a desktop answer." width="100%"></picture>

[Still diagram](../media/refinix.svg) · [Open the animation](../media/refinix.gif)

### Keep the request small

I made the request the boundary for document access. The coordinator records the selected sources, extracts their pages and keeps a source ID with each passage. A document from a different request is outside this search.

### Choose what fits in the model

SQLite FTS5 searches the selected text for keywords. The coordinator takes turns drawing passages from matching sources, so a long report is less likely to crowd out the procedure. This works offline without a separate embedding model. The tradeoff is vocabulary. A differently worded question may miss the right page.

![Refinix running locally with a fictional pump inspection report.](../media/refinix-desktop.png)

Refinix running locally with a fictional pump inspection report.

### Check what a citation actually proves

The model drafts the answer. Python then checks each source ID and page number against the selected documents. If a reference points to a missing page, the interface can flag it. A valid reference tells the reader where to look. The reader still has to judge whether the passage supports the claim.

### A different rule for code

A file edit changes the workspace, so I designed a separate approval step. The user reviews the diff, the coordinator checks the original file and a backup is kept. Undo checks the current file again. If the user edited it after the AI change, their newer version stays in place.

## Follow the code

Try asking for a page that does not exist. The citation resolver checks both the source and its extracted pages before it accepts the reference.

[Repository](https://github.com/prachi-satbhai0741/Refinix) · [Passage search](https://github.com/prachi-satbhai0741/Refinix/blob/9ffce75e915424de64f907b10e27c3496ab1620f/backend/coordinator/retrieval.py#L209-L279) · [Citation checks](https://github.com/prachi-satbhai0741/Refinix/blob/9ffce75e915424de64f907b10e27c3496ab1620f/backend/coordinator/retrieval.py#L280-L314) · [Apply and undo](https://github.com/prachi-satbhai0741/Refinix/blob/5bfa0e6e0bf042e39d1541b8fb353e0cccc1bcb5/backend/coordinator/code_service.py#L969-L1155)

---

[Back to selected work](../README.md#selected-work) · [Portfolio](https://adityatadge31.github.io/)
