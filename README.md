# Breaking Words: How LLMs Read

A 3-session graduate module exploring tokenization — the process that determines how large language models see and process text.

## Overview

| Session | Title | Focus |
|---------|-------|-------|
| 1 | **What Are Tokens?** | Hands-on exploration of tokenizers — what tokens are, how they look, and how different models tokenize the same text |
| 2 | **Why Tokens Matter** | Practical consequences — the "strawberry" problem, multilingual efficiency, cost, and prompt engineering |
| 3 | **Build a Tokenizer** | Implement Byte Pair Encoding (BPE) from scratch in ~50 lines of Python |

## Prerequisites

- Basic familiarity with running Jupyter notebooks
- Python 3.11+
- No prior NLP or tokenization knowledge required

## Setup

```bash
# Clone or download this repository
cd token

# Create a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Launch Jupyter

```bash
source .venv/bin/activate
jupyter notebook
```

Open the notebooks in order: `session_1_...`, `session_2_...`, `session_3_...`

## Dependencies

| Package | Purpose |
|---------|---------|
| `tiktoken` | OpenAI's tokenizer library (runs locally, no API key needed) |
| `transformers` | HuggingFace tokenizers for BERT, Mistral, etc. |
| `sentencepiece` | Backend for some HuggingFace tokenizers |
| `matplotlib` | Visualizations and colored token displays |
| `jupyter` | Notebook environment |

All tokenizers run locally — no API keys or paid services required.

## Session Details

### Session 1: What Are Tokens?

Students learn that LLMs don't read text like humans — they process sequences of subword tokens converted to integer IDs. The notebook walks through:

- Tokenizing text and inspecting the output
- Colored visualizations of token boundaries
- Side-by-side comparison of 4 tokenizers (GPT-2, GPT-4, BERT, Mistral)
- Exploring vocabularies and token IDs
- Interactive "guess the token count" challenges

### Session 2: Why Tokens Matter

Connects tokenization to real-world LLM behaviors:

- Why LLMs can't count letters in "strawberry"
- The multilingual "tax" (English vs. Italian comparison)
- Efficiency across domains (prose, code, JSON, URLs)
- Cost and context window implications
- How tokenization affects prompt engineering
- Special tokens ([CLS], [SEP], \<s\>, \</s\>)

### Session 3: Build a Tokenizer

Students implement BPE from scratch:

- Character-level vs. word-level tokenization (and why both fail)
- Manual walkthrough of the BPE merge algorithm
- Incremental code: `get_pair_counts()`, `merge_pair()`, `train_bpe()`, `encode()`, `decode()`
- Visualizing vocabulary growth vs. sequence compression
- Training on different corpora (English prose vs. code)
- Comparing the hand-built tokenizer to GPT-2's real tokenizer
