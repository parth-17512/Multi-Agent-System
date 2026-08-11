# Multi Agent System

## Overview

`Multi Agent System` is a research-focused AI project built with Python, Streamlit, LangChain, and OpenAI. It demonstrates how multiple AI agents can work together to:

- Search the web for relevant information
- Scrape content from web pages for deeper reading
- Generate structured research reports
- Critique and improve the generated reports

The repository includes:

- `app.py` — Streamlit web interface for the research agent
- `agents.py` — agent definitions for searching, reading, writing, and reviewing
- `pipeline.py` — terminal pipeline for sequential agent execution
- `tools.py` — custom LangChain tools for web search and page scraping
- `requirements.txt` — Python dependencies for the project
- `.env.example` — example environment variables for API keys

## Why this project is helpful

This project is useful for anyone who wants to:

- Prototype an AI-powered research assistant quickly
- Learn how to orchestrate multiple LangChain agents
- Build a web interface for AI research workflows using Streamlit
- Automatically collect, summarize, and evaluate research content
- Understand best practices for separating API keys from source code

## Features

- Multi-agent architecture using LangChain and OpenAI
- Search agent for web discovery
- Reader agent for scraping and extracting page content
- Writer chain for structured report generation
- Critic chain for review and feedback of generated reports
- Streamlit UI and command-line pipeline options

## Setup

1. Clone the repository:

```bash
git clone https://github.com/parth-17512/Multi-Agent-System.git
cd "Multi Agent System"
```

2. Create and activate a Python virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3. Install dependencies:

```powershell
pip install -r requirements.txt
```

4. Create a local `.env` file:

```powershell
copy .env.example .env
```

5. Edit `.env` and add your API keys:

```env
TAVILY_API_KEY="your-tavily-api-key"
OPENAI_API_KEY="your-openai-api-key"
```

## Running the app

### Streamlit UI

```powershell
streamlit run app.py
```

Then open the provided local URL in your browser.

### Terminal research pipeline

```powershell
python pipeline.py
```

This will run the research workflow in the console and show search results, scraped content, the final report, and critique.

## File descriptions

- `app.py`: Streamlit interface and page styling for the research application.
- `agents.py`: Agent definitions and prompt chains for search, writing, and critique.
- `pipeline.py`: Sequential research pipeline for console execution.
- `tools.py`: Web search and URL scraping tools used by the agents.
- `requirements.txt`: Required Python packages.
- `.env.example`: API key template for local configuration.

## Notes

- Do not commit your real `.env` file to version control.
- Use `.env.example` as a template for local configuration.
- This repository is a strong starting point for building advanced multi-agent research assistants.

## Next improvements

- Add caching for search and scraped results
- Support more search and data sources
- Improve report formatting and export options
- Add better error handling and logging
- Expand the UI with topic history and search refinement
