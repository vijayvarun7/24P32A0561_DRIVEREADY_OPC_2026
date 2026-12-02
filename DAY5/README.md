# Academic Research Paper Analyst (PDF RAG Notebook)

A Google Colab notebook that lets you upload a research-paper PDF and ask questions about it. It uses retrieval-augmented generation (RAG): the PDF is split into section-aware chunks, embedded into a FAISS index, and the most relevant chunks are sent to a Groq-hosted LLM, which answers only from that context and cites section and page.

The notebook was built and tested against `AI_Traffic_Management_Research_Paper.pdf`, a short conceptual paper on AI-based traffic congestion detection and adaptive signal control.

## How it works

```
PDF -> text per page (OCR fallback) -> sections -> chunks + metadata
    -> embeddings (all-MiniLM-L6-v2) -> FAISS index
    -> question -> retrieve top chunks (+ metadata boost) -> Groq LLM -> cited answer
```

| Step | Notebook cell | What happens |
|------|---------------|--------------|
| Setup | 1-2 | Installs dependencies and poppler |
| PDF extraction | 3 | PyMuPDF reads each page; Tesseract OCR is used if a page has no text layer. Returns `(page_number, text)` pairs |
| Chunking + metadata | 4 | Splits by section headings, then builds chunks with metadata |
| Embedding + index | 5 | Embeds chunks with `all-MiniLM-L6-v2` and stores them in a FAISS inner-product index |
| Retrieval + answering | 6 | Retrieves chunks, builds a labelled prompt, calls Groq (`openai/gpt-oss-20b`) |
| Chat loop | 7 | Interactive question prompt; type `exit` to stop |

Cell 0 is just a demo comparing two embedding models and is not needed for the pipeline.

## Chunking strategy

- Headings such as `1. Introduction` ... `10. Conclusion`, plus `Abstract` and `Document Note`, define section boundaries.
- Each section becomes one chunk. A section is split further only if it exceeds 1200 characters, and then only at bullet, paragraph or sentence boundaries, with up to 200 characters of overlap.
- The section label (for example `Section 5: Methodology`) is added to the text that gets embedded, but the clean text is what is shown to the model.

For the sample paper this gives 13 chunks, one per section including the title page.

## Metadata stored per chunk

| Field | Example |
|-------|---------|
| `chunk_id` | `5` |
| `source` | uploaded PDF file name |
| `section_number` | `"4"` (None for Abstract / Title Page) |
| `section_title` | `Proposed System Architecture` |
| `section_role` | `architecture` |
| `chunk_in_section` | `1/1` |
| `page_start`, `page_end` | `2`, `2` |
| `section_pages` | `1-2` |
| `content_type` | `prose`, `bullets` or `mixed` |
| `word_count`, `char_count` | `158`, `1059` |

Section roles: `title_page`, `abstract`, `introduction`, `problem`, `objectives`, `architecture`, `methodology`, `evaluation`, `contributions`, `limitations`, `future_work`, `conclusion`, `disclaimer`, `other`.

## Retrieval

- Every chunk is scored by cosine similarity (normalized embeddings).
- Question wording such as "limitations", "future", "methodology" or "metrics" adds a small boost (`0.08`) to chunks whose `section_role` matches.
- You can force a single section with a hard filter:

```python
ask_pdf("What are the challenges?", section_role="limitations")
```

- Each answer ends with a "Sources used" list showing section, page, chunk number and similarity score.

## Requirements

- Google Colab (the notebook uses `google.colab.files` for upload)
- A [Groq API key](https://console.groq.com) (entered at runtime via a password prompt, never stored in the notebook)
- Python packages installed by the notebook: `pymupdf`, `sentence-transformers`, `faiss-cpu`, `numpy`, `groq`, `pytesseract`, `pillow`, `easyocr`, `pdf2image`

## Usage

1. Open `task5.ipynb` in Google Colab.
2. Run the cells in order, from cell 1 down to cell 7.
3. In cell 3, upload your PDF when prompted.
4. In cell 6, paste your Groq API key.
5. In cell 7, ask questions, for example:
   - What research problem does this paper address?
   - What are the main objectives of the study?
   - Explain the methodology.
   - What limitations or future work are discussed?
   - Summarize the paper in simple language.

## Adapting to other PDFs

The section detector expects numbered headings in the form `N. Title` (title case, no trailing period) and the un-numbered headings `Abstract` and `Document Note`. For papers with a different layout, edit `HEADING_RE` and `SECTION_ROLES` in cell 4. If no headings match, the whole document falls into a single "Title Page" section and is split by size only.

## Known limitations

- The answer model is instructed to use only the PDF context, but LLM output should still be checked against the source.
- The sample paper is conceptual and reports no experimental results, so questions about "key findings" should return that fact rather than numbers.
- `max_tokens` is 500, so long answers may be cut off; raise it in `ask_pdf` if needed.
- Page numbers come from the PDF's own page order, not printed page labels.
- The index lives in memory and is rebuilt each session.
