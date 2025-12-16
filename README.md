# 🧠 Topic Analysis in Text Corpora using NLP (LLM-SSC)

## 🎯 Objective

This project aims to **automatically extract themes** (or _topics_) from a text corpus (such as YouTube comments or rap lyrics) using **Natural Language Processing (NLP)** and **unsupervised learning** techniques.

The goal is to answer the following question:  
**What are the main subjects discussed in a corpus without knowing the categories in advance?**
To achieve this, we developed an easy-to-access and user-friendly web application (open source) allowing social science researchers to use it intuitively.

---

## 🧪 Methodology

1. **Preprocessing** of texts (cleaning, stopwords, noise words)
2. **Vectorization** of texts with `SentenceTransformer` 
3. **Dimensionality reduction** with PCA or umap
4. **Unsupervised clustering** with KMeans or hdbscan
5. **Topic extraction** via BERTopic and c-TF-IDF
6. **Export** of results to CSV + interactive visualization with Plotly
7. **Web app** developed with `streamlit`

To see the final pipeline implementation: [Clustering_BERTopic](./TextClusteringProject/Clustering_BERTopic.py).  
To better understand its implementation, you can look at the dedicated notebook: [Notebook_clustering](./TextClusteringProject/NoteBook_Clustering.ipynb).

---
# 🛠️ Launching the project

## 1. Go to our web app

Usage should be clear and intuitive! (otherwise we haven't achieved what we wanted 😉):  
 https://projet-activetigger-251988-user.lab.groupe-genes.fr/

---

## Launching the project locally

If you prefer to launch it locally, here are the steps to follow.

## 1. Install dependencies

First, create an environment if you wish:

```bash
python3 -m venv .venv
```
Activate your environment. 

On **maxOS/Linux** : at the project root

```bash
source .venv/bin/activate
```

On **Windows** :

```bash
.venv\Scripts\Activate.ps1
```

Install dependencies in your environment:

```bash
pip install pandas numpy plotly nltk bertopic sentence-transformers scikit-learn hdbscan umap-learn streamlit
```
## 2. Save the streamlit_app folder on your PC  

Save it in your project folder. Warning: make sure that streamlit_app.py and Clustering_BERTopic.py are indeed in the same folder.

## 3. ~ YourProject/streamlit_app

Type the following command to launch the app and use it:

```bash
streamlit run streamlit_app.py
```

---

# Poster

![our poster](./Documentation/Images/poster.png)  
