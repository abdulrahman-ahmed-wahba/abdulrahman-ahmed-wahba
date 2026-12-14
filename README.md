# Abdulrahman Ahmed

**Machine Learning · Python**

I build end-to-end machine learning projects in Python: data cleaning, modeling, honest evaluation, and deployment. I measure every model against a simple baseline and state its limits openly.

## Featured project

### [CVMate](https://github.com/abdulrahman-ahmed-wahba/cvmate) | [Live demo](https://cvmate-ml.streamlit.app)
A retrieval-augmented generation (RAG) assistant for job applications. You paste a job description, and it answers an application question or drafts a cover letter using only facts retrieved from a CV (text embeddings, cosine-similarity retrieval, Gemini API).

- Balanced retrieval: the top project chunks plus the top non-project chunks, because generic skill sections were ranking above projects.
- Prompt rules against invented claims, checked with a missing skill, a hidden instruction inside the job text, and a job outside the CV's field. The README lists what still fails.
- The demo runs on a sample CV, and each user enters their own free Gemini API key.

Built with Python, Gemini API, embeddings, and Streamlit.

### [Electricity Load Forecaster](https://github.com/abdulrahman-ahmed-wahba/electricity-load-forecaster) | [Live demo](https://electricity-load-forecaster-ml.streamlit.app/)

A web app where you upload hourly electricity consumption as a CSV. It cleans the data, trains a LightGBM model on it, measures accuracy on a part of your data the model has not seen, and forecasts the next 24 hours.

- Optional location lets the model use weather and public holidays.
- The accuracy check always compares the model with the simplest forecast, "same hour as yesterday".
- Limits are stated openly in the README: it was developed on a regional utility dataset, not a single factory.

Results on a held-out test year of public utility data:

| Setup | Mean absolute error |
|---|---|
| "Same hour as yesterday" (baseline) | about 935 MW |
| Model with actual weather | about 408 MW (2.7% of average load) |
| Model with simulated weather-forecast errors | about 430 to 550 MW |

Built with Python, pandas, LightGBM, scikit-learn, and Streamlit.

## Other projects

- [MNIST Digit Classification](https://github.com/abdulrahman-ahmed-wahba/mnist-digit-classification): a fully connected neural network in Keras that reaches 97.5% accuracy on the test set, compared against baselines, with an error analysis.
- [Kaggle House Prices](https://github.com/abdulrahman-ahmed-wahba/house-prices-prediction-kaggle): house price prediction with Gradient Boosting and XGBoost for the Kaggle competition.
- [California Housing Price Prediction](https://github.com/abdulrahman-ahmed-wahba/House-price-prediction): California house price prediction with Linear Regression, Random Forest, and Gradient Boosting, with baselines, validation, and error analysis.

## Skills
- **Machine learning:** supervised learning, regression, classification, time-series forecasting, feature engineering, cross-validation, baselines, error analysis
- **LLM applications:** retrieval-augmented generation (RAG), text embeddings, cosine-similarity retrieval, prompt design, prompt-injection testing, Gemini API
- **Python and libraries:** pandas, NumPy, scikit-learn, LightGBM, XGBoost, Keras
- **Tools:** Streamlit, Git and GitHub

Learning PyTorch.

## Learning

- Completed the DeepLearning.AI Machine Learning Specialization (all 3 courses: supervised learning, neural networks, unsupervised learning, recommenders, and reinforcement learning).
- Currently studying how large language models work and retrieval-augmented generation (RAG).

## About me

Background in agricultural engineering (Ain Shams University), with 3+ years of site experience on irrigation and landscape projects (2021 to 2025). Now focused on machine learning.

## Contact

- LinkedIn: [linkedin.com/in/abdulrahman-ahmed-a1552121a](https://www.linkedin.com/in/abdulrahman-ahmed-a1552121a)
- Email: [abdulrahmanahmedwahba@gmail.com](mailto:abdulrahmanahmedwahba@gmail.com)
