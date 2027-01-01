# Hi, I'm Ecem 👋

> **Digital Product Development** · Applied AI · Requirements Engineering & Stakeholder Management  
> Python · LangChain · LangGraph · Ollama · Gemini · Streamlit

---

## 🧠 About Me

- 🎯 I take **my own products from idea to launch**: requirements, backlog, testing, release and user feedback
- ⚡ I **prototype with AI tools** (ChatGPT, Claude, Lovable, Replit) and check the results with acceptance criteria and automated tests
- 🔍 I build **RAG systems**, from hybrid retrieval with local LLMs to cloud-based document chatbots
- 🤖 I develop **AI agents and workflow automations** using LangGraph, LangChain, Make.com, and n8n
- 🔬 I build **end-to-end ML pipelines** for classification and predictive modelling
- 🔧 I focus on solutions with measurable business impact, automating workflows, reducing manual work, and making AI practically usable
- 🌍 Mentor at **ReDI School of Digital Integration** teaching data science to newcomers through real projects
- 🇩🇪 Based in Berlin | 🗣️ English · German · Turkish

---

## 🚀 Featured Projects

> **Note on the live demos:** Demos on `streamlit.app` go to sleep after 12 hours without visitors. If you see the sleep screen, click **"Yes, get this app back up!"** and the demo opens after a short wait.

### 🎯 Product Ownership

