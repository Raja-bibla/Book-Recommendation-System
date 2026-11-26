
<div align="center">

# 📚 Book Recommendation System

### Discover your next favourite book through Machine Learning.

An intelligent book discovery engine powered by collaborative filtering,
cosine similarity and data-driven popularity ranking.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

**271K+ Books · 1.14M+ Ratings · 278K+ Users**

[Overview](#overview) •
[Architecture](#system-architecture) •
[ML Approach](#machine-learning-approach) •
[Installation](#getting-started)

</div>

---

## Overview

Finding the right book in a collection containing hundreds of thousands
of titles can be overwhelming.

This project explores how historical user-book interactions can be
transformed into meaningful recommendations using machine learning.

The system combines two recommendation approaches:

- **Popularity-Based Filtering** — Discover highly rated books backed
  by substantial reader feedback.
- **Item-Based Collaborative Filtering** — Discover similar books
  based on historical user-rating patterns.

The recommendation engine is integrated into a Flask web application,
providing an interactive interface for book discovery.

---

## Dataset at a Glance

| Dataset | Records |
| :--- | ---: |
| Books | 271,360 |
| Users | 278,858 |
| Ratings | 1,149,780 |
| Books in similarity matrix | 706 |
| Similarity matrix dimensions | 706 × 706 |
| Popular book recommendations | 50 |
| Similar books per query | 4 |

These figures are based on the dataset dimensions and outputs
recorded in the preprocessing notebook.

---

## Key Features

- Discover the top 50 popular books.
- Generate recommendations from historical reader behaviour.
- Retrieve four similar books for a supported book title.
- Display book covers, titles and author information.
- Apply data filtering to reduce noisy and sparse interactions.
- Precompute cosine similarity scores for efficient retrieval.
- Load serialized recommendation artifacts without retraining
  the pipeline for each request.
- Access recommendations through a Bootstrap-based web interface.

---

## System Architecture

```mermaid
flowchart TD
    A[Books, Users and Ratings Dataset] --> B[Data Analysis and Preprocessing]
    B --> C[Popularity-Based Filtering]
    B --> D[Collaborative Filtering]
    C --> E[Top 50 Books]
    D --> F[Book-User Rating Matrix]
    F --> G[Cosine Similarity]
    G --> H[706 x 706 Similarity Matrix]
    E --> I[Serialized Pickle Artifacts]
    H --> I
    I --> J[Flask Application]
    J --> K[Web Interface]
    K --> L[Book Recommendations]
```

The architecture separates offline data processing from online
recommendation serving. Similarity scores are computed beforehand
and loaded when the application starts.

---

## Machine Learning Approach

### 1. Exploratory Data Analysis

The preprocessing notebook examines:

- Dataset dimensions
- Missing values
- Duplicate records
- User-book interactions
- Rating distributions through aggregated statistics
- Book metadata

Book metadata and rating records are merged using ISBN as the
common identifier.

### 2. Popularity-Based Recommendation

The popularity engine identifies books with substantial reader
feedback and high average ratings.

The pipeline:

1. Group ratings by book title.
2. Calculate the total rating count for each book.
3. Calculate its average rating.
4. Retain books with at least 250 rating records.
5. Sort books by average rating in descending order.
6. Select the top 50 titles.

This approach provides a discovery mechanism for users who have
not yet selected a book.

### 3. Item-Based Collaborative Filtering

Collaborative filtering recommends books based on similarities
in historical user interactions rather than relying exclusively
on book descriptions or genres.

To reduce sparsity:

- Retain users with more than 200 rating records.
- Retain books with at least 50 ratings from the filtered users.
- Construct a book-user pivot table.
- Represent missing interactions using zero.

Each book is represented as a vector of user ratings.

### 4. Cosine Similarity

Cosine similarity measures the similarity between two book vectors
by comparing their orientation in a multidimensional space.

$$
\text{Similarity}(A,B) =
\frac{A \cdot B}{\|A\|\|B\|}
$$

Where:

- A and B represent two book-rating vectors.
- The numerator represents their dot product.
- The denominator normalizes their magnitudes.

The system computes pairwise similarity using Scikit-learn.

The resulting similarity matrix has dimensions **706 × 706**.

### 5. Recommendation Retrieval

When a supported book title is submitted:

1. Locate the book in the pivot table.
2. Retrieve its corresponding similarity scores.
3. Rank books by descending similarity.
4. Skip the first ranked result, intended to exclude the query book.
5. Retrieve the next four recommendations.
6. Return book titles, authors and cover images.

---

## Example Recommendation

The preprocessing notebook records the following result for
George Orwell's **1984**:

| Recommended Book | Author |
| :--- | :--- |
| Animal Farm | George Orwell |
| The Handmaid's Tale | Margaret Atwood |
| Brave New World | Aldous Huxley |
| The Vampire Lestat | Anne Rice |

These recommendations are generated from user-rating similarities,
not manually curated genre rules.

---

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Recommendation Algorithm | Collaborative Filtering |
| Similarity Metric | Cosine Similarity |
| Backend | Flask |
| Frontend | HTML, CSS, Bootstrap |
| Template Engine | Jinja2 |
| Serialization | Pickle |
| Experimentation | Jupyter Notebook |
| WSGI Server | Gunicorn |

---

## Project Structure

```text
Book-Recommendation-System/
│
├── templates/
│   ├── index.html
│   └── recommend.html
│
├── app.py
├── book-recommender-system.ipynb
├── books.pkl
├── popular.pkl
├── pt.pkl
├── similarity_scores.pkl
├── requirements.txt
├── Procfile
├── .gitignore
└── README.md
```

| File | Purpose |
| :--- | :--- |
| app.py | Flask application and recommendation routes |
| book-recommender-system.ipynb | Data analysis and ML pipeline |
| books.pkl | Serialized book metadata |
| popular.pkl | Popularity-based recommendations |
| pt.pkl | Book-user rating matrix |
| similarity_scores.pkl | Precomputed cosine similarity matrix |
| index.html | Popular books interface |
| recommend.html | Recommendation search interface |
| requirements.txt | Runtime dependencies |
| Procfile | Gunicorn application startup configuration |

---

## Getting Started

### Prerequisites

- Python
- pip
- Git

### 1. Download the repository

```bash
git clone https://github.com/Raja-bibla/Book-Recommendation-System.git
cd Book-Recommendation-System
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
```

Activate on macOS or Linux:

```bash
source .venv/bin/activate
```

Activate on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the application

```bash
python3 app.py
```

### 5. Open the application

Navigate to:

```text
http://127.0.0.1:5000
```

The existing serialized artifacts allow the application to serve
recommendations without rerunning the preprocessing notebook.

Use only trusted pickle files, as loading untrusted pickle artifacts
can execute arbitrary code.

---

## Application Routes

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | / | Displays popular books |
| GET | /recommend | Opens the recommendation interface |
| POST | /recommend_books | Returns similar books for a submitted title |

---

## Design Decisions

### Why Collaborative Filtering?

It captures relationships between books through reader behaviour,
without requiring detailed textual descriptions for every title.

### Why Cosine Similarity?

It provides a straightforward way to compare high-dimensional
rating vectors based on their relative orientation.

### Why Precompute Similarity?

Computing the similarity matrix offline avoids repeating the
pairwise calculation for every incoming recommendation request.

### Why Popularity-Based Filtering?

It provides a useful starting point for users who have not
selected a book or established a preference.

---

## Limitations

The current implementation has several opportunities for improvement:

- Recommendations are limited to books present in the filtered matrix.
- Book queries require an exact title match.
- Unknown titles are not yet handled gracefully.
- Popularity-based rankings may favour widely rated books.
- The similarity matrix becomes increasingly expensive as
  the number of books grows.
- Recommendation quality has not yet been evaluated using
  held-out ranking metrics.
- Missing interactions are represented as zero, which may
  influence similarity calculations.
- Some externally hosted book cover images may become unavailable.

---

## Future Roadmap

- [ ] Add fuzzy search and title autocomplete.
- [ ] Handle unknown book titles gracefully.
- [ ] Introduce content-based recommendations.
- [ ] Build a hybrid recommendation engine.
- [ ] Evaluate Precision@K, Recall@K and NDCG@K.
- [ ] Introduce sparse matrix representations.
- [ ] Add user accounts and reading preferences.
- [ ] Expose recommendations through a JSON REST API.
- [ ] Containerize the application using Docker.
- [ ] Add automated tests and CI/CD.
- [ ] Deploy a publicly accessible live demo.

---

## Reproducing the ML Pipeline

The Jupyter notebook documents the complete data processing and
recommendation generation workflow.

To reproduce the pipeline, obtain the original dataset files:

- books.csv
- users.csv
- ratings.csv

Install the additional notebook dependencies:

```bash
pip install jupyter scikit-learn
```

Launch Jupyter:

```bash
jupyter notebook
```

Open `book-recommender-system.ipynb` and execute the cells in order.

The notebook generates the serialized artifacts used by
the Flask application.

The original CSV datasets are not included in this repository.

---

## Acknowledgements and Attribution

This repository is an independently maintained import of an existing
Book Recommendation System project.

Credit belongs to the original developers and dataset providers.

Original source: [DheekshaReddy / Book Recommendation project](https://github.com/DheekshaReddy)

Redistribution and reuse are subject to the original project's
permissions and applicable dataset terms.

---

<div align="center">

### Turning millions of reader interactions into meaningful book discoveries.

**Machine Learning · Recommendation Systems · Data Science**

⭐ If you find this project useful, consider starring the repository.

</div>
