# Agno Agents
A collection of Python examples built with [Agno](https://docs.agno.com/) for creating AI agents, multi-agent teams, persistent memory, financial analysis, web search, and YouTube video analysis.
## Features
- **Travel assistant:** Answers travel questions using Groq and DuckDuckGo web search.
- **Investment analyst:** Finds stock prices, fundamentals, and analyst recommendations.
- **Persistent memory:** Stores agent memories in SQLite and recalls them by user ID.
- **Multilingual team:** Coordinates English, Chinese, and Hindi agents.
- **YouTube analyzer:** Uses a Streamlit interface and OpenAI to inspect YouTube videos.
## Project Files
| File | Description |
| --- | --- |
| `agent.py` | Travel agent with live web search |
| `finance.py` | Investment analyst using Yahoo Finance and web search |
| `memory.py` | SQLite-backed agent memory example |
| `team.py` | Multi-agent multilingual response team |
| `youtube_analyzer.py` | YouTube analysis agent |
| `ui.py` | Streamlit interface for YouTube analysis |
## Prerequisites
- Python 3.10 or newer
- A Groq API key for the Groq model examples
- An OpenAI API key for `youtube_analyzer.py`
## Installation
Clone the repository and install the required Python packages:
```bash
git clone https://github.com/Vashurawat68444/agno_agents.git
cd agno_agents
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install agno python-dotenv groq openai duckduckgo-search yfinance rich streamlit
```
On Windows, activate the virtual environment with:
```powershell
.venv\Scripts\Activate.ps1
```
## Configuration
Create a `.env` file in the project root:
```dotenv
GROQ_API_KEY=your_groq_api_key
OPENAI_API_KEY=your_openai_api_key
```
At least `GROQ_API_KEY` is needed for `agent.py`, `finance.py`, `memory.py`, and `team.py`. `OPENAI_API_KEY` is needed for the YouTube analyzer.
Keep API keys out of source control. Add `.env` to `.gitignore` if it is not already ignored.
## Usage
Run an individual example directly:
```bash
python agent.py
python finance.py
python memory.py
python team.py
```
You will be prompted by each script through its built-in terminal response. Replace the example prompts in the source files with your own queries.
Start the YouTube analyzer web interface:
```bash
streamlit run ui.py
```
Then open the local URL shown by Streamlit, paste a YouTube video link, and select **Analyze Video**.
## Memory Behavior
`memory.py` creates an SQLite database named `agno.db` and starts by clearing stored memories with `db.clear_memories()`. It demonstrates adding and retrieving a user's memory by email address.
Remove `db.clear_memories()` if you want existing memories to persist between runs.
