# AI E-commerce Recommender System

## Overview

This project has evolved into a sophisticated AI-powered e-commerce recommendation system, designed to mimic the user experience of major online retailers like Amazon. It features a multi-page Streamlit web application that provides personalized product discovery through advanced search, detailed product views, and a hybrid recommendation engine.

**Key Features:**

*   **Amazon-like User Interface:** A clean, intuitive design with a prominent search bar, product grids, and dynamic recommendation carousels.
*   **Intelligent Search:** Search for products by name, category, or descriptive tags.
*   **Detailed Product Pages:** View comprehensive product information including images, ratings, descriptions, specifications, customer reviews, and Q&A.
*   **Hybrid Recommendation Engine:** Combines multiple AI techniques for diverse recommendations:
    *   **Semantic Similarity (Query-based):** Recommends products semantically similar to your search query.
    *   **Semantic Similarity (Product-based):** Suggests items similar to a specific product you are viewing.
    *   **Neural Collaborative Filtering (NCF):** Provides personalized recommendations based on simulated user preferences and interactions.
*   **Optimized Performance:** Models are pre-trained and loaded on startup for faster application boot-up times.
*   **Modular Codebase:** Clear separation of concerns with dedicated scripts for data processing, model training, and application logic.

## Tech Stack

*   Python 3.10+
*   Pandas & NumPy for data manipulation
*   Sentence-transformers for semantic embeddings
*   TensorFlow/Keras for the NCF model
*   Streamlit for the interactive web application

## Installation

1.  **Clone the repository or download the project files.**

2.  **Create and activate a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the required libraries:**
    ```bash
    pip install -r requirements.txt
    ```

## How to Run

### 1. Train the AI Models

Before running the application, you need to train the AI models. This process generates the necessary embeddings and the NCF model file. You only need to run this once, or whenever you update the `dataset.csv` file.

```bash
python train.py
```

### 2. Run the Streamlit Web Application

After training the models, launch the interactive web application:

```bash
streamlit run app.py
```

Open your web browser and navigate to the local URL provided by Streamlit (usually `http://localhost:8501`).

## Project Structure

*   `app.py`: The main Streamlit web application.
*   `train.py`: Script for training and saving AI models (Sentence Transformer embeddings and NCF model).
*   `dataset.csv`: The product dataset, including details, tags, reviews, and Q&A.
*   `requirements.txt`: Lists all Python dependencies.
*   `.streamlit/config.toml`: Custom Streamlit theme configuration.
*   `product_df.csv`: Preprocessed product data used by the app.
*   `product_embeddings.npy`: Pre-computed semantic embeddings for products.
*   `ncf_model.keras`: The pre-trained Neural Collaborative Filtering model.
