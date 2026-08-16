# German Biography Generator

A Streamlit app that turns a long interview transcript (`.docx`) into a
short biography in German, using a hosted large language model.

This was built as an academic project (Master's-level coursework, Applied
Data Science and Analytics). It's a working prototype, not a
production system — see [Limitations](#limitations) below for an honest
account of what it doesn't do yet.

## Overview

Researchers working with oral-history or life-story interviews often need
a short, readable biography distilled from a much longer transcript.
Writing that up by hand is slow, and there is comparatively little
German-language tooling for this kind of summarization. This project
automates the first draft: upload a transcript, get back a short German
biography.

## Problem

Manual biography writing from lengthy interview transcripts is
time-consuming, and general-purpose summarization tools are mostly built
and tuned for English. There isn't much off-the-shelf German-language
tooling aimed specifically at turning an interview into a biography rather
than a generic summary.

## Objective

Build a working end-to-end pipeline that takes a German-language interview
transcript and produces a short (under ~600-word) biography, accessible
through a simple web interface, without requiring the user to run any code.

## Approach

The core problem is that interview transcripts are far longer than a
single LLM call can handle in context. The pipeline handles this with an
iterative chunk-and-recompress loop:

1. Extract raw text from the uploaded `.docx` (`python-docx`).
2. Split the text into ~1,000-word chunks.
3. Send each chunk to a hosted LLM (Mistral-7B-Instruct-v0.2, via
   TogetherAI's API through LangChain) with a German-language
   summarization prompt.
4. Concatenate the chunk summaries. If the combined result is still long
   (>600 words), repeat the chunk-and-summarize loop on the summary
   itself, until it's short enough.
5. Send the final, compact summary through a second prompt asking the
   model to write it up as a biography in German.
6. Trim any incomplete trailing sentence from the model's output (a simple
   `rfind('.')` cutoff).
7. Display the result in the Streamlit UI and offer it as a downloadable
   `.docx`.

This is prompt-engineered use of a third-party hosted LLM — there is no
custom-trained or fine-tuned model in this project. Before settling on this
approach, several alternatives were explored and compared (see
[`exploration/`](exploration/)): running LLaMA-2 (7B and 70B) locally via
Hugging Face `transformers`, Mixtral-8x7B, a BERT2BERT summarizer, and
non-LLM techniques (spaCy sentence segmentation, TF-IDF, VADER sentiment).
None of those are wired into the shipped app — they're kept as a record of
the comparative work, not as alternate entry points.

One honest gap: a detailed biography-structure prompt was drafted early on
(see [`docs/biography_prompt_design_note.txt`](docs/biography_prompt_design_note.txt),
laying out sections like "Early Life", "Career Journey", "Legacy and
Recognition") but it was never actually wired into the code. The prompt
the app uses today is a much shorter, simpler instruction. This is flagged
here rather than glossed over.

## Architecture / Workflow

```
.docx transcript (upload)
        │
        ▼
 extract text (python-docx)
        │
        ▼
 split into ~1,000-word chunks
        │
        ▼
 summarize each chunk (Mistral-7B via TogetherAI) ──┐
        │                                            │
        ▼                                            │
 concatenate summaries ──► still > 600 words? ───────┘  (loop)
        │
        │ short enough
        ▼
 rewrite as German biography (second LLM call)
        │
        ▼
 trim incomplete trailing sentence
        │
        ▼
 display in Streamlit + offer .docx download
```

## Technologies Used

**Core app:**
- Python
- [Streamlit](https://streamlit.io/) — web UI
- [python-docx](https://python-docx.readthedocs.io/) — reading/writing
  `.docx` files
- [LangChain](https://www.langchain.com/) (`langchain-together`) — LLM
  orchestration
- [TogetherAI](https://www.together.ai/) — hosted inference API
  (Mistral-7B-Instruct-v0.2)

**Exploration only (not used by the app):** Hugging Face `transformers`,
`torch`, `accelerate`, `langchain`, spaCy, scikit-learn, gensim,
vaderSentiment.

## Project Structure

```
├── app/                    # The working Streamlit app
│   ├── app.py               # UI: upload, trigger pipeline, show/download result
│   ├── document_reader.py   # .docx text extraction, chunking, orchestration
│   ├── summarizer.py        # LLM calls (TogetherAI / Mistral-7B) and prompts
│   └── config.py.example    # Template for your API key — copy to config.py
├── exploration/             # Earlier comparative experiments (see its README)
├── docs/
│   └── biography_prompt_design_note.txt  # Drafted but never wired-in prompt
├── data/
│   └── README.md            # Why no dataset is included, and what's expected
├── requirements.txt
└── .gitignore
```

## Installation

```bash
git clone <this-repo-url>
cd biography-generator
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### API key setup

The app calls TogetherAI's hosted API and needs an API key.

1. Create an account and API key at [together.ai](https://www.together.ai/).
2. Copy the template and fill in your key:
   ```bash
   cp app/config.py.example app/config.py
   ```
   Then edit `app/config.py` and replace the placeholder with your real key.
   `config.py` is gitignored and will never be committed.

## Requirements

- Python. The exact version used during original development wasn't
  documented, but committed bytecode cache filenames from the project
  indicate Python 3.12 was used for at least part of it. No specific
  version is enforced.
- A TogetherAI API key (see above) — this is a paid hosted API, not a free
  local model.
- See `requirements.txt` for Python packages. Only the app's actual runtime
  dependencies are required by default; packages needed to re-run the
  `exploration/` notebooks are listed separately and commented out.

## Usage

From the `app/` directory:

```bash
cd app
streamlit run app.py
```

This opens the app in your browser. Upload a `.docx` interview transcript,
wait for processing (this can take a while for long transcripts, since it
may run several rounds of chunked summarization), and download the
resulting biography as a `.docx`.

There's also a standalone (non-UI) entry point in `app/document_reader.py`
for testing the pipeline directly against a local file — see the
`if __name__ == "__main__":` block at the bottom of that file.

## Dataset

No dataset is included in this repository — see
[`data/README.md`](data/README.md) for the full explanation. In short: the
project was developed and tested against real, first-person interview
transcripts containing personal information about real interviewees, and
that data is excluded here in its entirety, along with every notebook cell
that embedded excerpts of it during development.

To try the app yourself, supply your own `.docx` transcript — any
reasonably long piece of German-language text works to exercise the
pipeline mechanically, though the summarization and biography prompts are
tuned for genuine interview-style narrative text.

## Results

No formal quantitative evaluation (ROUGE, BLEU, human rating, or similar)
was performed on the generated biographies. This isn't hidden or implied
anywhere else in this repo: the project's own presentation materials list
"Evaluation Metrics: develop metrics to assess quality and accuracy" under
future work, confirming this was identified as a gap rather than completed
and left undocumented. What exists is a working, qualitatively-assessed
pipeline: it reliably produces a fluent, German-language, under-600-word
biography-shaped output from a transcript of arbitrary length. No accuracy,
faithfulness, or quality numbers are reported here because none were
measured.

## Limitations

- No automated or quantitative evaluation of output quality (see
  [Results](#results)).
- No error handling for API failures, rate limits, empty/malformed
  documents, or non-German input — a bad response from the API or an
  unreadable document will surface as an unhandled exception or a
  confusing UI state.
- The "improve coherence" step (`Summarizer.improve_coherence`) exists in
  the code but is not called anywhere in the current pipeline.
- The sentence-trimming logic (`remove_incomplete_sentence`) is a simple
  "cut at the last period" heuristic — it can behave oddly on text with
  abbreviations, decimals, or unusual punctuation.
- The chunking strategy splits by raw word count, not by sentence or
  paragraph boundary, so a chunk can end mid-sentence.
- No automated tests.
- Depends on a paid third-party API (TogetherAI); there's no offline or
  free-tier path to running this end-to-end.
- Tuned and tested specifically for German-language interview transcripts;
  behavior on other languages or text types is untested.

## Possible Improvements

See the "100 → 110" improvement list delivered alongside this README for a
longer, prioritized set of options (stronger evaluation, better chunking,
tests, etc.) — intentionally not implemented here without your sign-off.

## Author

**balu**
Master's in Applied Data Science and Analytics
Background in Electronics & Instrumentation Engineering
Interests: Data Science, Machine Learning, NLP, AI, Data Engineering

<!-- Add your preferred contact links here, e.g.:
LinkedIn: 
GitHub: 
Email: 
-->
