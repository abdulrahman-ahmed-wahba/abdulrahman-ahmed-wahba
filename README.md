# Abdulrahman Ahmed

**Machine Learning · RAG · Python**

I build end-to-end machine learning and RAG applications in Python: data cleaning, modeling, honest evaluation, API serving, and deployment. I measure every model against a simple baseline and state its limits openly.

## Featured projects

### [CVMate](https://github.com/abdulrahman-ahmed-wahba/cvmate) | [Live demo](https://cvmate-ml.streamlit.app)
A grounded retrieval-augmented generation (RAG) assistant for job applications — built as both a **FastAPI REST service** and a **Streamlit app**, containerized with **Docker Compose**.

- **CV upload & privacy:** parses PDF, DOCX, or TXT (up to 5 MB) in memory, strips emails and phone numbers before chunking, and drops any chunk with invented numbers or less than 80% source word overlap.
- **Swappable retrieval:** balanced ranking (top project chunks + top non-project chunks) using `gemini-embedding-001` behind a swappable retriever interface supporting **NumPy** and an in-memory **Qdrant** store.
- **Retrieval & answer checks:** `eval_retrieval.py` evaluates 11 queries (Hit@1: `0.91`, Hit@3: `1.00`, MRR: `0.95`, NumPy = Qdrant); API responses return `unsupported_numbers` and `banned_words` warnings; `evaluate.py` checks 5 LLM failure modes (missing skill, prompt injection, off-field job, baseline error reporting, cover-letter format), plus offline unit tests that need no API key.
- **Serving & extras:** 4 FastAPI endpoints (`GET /health`, `POST /cv`, `POST /answer`, `POST /letter`), `docker compose up --build` for API + UI, and a built-in **CV Builder** page that exports a one-column Word CV.

Built with Python, FastAPI, Pydantic, Qdrant, Gemini API, Docker Compose, pypdf, python-docx, and Streamlit.

### [Electricity Load Forecaster](https://github.com/abdulrahman-ahmed-wahba/electricity-load-forecaster) | [Live demo](https://electricity-load-forecaster-ml.streamlit.app/)
A web app where you upload hourly electricity consumption as a CSV. It cleans the data, trains a LightGBM model on it, measures accuracy on a part of your data the model has not seen, and forecasts the next 24 hours.

- Optional location lets the model use weather (Open-Meteo API) and public holidays.
- The accuracy check always avoids data leakage (time-based split, lagged features ≥ 24h) and compares the model with the simplest forecast, "same hour as yesterday".
- Limits are stated openly in the README: it was developed on a regional utility dataset, not a single factory.

Results on a held-out test year of public utility data (PJM / AEP, Aug 2017–Aug 2018):

| Setup | Mean absolute error |
|---|---|
| "Same hour as yesterday" (baseline) | about 935 MW |
| Model with actual weather & holidays | about 408 MW (2.7% of average load) |
| Model with simulated weather-forecast errors | about 430 to 550 MW |

Built with Python, pandas, LightGBM, scikit-learn, Open-Meteo API, and Streamlit.

## Other projects

- [MNIST Digit Classification](https://github.com/abdulrahman-ahmed-wahba/mnist-digit-classification): a fully connected neural network in Keras that reaches 97.5% accuracy on the test set, compared against baselines, with an error analysis.
- [Kaggle House Prices](https://github.com/abdulrahman-ahmed-wahba/house-prices-prediction-kaggle): house price prediction with Gradient Boosting and XGBoost for the Kaggle competition.
- [California Housing Price Prediction](https://github.com/abdulrahman-ahmed-wahba/House-price-prediction): California house price prediction with Linear Regression, Random Forest, and Gradient Boosting, with baselines, validation, and error analysis.

## Skills
- **Machine learning:** supervised learning, regression, classification, time-series forecasting, feature engineering, time-based splitting, cross-validation, baselines, error analysis
- **LLM & RAG applications:** retrieval-augmented generation (RAG), text embeddings, Qdrant (vector database), cosine-similarity & balanced retrieval, retrieval evaluation (Hit@k, MRR), prompt design, prompt-injection testing, answer verification, Gemini API
- **Backend & deployment:** FastAPI, Pydantic, Uvicorn, Docker, Docker Compose, Streamlit, Streamlit Community Cloud, Git, GitHub
- **Python & libraries:** Python, pandas, NumPy, scikit-learn, LightGBM, XGBoost, Keras, pypdf, python-docx

Learning PyTorch and SQL.

## Learning

- Completed the DeepLearning.AI Machine Learning Specialization (all 3 courses: supervised learning, neural networks, unsupervised learning, recommenders, and reinforcement learning).
- Completed CS50: Introduction to Computer Science (HarvardX).
- Currently studying SQL, PyTorch, and building production-ready ML/RAG APIs.

## About me

Background in agricultural engineering (Ain Shams University), with 3+ years of site experience on irrigation and landscape projects (2021 to 2025). Graduation project: Smart Irrigation System with IoT (ESP32, Python, C++, HTML/JavaScript). Now focused on machine learning and applied AI engineering.

## Contact

- LinkedIn: [linkedin.com/in/abdulrahman-ahmed-a1552121a](https://www.linkedin.com/in/abdulrahman-ahmed-a1552121a)
- Email: [abdulrahmanahmedwahba@gmail.com](mailto:abdulrahmanahmedwahba@gmail.com)
