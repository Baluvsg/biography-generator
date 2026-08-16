# Exploration notebooks

These notebooks are **not part of the working app** (see `../app/`). They're
the comparative experimentation that happened before settling on the hosted
Mistral-7B-Instruct-v0.2 (via TogetherAI) approach used in the final app.
They're kept here so the project's actual history — several approaches
tried, not just the one that shipped — is visible and honest, not because
they're production code. Expect rough, exploratory notebook code: hardcoded
example strings, commented-out alternatives, minimal error handling.

None of these notebooks are wired into `app/` and none of them were re-run
or cleaned up beyond removing credentials and renaming files for clarity
(see below).

## What's here

- `llama2_local_huggingface.ipynb`, `llama2_70b_local_summarization.ipynb`,
  `llama2_7b_local_summarization.ipynb`, `llama2_summarization_srh_example.ipynb`,
  `llama2_summarization_movie_example.ipynb` — running Meta's LLaMA-2 (7B and
  70B) locally via Hugging Face `transformers`, on a few different test
  inputs, to see whether local inference was viable before moving to a
  hosted API.
- `llama_langchain_pipeline.py`, `llama_langchain_together.ipynb` — wiring
  LLaMA-2 into LangChain's `HuggingFacePipeline` with a summarization
  prompt template.
- `mistral_mixtral_huggingface.ipynb` — a quick Mixtral-8x7B-Instruct load
  test via `transformers` (separate from the TogetherAI-hosted Mistral-7B
  used in the final app).
- `nlp_techniques_exploration.ipynb` — smaller, non-LLM techniques tried
  early on: spaCy sentence segmentation (English and German models),
  TF-IDF, VADER sentiment, and an LDA/CountVectorizer setup, on short
  synthetic example sentences.

## What was deliberately excluded

Two notebooks from the original project (`Chunking.ipynb`, `embeddings.ipynb`)
and one included here in earlier drafts of this cleanup
(`bert2bert.ipynb`) embedded real excerpts of the personal interview
transcripts directly in code cells or cell outputs. All three are excluded
from this repository — not anonymized, not trimmed, just left out — along
with every dataset file (`data/README.md` explains what's missing and why).
If you want a scrubbed version of the BERT2BERT experiment (same technique,
without the real transcript), that can be produced separately — it wasn't
done automatically here.

## Credentials

The original notebooks had Hugging Face access tokens hardcoded in plain
text (in `!huggingface-cli login --token "..."` cells and one
`AutoModelForCausalLM.from_pretrained(..., token="...")` call). Those tokens
have been redacted from both the cell source and the stored cell outputs in
every notebook kept here. **The original tokens must still be revoked on
Hugging Face's side** — redacting them from this repo does not undo their
prior exposure on disk. If you want to actually re-run these notebooks,
you'll need to supply your own token (e.g. via `huggingface-cli login` or
the `HF_TOKEN` environment variable — don't hardcode it in the notebook).
