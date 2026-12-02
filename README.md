<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Oscar Zinetti. Data. Albert School, Mines de Paris." src="assets/banner-light.svg" width="100%">
</picture>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/oscar-zinetti-94b73b382) [![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/Oscetti)

Second-year data student at **Mines de Paris** × **Albert School**.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white) ![Dataiku](https://img.shields.io/badge/Dataiku-2AB1AC?style=flat-square) ![RAG](https://img.shields.io/badge/RAG-5F44AB?style=flat-square) ![LLM evaluation](https://img.shields.io/badge/LLM_evaluation-5F44AB?style=flat-square) ![Prompt injection defense](https://img.shields.io/badge/Prompt_injection_defense-5F44AB?style=flat-square) ![MCP](https://img.shields.io/badge/MCP-20232A?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

## LLM systems

- **[AI News Radar](https://github.com/Osceti/ai-news-radar):** a daily digest of the AI stories people discuss most on Hacker News. A GitHub Action collects them every morning, Gemini labels each one with a theme and a one-line summary, and a [dashboard](https://osceti.github.io/ai-news-radar/) tracks which topics rise or fade. I evaluated the classifier on a held-out sample: 73% accuracy, and I document where it still gets things wrong.

- **CV Committee:** can AI agents debate a CV and resist instructions hidden inside it? Team of four. I built CV reading (PDF, DOCX, TXT), blind anonymisation and the guard agent.
- **[RAG evaluation](https://github.com/Osceti/rag-eval)** ([dashboard](https://huggingface.co/spaces/Oscetti/rag-evaluation-dashboard)): my RAG system got 25/25 on its automatic checks, so I tested the test: error bars on every score, a paired test between configs (the "best" one only wins by one question, p = 1.00), and I read all 25 answers, which found 3 problems the checks missed. Each one became a new check. BM25, hybrid retrieval and the metrics are written from scratch. Built for the Albert School × Synchrone × Dataiku competition.

## Mobile

- **Proof:** what if every place in your address book was proven by a photo taken on site? I contribute fixes on the map, profile and search screens, and tests for the photo upload flow.

*CV Committee and Proof are private repositories. I'm happy to walk through the code in an interview.*
