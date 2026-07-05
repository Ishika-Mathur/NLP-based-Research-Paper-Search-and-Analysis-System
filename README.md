# NLP-based-Research-Paper-Search-and-Analysis-System

## About the project
This project takes a search query and finds 5 relevant research papers from a dataset. For each paper it gives a summary, keywords, and important entities (like organizations, models, tools mentioned in the text).

## Dataset
CShorten/ML-ArXiv-Papers (from Hugging Face). Used first 15,000 papers (title + abstract).

## Tools used
- SentenceTransformer (all-MiniLM-L6-v2) – for embeddings
- FAISS – for fast similarity search
- BART (facebook/bart-large-cnn) – for summarization
- KeyBERT – for keyword extraction
- dslim/bert-base-NER – for entity recognition
- A small rule-based dictionary I made myself – for catching things NER missed (like Python, TensorFlow)

## How it works
1. Load dataset, combine title + abstract
2. Convert text to embeddings, store in FAISS index
3. On query, find top 5 similar papers using FAISS
4. For each paper: summarize, extract keywords, extract entities

## Issues I ran into

- **Variable name clash**: used `model` for both my embedding model and NER model, second one overwrote the first. Renamed NER model to `ner_model` to fix it.
- **Pooler weights warning** while loading NER model – turned out to be harmless, pooler layer isn't used for NER anyway.
- **Empty NER output** on some abstracts – normal, just means no proper nouns in that text.
- **Junk entities** like single letters ('S', 'B') and broken tokens ('##MF') – added filtering (confidence score > 0.8, skip '##' tokens, skip words under 3 letters).
- **UnboundLocalError** – was checking `word.startswith(...)` before actually defining `word`. Fixed by moving the definition line to the top of the loop.
- **Case sensitivity** – model missed "john landon" (lowercase) but caught "John Landon" correctly. Good to know as a limitation.
- **Missing tech terms** – NER doesn't have a category for programming languages/frameworks, so added my own dictionary-based check for terms like Python, TensorFlow, BERT, etc.
- **"R" false positive bug** – my keyword dictionary check was matching "R" inside almost every word (like "wa-r-m"). Fixed using regex word boundaries (`\b`) instead of plain substring match.
- **Keywords missing from final function** – had built and tested it earlier but forgot to call it inside the combined function. Added it back.

## What I learned
- Pretrained models work well only within the domain they were trained on (this NER model was trained on news, not research papers).
- Testing with different examples actually catches real bugs — found two just by trying edge cases.
- A simple rule-based fix can cover gaps left by a pretrained model.

## Future scope
- Wrap this in a FastAPI app
- Try fine-tuning NER on labeled medical/technical data

## How to run
Run all cells top to bottom in Colab, then:
```python
search_summarize_and_extract("your query here", k=5)
```
