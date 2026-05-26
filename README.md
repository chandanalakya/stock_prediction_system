# Stock Market AI Agent using LangChain & OpenAI

An AI-powered stock market assistant built with **Python**, **LangChain**, **OpenAI**, and **Yahoo Finance APIs**. This project demonstrates how Large Language Models (LLMs) can interact with financial data sources to retrieve stock prices, analyze company information, and assist with financial insights.

This project was created as an experimental learning project for integrating:
- LLMs with external tools
- Financial data APIs
- Agent-based workflows using LangChain
- Real-time stock market data retrieval

---

#  Features

1. Fetch real-time stock prices using Yahoo Finance
2. Retrieve financial statements and company data
3. Experiment with AI agents using LangChain
4. Integrate OpenAI models for intelligent responses
5. Basic financial news handling setup
6. Modular tool-based architecture

---

#  Tech Stack

- **Python**
- **LangChain**
- **OpenAI API**
- **Yahoo Finance (yfinance)**
- **newspaper3k**
- **DuckDuckGo Search**
- **Jupyter Notebook**

---

#  Project Structure

```bash
.
├── stock_market_ai_agent.ipynb
├── README.md
└── requirements.txt
```

---

#  Installation

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/stock-market-ai-agent.git
cd stock-market-ai-agent
```

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install langchain
pip install openai
pip install yfinance
pip install newspaper3k
pip install duckduckgo-search
pip install typeguard
```

---

# 🔑 Environment Setup

Create an environment variable for your OpenAI API key.

### Windows (PowerShell)

```powershell
$env:OPENAI_API_KEY="your_api_key"
```

### Linux / macOS

```bash
export OPENAI_API_KEY="your_api_key"
```

>  Important: Never upload your actual API key to GitHub.

---

#  Usage

Open the notebook:

```bash
jupyter notebook
```

Run:

```bash
stock_market_ai_agent.ipynb
```

The notebook demonstrates:

- Connecting to Yahoo Finance
- Fetching stock prices
- Building LangChain tools
- Initializing AI agents
- Integrating OpenAI models

---

#  Example Functions

## Get Stock Price

```python
def get_stock_price(ticker):
    ticker = yf.Ticker(ticker)
    return ticker.info["currentPrice"]
```

### Example

```python
get_stock_price("AAPL")
```

Output:

```bash
189.45
```

---

#  LangChain Agent Workflow

The project experiments with creating AI agents capable of:

1. Understanding financial queries
2. Calling external financial tools
3. Fetching stock-related information
4. Returning intelligent responses

Example workflow:

```text
User Query → LangChain Agent → Financial Tool → OpenAI Response
```

---

#  Future Improvements

- Add technical indicator analysis
- Build a Streamlit or Flask UI
- Add portfolio analysis
- Include stock trend visualizations
- Integrate live financial news APIs
- Add sentiment analysis for stock news
- Improve error handling and validation

---

#  Important Notes

This project is for:
- Educational purposes
- AI experimentation
- Learning LangChain integrations

It is **not financial advice**.

---

#  Before Uploading to GitHub

Make sure to:

- Remove API keys from the notebook
- Clear notebook outputs
- Add a `.gitignore` file
- Store secrets using environment variables

Example `.gitignore`:

```gitignore
.env
.ipynb_checkpoints/
__pycache__/
```

---

#  Skills Demonstrated

This project showcases:

- API Integration
- Financial Data Handling
- LLM Integration
- LangChain Agents
- Python Development
- Tool-based AI Systems
- Prompt Engineering Basics

---

#  Acknowledgements

- LangChain
- OpenAI
- Yahoo Finance
- newspaper3k

---

#  Contact

If you'd like to connect or discuss AI/ML projects:

- LinkedIn: Add your LinkedIn profile
- GitHub: Add your GitHub profile

---

#  If You Like This Project

Give this repository a star ⭐ and feel free to fork it for your own experiments.

