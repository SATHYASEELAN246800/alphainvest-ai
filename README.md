
# # 🚀 **FINANCIAL ANALYSIS AGENT CREW – OPEN-SOURCE EDITION (MVP)**

### **An Autonomous Multi-Agent Financial Intelligence System**

Built by **Sathya Seelan @ BASE44**

🌐 **Live Demo:**
👉 [https://alpha-invest-ai-ce40905b.base44.app](https://alpha-invest-ai-ce40905b.base44.app)

🛠 **Base44 Workspace (Editor Preview):**
👉 [https://app.base44.com/apps/690a0d7b3fb3d9e1ce40905b/editor/preview/Dashboard](https://app.base44.com/apps/690a0d7b3fb3d9e1ce40905b/editor/preview/Dashboard)

---

# ## 🌟 **About the Project**

**Financial Analysis Agent Crew** is a fully open-source, multi-agent AI platform designed to act as a *complete financial research team*.
It autonomously gathers market data, analyzes KPIs, predicts trends, generates PDF reports, and even speaks insights — all powered by **free, open-source models** and a **premium luxury GUI** built using Base44’s Vibe Coding capabilities.

This MVP proves a new vision:
✅ *Enterprise-grade financial intelligence powered entirely by open-source.*
✅ *Zero paid APIs.*
✅ *Runs end-to-end inside Base44 + Hugging Face Spaces.*

---

# ## 🧠 **Core Features**

### ✅ **Multi-Agent Architecture**

* Market Researcher Agent (news, sentiment, NER, contradictions)
* Data Analyst Agent (KPIs, trends, anomaly detection)
* Predictive Insight Agent (Prophet, ARIMA, LSTM)
* Report Writer Agent (Mistral-7B / Llama-3 / Qwen-2)
* Chat Analyst Agent (MiniLM embeddings + vector search)
* Voice Report Agent (VITS-TTS)
* Knowledge Graph Engine (NetworkX)

### ✅ **Financial Intelligence**

* RSI, MACD, EMA/SMA
* Volatility & Beta
* Sharpe Ratio
* Trend Score
* Peer comparison
* Sentiment mapping
* Fear/Greed emotional analysis
* Crisis prediction heatmap

### ✅ **Premium GUI**

* Fully responsive luxury dashboard
* Glassmorphism panels
* Sentiment-based theme (bullish/bearish/neutral)
* Live charts & KPIs
* PDF & Audio export
* Knowledge graph visualizer
* Comparison tool
* Portfolio suggestions

---

# ## 🔧 **Full Tech Stack (Detailed)**

### ### 🤖 **AI & NLP Models (Hugging Face)**

* **Mistral-7B Instruct** – report writing, summaries
* **Llama-3-8B Instruct** – analysis, reasoning, insights
* **Qwen2-7B Instruct** – chat analyst
* **FinBERT (ProsusAI)** – financial sentiment
* **DistilRoBERTa Sentiment** – generic tone detection
* **MiniLM-L6-v2** – embeddings for retrieval
* **BERT (CoNLL-03)** – named entity recognition
* **VITS TTS (Facebook MMS)** – speech generation

### ### 🧩 **Multi-Agent System**

* **CrewAI** (open-source mode)
* **LangChain** (agents, tools, memory, routing)

### ### 📊 **Data, KPIs & Forecasting**

* **yfinance** (free market data)
* **Prophet**
* **ARIMA / StatsModels**
* **Darts Time-Series**
* **Scikit-Learn** – clustering, anomaly detection
* **Isolation Forest** – anomaly detection
* **Pandas / NumPy** – data engineering

### ### 🎨 **Frontend & UI (Luxury Visuals)**

* **Base44 Vibe Coding Engine**
* **Streamlit**
* **Gradio**
* **Tailwind-enhanced UI**
* **Glassmorphism components**
* **Plotly / Matplotlib / Seaborn** for visuals

### ### ⚙️ **Backend**

* **FastAPI** – API engine
* **Python** – core logic
* **Pydantic** – data models

### ### 🌐 **Scraping & Ingestion**

* Requests
* BeautifulSoup
* HTML Parser

### ### 🧬 **Retrieval & Vector DB**

* **FAISS**
* **ChromaDB**
* **Sentence Transformers**

### ### 📁 **Reporting & Output**

* **ReportLab** – PDF generator
* **HTML-to-PDF pipeline**
* **Audio (WAV/MP3) from TTS**

### ### 💾 **Storage**

* SQLite
* JSON Storage
* Local Cache

### ### ☁️ **CI/CD & Deployment**

* **Hugging Face Spaces Free Tier**
* **GitHub Repository**
* **Docker (optional)**

---

# ## 🏛 **System Architecture**

```
User → GUI (Streamlit/Gradio)
       ↓
Supervisor Agent → Orchestrates all agents
       ↓
Market Researcher Agent → Scraper, Sentiment, NER
       ↓
Data Analyst Agent → KPIs, charts, anomalies
       ↓
Predictive Insight Agent → Forecasts
       ↓
Report Writer Agent → LLM summaries + PDF
       ↓
Chat Analyst Agent → RAG + embeddings
       ↓
Voice Agent → TTS audio output
```

---

# ## 📁 **Project Folder Structure**

```
/financial_agent_crew
│── agents/
│     ├── researcher.py
│     ├── analyst.py
│     ├── predictor.py
│     ├── writer.py
│     ├── chatbot.py
│     ├── tts.py
│
│── services/
│     ├── scraper.py
│     ├── sentiment.py
│     ├── kpis.py
│     ├── forecasting.py
│     ├── reporting.py
│     ├── embeddings.py
│
│── ui/
│     ├── dashboard.py
│     ├── components.py
│     ├── themes.py
│
│── data/
│── models/
│── utils/
│── requirements.txt
│── main.py
│── README.md
│── space_config.yaml
```

---

# ## 🚀 **How to Run Locally**

### ✅ Clone Repo

```bash
git clone https://github.com/your-username/financial-agent-crew.git
cd financial-agent-crew
```

### ✅ Install Dependencies

```bash
pip install -r requirements.txt
```

### ✅ Run App

```bash
streamlit run main.py
```

---

# ## 🌐 **Deploy on Hugging Face Spaces**

1. Create a new Space
2. Select **Streamlit** or **Gradio**
3. Upload project files
4. Add `requirements.txt`
5. Deploy → Done ✅

---

# ## ✅ **Credits**

Built with precision, design, and full-stack AI engineering by
**Sathya Seelan @ BASE44**
Empowering open-source financial intelligence for everyone.

---
Just say **“Generate all supporting files.”**
