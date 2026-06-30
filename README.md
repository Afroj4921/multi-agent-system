# Multi-Agent System

An AI-powered Multi-Agent application built using LangChain, Mistral AI, and Streamlit. The system uses multiple specialized agents and tools to answer user queries efficiently.

## Features

- 🤖 Multi-agent architecture
- 🔧 Custom tool integration
- 💬 Interactive Streamlit interface
- ⚡ LangChain agent workflow
- 🌐 Web search support (Tavily)
- 🧠 Mistral AI language model

## Tech Stack

- Python
- Streamlit
- LangChain
- Mistral AI
- Tavily Search API

## Project Structure

```
MULTI AGENT SYSTEM/
│── app.py               # Streamlit application
│── agents.py            # Agent definitions
│── tools.py             # Custom tools
│── pipeline.py          # Agent pipeline
│── requirements.txt     # Dependencies
│── .gitignore
```

## Installation

1. Clone the repository

```bash
git clone https://github.com/yourusername/multi-agent-system.git
```

2. Move into the project directory

```bash
cd multi-agent-system
```

3. Create a virtual environment

```bash
python -m venv penv
```

4. Activate it

Windows:

```bash
penv\Scripts\activate
```

5. Install dependencies

```bash
pip install -r requirements.txt
```

6. Create a `.env` file and add your API keys:

```env
MISTRAL_API_KEY=your_key
TAVILY_API_KEY=your_key
```

7. Run the application

```bash
streamlit run app.py
```

## Author

Afroj Ansari
