# Poem Summarizer using LangChain & Hugging Face

This project uses an open-source Hugging Face LLM (FLAN-T5) with LangChain to summarize long poems.
It handles token length limitations using chunk-based text splitting.

## Features
- Open-source LLM (no API key required)
- LangChain pipeline
- Chunking for long text
- Beginner-friendly example

## How to Run
1. Install dependencies
```bash
pip install -U langchain transformers langchain-huggingface langchain-text-splitters
