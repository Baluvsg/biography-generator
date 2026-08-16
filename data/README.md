# Data

No dataset is included in this repository.

## Why

The original project was developed and tested against real, first-person
interview transcripts (oral-history style life story interviews, in German)
collected for an academic assignment. That data contains personal and
sometimes sensitive information about real interviewees and was not
collected with redistribution in mind, so it is excluded here entirely —
including from the exploration notebooks, some of which embedded transcript
excerpts directly in code cells during development.

## What the app expects

The app (`app/app.py`) takes a single `.docx` file as input: an interview
transcript, uploaded through the Streamlit file uploader. There is no
required filename or fixed structure — the app reads all paragraph text
from the document in order (`app/document_reader.py`) and does not expect
speaker labels or any particular formatting, though the original transcripts
it was developed against used a simple two-speaker format (interviewer /
interviewee, prefixed e.g. `I:` / `A:`).

The standalone CLI entry point in `app/document_reader.py`
(`if __name__ == "__main__":`) expects a file named `sample_transcript.docx`
in this same working directory — supply your own transcript under that name
(or edit the path) to try it outside the Streamlit UI.

## How to try it yourself

To run the app you'll need a `.docx` transcript of your own — any
reasonably long piece of German-language interview or narrative text works
for testing the pipeline mechanically (the biography-writing prompt is
German-language and was tuned against German interview text). No sample
transcript is bundled here for the privacy reasons above.
