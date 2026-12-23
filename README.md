# RAG over my data engineering notes
 
A small end-to-end Retrieval-Augmented Generation (RAG) project. It answers questions about a set of data engineering notes (star schema, dbt, SQL joins, ETL vs ELT, SCD, and more), shows which note each answer came from, and says "I don't know" when the notes do not contain the answer.
 
This is a learning project, not a production system. I built it step by step to understand each part of RAG, and I measured it with a test set instead of only trying a few questions by hand.
 
## How it works
 
```mermaid
flowchart LR
  A[Notes .md files] --> B[Sentence-based chunking]
  B --> C[Embeddings: all-MiniLM-L6-v2]
  C --> D[(Chroma vector store)]
  Q[Question] --> E[Embed the question]
  E --> D
  D --> F[Top 3 chunks]
  F --> G[Prompt with context + Gemini]
  G --> H[Answer + sources]
```
 
1. **Load** the notes from `data/notes/`.
2. **Chunk** each note by sentences (about 50 words per chunk, 1 sentence of overlap).
3. **Embed** every chunk with `sentence-transformers` (`all-MiniLM-L6-v2`, 384 dimensions).
4. **Store** the chunks, vectors and metadata (source file, chunk number) in Chroma.
5. **Retrieve** the 3 closest chunks to the question (cosine distance).
6. **Generate** an answer with Gemini. The prompt tells the model to use only the retrieved context and to say "I don't know based on the notes." if the answer is not there.
 
## Project structure
 
```
rag-data-engineering-notes/
├─ data/notes/          # the notes (one topic per file)
├─ notebooks/           # the full pipeline in a notebook
├─ eval_results.json    # results of the evaluation run
├─ requirements.txt
├─ .env.example         # shows which environment variable is needed
└─ README.md
```
 
The notes in `data/notes/` are sample notes written for this project.
 
## Run it yourself
 
```bash
python -m venv .venv
.venv\Scripts\activate          # Windows (on Mac/Linux: source .venv/bin/activate)
pip install -r requirements.txt
```
 
1. Get a Gemini API key from Google AI Studio.
2. Copy `.env.example` to `.env` and put your key in it. `.env` is in `.gitignore`, so it is never committed.
3. Run `jupyter notebook` and open the notebook in `notebooks/`. Run the cells from top to bottom.
 
The vector store (`chroma_db/`) is created when you run the notebook and is not committed.
 
## Evaluation
 
I wrote a test set of 21 questions and ran it through the whole pipeline:
 
- 15 questions whose answer is in the notes (including questions that use different words than the notes, and questions that combine two notes)
- 6 questions whose answer is **not** in the notes (for example "What is SCD Type 4?"), to check that the model does not make things up
 
Retrieval metrics (is the right note found?):
 
| Metric | Result |
|---|---|
| Right note is the top-1 result | 14 / 15 |
| Right note is in the top-3 results | 15 / 15 |
 
Answer quality was judged by me by reading each answer against the notes.
Out-of-notes questions answered with "I don't know": 6 / 6.
 
### Chunking experiment
 
Early on, one answer was wrong: for "How can I keep all the rows from the right table?" the model said "use a JOIN" instead of "RIGHT JOIN". Printing the retrieved chunks showed why: the chunk started in the middle of the sentence ("JOIN returns all rows from the right table..."), and the words "A RIGHT" had been cut off into the previous chunk. Chunking by a fixed number of words splits sentences.
 
| Chunking | Top-1 | Top-3 | "RIGHT JOIN" question |
|---|---|---|---|
| 30 words, 10 overlap | 9 / 9 | 9 / 9 | wrong in one run ("JOIN"), correct in another |
| 60 words, 20 overlap | 8 / 9 | 9 / 9 | wrong ("JOIN") |
| Sentence-based (final) | 9 / 9 | 9 / 9 | correct |
 
These numbers come from the first 13 questions of the test set (9 of them with an expected source). Bigger chunks did not fix the problem and made top-1 worse. Keeping whole sentences together did.
 
### What I learned from the failures
 
- **Prompt wording matters in both directions.** With a strict "use ONLY the context" prompt, the model answered "I don't know" for a question that used "checks" while the note said "tests". Adding "match by meaning, not exact words" fixed it, and I re-ran the whole test set to make sure the model still refused the out-of-notes questions (regression check).
- **A retrieval miss can be hidden by `top_k`.** For "How do I report on what a customer's city looked like last year?" the top-1 chunk was from the wrong note. The right note was in the top 3, so the answer was still correct.
- **Retrieval always returns something**, even when the question is unrelated to the notes. The "I don't know" behaviour comes from the prompt, not from retrieval.
 
## Example questions
 
**Q:** What is a fact table?
**A:** A fact table is a central table in a star schema that stores measurable values (measures) such as sales amount and quantity, and connects to each dimension table through foreign keys. *(source: star_schema.md)*
 
**Q:** How do I report on what a customer's city looked like last year?
**A:** Use a Type 2 slowly changing dimension, which keeps full history using a new row, start and end dates, and a current-record flag. *(source: slowly_changing_dimensions.md)*
 
**Q:** What is SCD Type 4?
**A:** I don't know based on the notes. *(the notes only cover Types 1, 2 and 3)*
 
## Limitations
 
- Small corpus: 9 short notes. Retrieval is much easier here than with hundreds of documents.
- Small test set. Some of the harder questions were written by me after reading the notes, so they are cleaner than real user questions would be.
- Answers from the LLM can change between runs. Retrieval results are stable; generated text is not.
- "I don't know" depends on the prompt and is not guaranteed.
- The free Gemini tier is sometimes overloaded (503) or rate-limited (429). The code retries and falls back to other Gemini models, but runs can be slow.
- Notes are in English only. No API, no incremental indexing, no authentication.
 
## Next steps
 
- Try reranking, query rewriting or hybrid (keyword + vector) search to fix the retrieval miss above.
- Larger corpus and a larger test set with questions written by someone else.
- Add citations inside the answer text, not only a source list.
- Wrap the pipeline in a small API (FastAPI) and add incremental indexing.
 
## Tech
 
Python, sentence-transformers, Chroma, Gemini API (`google-genai`), Jupyter.
 