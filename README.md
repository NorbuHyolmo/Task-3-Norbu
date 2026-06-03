# AI Recommendation System — Tech Stack Recommender

A content-based filtering recommendation system that maps a user's skills to the most relevant job roles using TF-IDF vectorization and Cosine Similarity. This is Project 3 of the DecodeLabs AI Industrial Training Kit (Batch 2026).

---

## 📌 About the Project

This project demonstrates the fundamental pipeline of a recommendation engine — from ingesting user preferences, to scoring, sorting, and filtering results. Given a set of skills, the system recommends the top 3 most relevant job roles from a curated dataset.

---

## ⚙️ How It Works

The project follows the **IPO (Input → Process → Output)** model:

1. **Input** — User provides a minimum of 3 skills
2. **Vectorization** — Skills are converted into TF-IDF weighted vectors
3. **Scoring** — Cosine Similarity is calculated between the user vector and all job role vectors
4. **Sorting** — Results are ranked in descending order by similarity score
5. **Filtering** — Top 3 most relevant job roles are returned

---

## ✅ Features

- Content-based filtering — no user history required
- TF-IDF vectorization — rewards specific skills, penalizes common ones
- Cosine Similarity scoring — measures orientation of skill vectors, not just word count
- Top-N filtering — returns only the most relevant results
- Custom curated dataset with 9 technical job roles

---

## 💬 Sample Output

```
Enter your skills (comma separated): Python, AI, Deep Learning, NLP, Machine Learning

Top 3 job recommendations:

1. AI Engineer — Match Score: 0.82
2. Data Scientist — Match Score: 0.32
3. ML Engineer — Match Score: 0.25
```

---

## 🚀 How to Run

1. Clone the repository
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```bash
jupyter notebook AI_Recommendation_System.ipynb
```

---

## 🗂️ Dataset

`raw_skills.csv` — a curated dataset of 9 technical job roles and their associated skills:

| Job Role | Key Skills |
|----------|-----------|
| Data Scientist | Python, SQL, Machine Learning, Statistics |
| DevOps Engineer | AWS, Docker, Kubernetes, CI/CD |
| Backend Developer | Python, Java, SQL, APIs, REST |
| Frontend Developer | JavaScript, React, CSS, HTML |
| Cloud Architect | AWS, Azure, Cloud, Automation |
| ML Engineer | Python, Scikit-learn, MLOps, Data Pipelines |
| Data Analyst | SQL, Excel, Python, Data Visualization |
| Cybersecurity Engineer | Networking, Security, Linux, Encryption |
| AI Engineer | Python, AI, Deep Learning, NLP, TensorFlow |

---

## 🛠️ Built With

- Python 3
- scikit-learn
- Pandas
- Jupyter Notebook

---

## 📚 Key Concepts Demonstrated

- Content-based filtering vs collaborative filtering
- TF-IDF vectorization and why it outperforms simple word counting
- Cosine Similarity and why it outperforms Euclidean distance for text
- The 4-step recommendation pipeline: Ingestion → Scoring → Sorting → Filtering

---

