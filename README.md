# Deepak Battula

Final-year B.Tech student in Computer Science Engineering (Artificial Intelligence) at G. Pullaiah College of Engineering and Technology, graduating in May 2027. Looking for AI/ML internships and entry-level roles in Bengaluru.

I build AI systems that show their evidence: answers cite a source, calculations run in code, and I measure what fails as well as what works.

[LinkedIn](https://linkedin.com/in/deepakbattula) · [Portfolio](https://new-portfolio-virid-iota.vercel.app/) · [Email](mailto:deepakbattula@outlook.com)

## Projects

### [Financial Research Agent](https://github.com/deepakachyutha/financial-research-agent)

A LangGraph workflow that researches US companies from SEC filings, financial statements, prices and news. Every claim must cite evidence, and a rule-based fact checker removes the ones it doesn't support.

- On test claims from 10 companies, the checker accepted all 146 true statements and caught at least 98% of wrong numbers, directions and citations. It still misses some invented causes.
- Built with LangGraph, FastAPI, PostgreSQL with pgvector, Streamlit and Docker.

### [Financial Document Intelligence](https://github.com/deepakachyutha/financial-document-intelligence) · [Live demo](https://financial-document-intelligence-wgbj.onrender.com)

Answers questions about annual reports, with a link to the source page and the calculation behind each figure. It refuses when the report has no evidence.

- On 100 FinQA questions, hybrid search with reranking raised Recall@5 from 0.68 with keyword search to 0.83.
- Built with FastAPI, sentence-transformers, PyMuPDF and Docker.

### [Software Specification Generator](https://github.com/deepakachyutha/the-AI-signal) · [Live demo](https://the-ai-signal-deepakbattula.streamlit.app)

Turns a plain-English product idea into a structured specification with Gemini, then checks that the database, API and interface designs agree and tries to repair what fails.

Also: [SHL Assessment Recommender](https://github.com/deepakachyutha/SHL_assessment_recommender), a rule-based FastAPI service that suggests hiring assessments from a job description.

## Research

**[A Reliability-Aware and Explainable Framework for Traffic Severity Prediction](https://github.com/deepakachyutha/A-Reliability-Aware-and-Explainable-Framework-for-Traffic-Severity-Prediction)** · [Live demo](https://strada-traffic-risk-analysis-project.streamlit.app)

Presented at ETECIS 2026, an IEEE conference, in December 2026. It combines a Random Forest with a reliability index and safety rules, so that uncertain predictions are treated with caution. Tested on samples of the 7.7-million-record US Accidents dataset.

**Squat form classification from pose data**

Co-author, manuscript in preparation. I work on feature engineering, evaluation and explainability.

## Experience

**AI & Application Development Lead Intern**, Onyatrips (Aug – Nov 2026)

- Led a 10-member team: assigned tasks, reviewed progress and coordinated frontend and backend work.
- Built backend API endpoints and app screens for the company's Flutter app, starting as an App Developer Intern.

**AI Application Developer Intern**, Rejolt EdTech (Sep 2025 – Feb 2026)

- Ran machine learning experiments on large traffic accident datasets with scikit-learn.
- Developed the severity models and reliability index behind the traffic research above.

**Data Science Intern**, Linga Pathology Laboratory (Sep 2025)

- Turned thousands of pathology reports into anonymised, structured datasets in PostgreSQL.
- Built models for patient turnover and doctor referral analysis.

## Skills

| Area | Tools |
|---|---|
| Languages | Python, SQL |
| Machine learning | scikit-learn, XGBoost, SHAP, pandas, NumPy |
| LLMs and retrieval | LangGraph, LangChain, RAG, embeddings, pgvector, Gemini API |
| Backend and apps | FastAPI, Flask, PostgreSQL, MongoDB, Streamlit, Flutter |
| Delivery | Git, Docker, GitHub Actions, pytest |
| Familiar with | PyTorch, TensorFlow, Hugging Face Transformers |

## Certifications and training

- Siemens Data Science Master Program, AICTE EduSkills (May 2026)
- SmartBridge AI/ML Virtual Internship (May – Jul 2026)
- Google AI-ML Virtual Internship, AICTE EduSkills: guided TensorFlow projects in image classification and object detection
- IIT Bombay AI/ML workshop (Dec 2025)
- National Cadet Corps B Certificate, Army Wing
