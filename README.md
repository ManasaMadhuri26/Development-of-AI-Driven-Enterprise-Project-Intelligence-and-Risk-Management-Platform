# AI Project Intelligence & Risk Advisor

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115.0-green)
![Streamlit](https://img.shields.io/badge/Streamlit-1.36-red)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-XGBoost%20%7C%20CatBoost-orange)
![Generative AI](https://img.shields.io/badge/Generative%20AI-Google%20GenAI-purple)

An integrated, end-to-end platform for predicting, analyzing, and mitigating project risks using Machine Learning and Generative AI. This platform empowers both IT and Non-IT stakeholders with advanced schedule forecasting, what-if simulations, dependency analysis, and an intelligent RAG-powered chatbot.

---

## Key Features

- **Role-Based Access:** Dedicated workflows and dashboards for IT and Non-IT users.
- **AI Risk Prediction:** Leverages XGBoost and CatBoost to forecast project risks and project health.
- **Schedule Intelligence:** Deadline forecasting, milestone tracking, and delay impact analysis.
- **Dependency Tracking:** Critical path analysis using NetworkX to visualize bottlenecks.
- **What-If Simulation:** Safely test different scenarios such as budget cuts and resource constraints without affecting production data.
- **RAG Assistant:** A GenAI-powered chatbot using Google GenAI and Qdrant that acts as an intelligence advisor over uploaded project documents.
- **Interactive Dashboard:** Built with Streamlit for a rich and dynamic user experience.

--
## System Architecture

The architecture is decoupled into a reactive frontend, a robust API backend, machine learning predictive models, and a Generative AI intelligence layer.

```mermaid
flowchart TB

    subgraph UI["UI Layer - Streamlit"]
        A["Role-Based Dashboards"]
        B["Risk & Schedule Intelligence"]
        C["What-If Simulation"]
        D["Document Processing"]
        E["RAGBot Assistant"]
    end

    subgraph API["API Layer - FastAPI"]
        F["Project API"]
        G["Tasks & Dependencies API"]
        H["ML Inference Service"]
        I["Simulation Engine"]
        J["Document Parser"]
    end

    subgraph DATA["Data & AI Layer"]
        K[("Relational DB<br/>SQLite / PostgreSQL")]
        L["ML Models<br/>XGBoost, CatBoost"]
        M[("Vector DB<br/>Qdrant")]
        N["Generative AI<br/>Google GenAI"]
    end

    A --> F
    B --> H
    C --> I
    D --> J
    E --> J
    E --> N

    F --> K
    G --> K
    H --> L
    I --> K
    J --> M
    J --> N

```
## Technology Stack

- **Frontend:** Streamlit, Requests
- **Backend:** FastAPI, Pydantic, SQLAlchemy, Alembic, Uvicorn
- **Database:** SQLite (default for local execution), PostgreSQL supported
- **Machine Learning:** Scikit-Learn, XGBoost, CatBoost, NetworkX, Pandas, NumPy
- **Generative AI / NLP:** Google GenAI, Qdrant (Vector Database), PyPDF, docx2txt


