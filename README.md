# RAG-Model

Simple retrieval + generation demo that ranks a small activity corpus with cosine similarity and sends the top results to a local LLM server (Ollama) for a recommendation response.

## Features

- Token-based cosine similarity ranking
- Top-k retrieval (currently top 3)
- Streaming response parsing from local LLM

## Prerequisites

- Python 3.11+
- Ollama running locally on http://localhost:11434
- Model pulled (example: `mistral`)

## Setup

1. Create a virtual environment (optional) and install dependencies:
   - `pip install requests`
2. Ensure Ollama is running and the model is available:
   - `ollama serve`
   - `ollama pull mistral`

## Run

- `python main.py`
- Enter a query when prompted.

## Notes

- The script posts to `http://localhost:11434/api/generate`.
- If you see a connection refused error, Ollama is not running.

## Project Structure

- `main.py` – retrieval + generation script
- `README.md` – project documentation

## License

MIT
