# Hi, I'm Aishvi 👋

**Data Scientist Intern at RAEH** (a physiological AI and wearable biosignal startup) ·

*B.Tech in Electronics & Communication Engineering* (2025, CGPA 8.9) · New Delhi, India

I build machine learning and LLM applications end to end, from messy raw data to something you can actually run. At work, I test models on unseen data to improve how well they generalise. Outside it, I like taking something I've just learned and turning it into a project I can poke at, break and make better. My favourite moment is watching code turn into something that feels a little like art.

[LinkedIn](https://www.linkedin.com/in/aishvi-tomar-364997215)

## Featured projects

### 1. [ASHAA: Grounded Medical Assistant for India](https://github.com/aishvihere/ashaa-health-assistant) · [Live demo](https://ashaa-health-assistant.duckdns.org)
A multi-agent RAG assistant that answers health and nutrition questions from trusted sources (ICMR, WHO/CDC, MedlinePlus), cites them, and says so when they don't cover the question.
- Safety first: an emergency guard, local PII redaction, a lab-report reader and human approval before health calculators run
- Evaluated with LangSmith: context precision 0.94, faithfulness 0.84, and 25/25 emergencies caught on a 50-case guard eval
- Deployed on AWS EC2 with Docker, Caddy and FastAPI

`LangGraph` `Qdrant` `FastAPI` `OpenAI` `Presidio` `Docker` `AWS`

### 2. [AI Meeting & Video Assistant](https://github.com/aishvihere/ai-video-assistant)
Turns a YouTube link, meeting recording or audio file into a summary, action items, decisions and questions, with a chat to ask follow-ups about the transcript. Supports English and Hinglish.

`LangChain` `Whisper` `Sarvam AI` `ChromaDB` `Pydantic` `Streamlit`

### 3. [Sleep Apnea Detection from ECG](https://github.com/aishvihere/sleep-apnea-ecg-detection)
Flags sleep apnea minute by minute from a single-lead ECG: signal filtering, HRV, frequency-domain and nonlinear features, and XGBoost explained with SHAP. Validated with leave-one-subject-out cross-validation (ROC-AUC 0.76), with limitations documented.

`Python` `SciPy` `XGBoost` `Optuna` `SHAP`

### 4. [Forest and Air Quality Forecasting for India](https://github.com/aishvihere/deforestation-aqi-forecasting) · [Live demo](https://forecastcoverair.streamlit.app/)
Forecasts Delhi's air quality up to seven days ahead, plus state-wise tree cover loss and forest carbon emissions, in a Streamlit dashboard. Next-day AQI error (RMSE) is 18.6% lower than a "same as today" baseline on a later test period; the annual forest models don't beat "previous year", and the project says so.

`Python` `scikit-learn` `XGBoost` `Streamlit` `Plotly` `pytest`

## More projects

| Project | What it is |
|---|---|
| [LangGraph Agentic AI](https://github.com/aishvihere/langgraph-agentic-ai) | Mini learning projects, such as an essay analyser, a chatbot with memory and a tweet generator, where I apply my understanding of LangGraph fundamentals |
| [Bank Management Project](https://github.com/aishvihere/Bank-management-Project) | REST API for accounts, deposits and withdrawals, built with FastAPI and OOP |
| [Student Salary Prediction](https://github.com/aishvihere/Student-Salary-Prediction) | Gradient boosting model that predicts salary from student profile data |
| [Working with Pipelines](https://github.com/aishvihere/Working-with-pipelines) | scikit-learn pipelines and transformers on the Titanic dataset |
| [Learning DVC](https://github.com/aishvihere/learning_DVC) | Hands-on practice with data version control using DVC and Git |

## Toolbox

- **Languages & data:** Python, SQL, MySQL, pandas, NumPy, Tableau
- **Machine learning:** scikit-learn, XGBoost, PyTorch, Keras, Transformers, CNN/LSTM/GRU
- **LLMs & agents:** LangGraph, LangChain, RAG, Qdrant, ChromaDB, FAISS, OpenAI API, LangSmith
- **Deployment:** FastAPI, Docker, AWS EC2, Streamlit, Git

## Currently learning

- MLOps systems: data and model versioning with DVC, experiment tracking and CI/CD
- Ready-to-deploy tools for taking models and LLM apps to production
- More about evaluating LLM agents properly instead of eyeballing outputs

## Beyond the code

Editorial Committee Chairperson at IEEE SOC (2024), where I took the annual ICON magazine from planning to publication, and 1st Runner-Up at the CODE4CAUSE Hackathon (2023).