| Project | Description | Product Work | Tech |
|---|---|---|---|
| [🌷 Career Garden](https://github.com/eboekenh/career-garden) ([live demo](https://eboekenh.github.io/career-garden/)) | Bilingual (EN/DE) workspace for career orientation and job search | Scope · acceptance criteria · backlog · test plan · change based on user feedback | HTML · CSS · JavaScript · Playwright · GitHub Actions |
| [🗂️ Feedback to Backlog Agent](https://github.com/eboekenh/feedback-to-backlog-agent) ([live demo](https://feedback-to-backlog.streamlit.app/)) | Agentic workflow that turns user feedback into backlog drafts; a person approves every item | User stories · acceptance criteria · backlog · evaluation with a baseline | Python · LangGraph · Streamlit · pytest · GitHub Actions |
| 🗺️ Ürün Yol Haritası / Product Roadmap ([live demo](https://urun-yol-haritasi.netlify.app/)) | Roadmap app in Turkish and German that takes several products from idea to launch, with a decision journal and backup | Product decisions with trade-offs · scope limits · data stays in the browser | HTML · CSS · JavaScript · Node tests · GitHub Actions |
| 🔢 Dört İşlem Dedektifi ([live demo](https://dort-islem.netlify.app/)) | The four operations step by step, as written in Turkey, Germany or England, in three languages; first version, content review still open | Product brief · user stories · assumptions to test | HTML · CSS · JavaScript · Node tests · GitHub Actions |
| [🕵️ Mathe 6 Detektivbuch](https://github.com/eboekenh/mathe-6-detektivbuch) ([live demo](https://eboekenh.github.io/mathe-6-detektivbuch/)) | Interactive grade 6 maths workbook in German, told as a detective story and used in my tutoring | User stories · acceptance criteria · backlog | HTML · CSS · JavaScript · Playwright |

### 🔍 RAG & AI Systems

| Project | Description | Architecture | Tech |
|---|---|---|---|
| [🐼 Pandas RAG Chatbot](https://github.com/eboekenh/pandas-rag-ebokenheide) ([live demo](https://ecems-pandas-rag-chatbot.streamlit.app)) | Fully local RAG chatbot over the pandas User Guide — scrapes 23 docs, generates ~1,347 synthetic Q&A pairs, hybrid two-stage retrieval | Web scraping → synthetic Q&A generation → ChromaDB (dual store) → HybridRetriever → Ollama LLM | Python · Ollama `llama3.1:8b` · ChromaDB · LangChain · Streamlit · sentence-transformers |
| [📄 PDF RAG Chatbot](https://github.com/eboekenh/rag-pdf-chatbot) ([live demo](https://ecems-pdf-chatbot.streamlit.app)) | Upload any PDF and chat with it — FAISS-indexed semantic search with Gemini 2.5 Flash, real-time chunk processing and conversation memory | PDF → chunk (1000t/200 overlap) → Gemini embeddings → FAISS → Gemini LLM | Python · LangChain · FAISS · Gemini 2.5 Flash · Streamlit |
| [🔬 Research Agent](https://github.com/eboekenh/research_agent) ([live demo](https://ecems-research-agent.streamlit.app)) | Autonomous AI research assistant — generates structured Markdown reports with source citations and human-in-the-loop clarification | LangGraph state machine → live web search → report generation | Python · LangGraph · Ollama · Flask · CLI |
| [📄 DocuExplorerAI](https://github.com/eboekenh/DocuExplorerAI) ([live demo](https://docuexplorerai.netlify.app/)) | Select any text in a document and get an AI explanation right beside it, with your own Gemini key; sign in and saving are optional | React frontend → Gemini API with Google Search grounding; Supabase for auth and saving | React · Gemini · Supabase · TailwindCSS |

### 🤖 AI Tools & Automation

| Project | Description | Key Features | Tech |
|---|---|---|---|
| [⚙️ Job Process EngineAI](https://github.com/eboekenh/job_process_engine) | Batch CV-to-job matching and fit scoring — upload positions, get AI-powered match analysis for all of them at once | Batch profile matching · CV parsing · fit scoring via Gemini | React · Node.js · Gemini |
| [🧠 BestPromptAI](https://github.com/eboekenh/bestprompt-ai) ([live demo](https://bestprompt-ai.netlify.app/)) | Describe what you want to do and get tailored ChatGPT prompts in English or Turkish, with your own Gemini key | Tailored prompts · links to explore similar ones · CSV/Markdown export | Gemini · TailwindCSS · JavaScript |
| [🧠 JobGenius](https://github.com/eboekenh/JobGenius) | Parse job requirements and get AI career-coaching insights | Job requirement parsing · AI coaching | Streamlit · HuggingFace |
| [📝 Prompt Manager](https://github.com/eboekenh/prompt_manager) | AI prompt library with CRUD, categories and multi-user auth | CRUD · categories · multi-user auth | Streamlit · Flask · SQLite |

### 📊 Data Analytics & Machine Learning

| Project | Description | Key Results | Tech |
|---|---|---|---|
| [💧 Pump It Up](https://github.com/eboekenh/PumpPredictor) ([live demo](https://pumppredictor-tanzania.streamlit.app)) | Predict water pump operational status in Tanzania — multi-class classification for social impact | **79.9% accuracy** (XGBoost) | RF · XGBoost · LightGBM · Streamlit |
| [🏠 House Price Prediction](https://github.com/eboekenh/House_Price_ML_Light_GBM) | Kaggle competition — predict residential sale prices from 80+ features | **0.126 RMSLE** (Kaggle LB) | LightGBM · GridSearchCV |
| [🚢 Titanic Survival](https://github.com/eboekenh/Titanic_ML_Random_Forest) | Binary survival classification with feature engineering (title, family, age×class) | **82.7% accuracy** | Random Forest · GridSearchCV |
| [🩺 Diabetes Prediction](https://github.com/eboekenh/Diabetes_Prediction_ML_CART) | Predict diabetes onset with interpretable decision trees | ~75% accuracy | CART · Scikit-learn |
| [🎬 Movie Recommender](https://github.com/eboekenh/Movie_Recommendation_Algorithm) | Hybrid recommender: user-based + item-based collaborative filtering on MovieLens 20M | Top-10 hybrid recs | Pandas · Pearson CF |
| [⚡ Energy Analysis](https://github.com/eboekenh/Energy_Consumption_Analysis) ([live demo](https://ecems-energy-analysis.streamlit.app)) | Hourly energy consumption analysis with pattern detection and correlation | 4 analysis modules | Pandas · Matplotlib |

---

## 🛠️ Tech Stack

**RAG & AI Systems**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat)
![LangGraph](https://img.shields.io/badge/LangGraph-FF6B00?style=flat)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0078D4?style=flat)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=flat)

**ML & Data Science**  
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

**AI Tools for Prototyping**  
![ChatGPT](https://img.shields.io/badge/ChatGPT-74AA9C?style=flat)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat)
![Lovable](https://img.shields.io/badge/Lovable-FF5A79?style=flat)
![Replit](https://img.shields.io/badge/Replit-F26207?style=flat&logo=replit&logoColor=white)

**Full-Stack & Automation**  
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000?style=flat&logo=flask&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)
![Make.com](https://img.shields.io/badge/Make.com-6D00CC?style=flat)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat)

---

## 📬 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ecemboekenheide-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/ecemboekenheide)
[![GitHub](https://img.shields.io/badge/GitHub-eboekenh-181717?style=flat&logo=github&logoColor=white)](https://github.com/eboekenh)
