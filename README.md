# 🎬 FlixRec - Movie Recommendation System

## 📌 Overview

FlixRec is a content-based movie recommendation system that suggests movies similar to the one selected by the user. It uses natural language processing (NLP) techniques and cosine similarity to identify movies with similar features and displays their posters using the TMDB API.

The application is built with Python and deployed using Streamlit.

---

## ✨ Features

* Recommend movies based on content similarity
* Display movie posters using the TMDB API
* Interactive web interface built with Streamlit
* Fast recommendations using precomputed similarity scores
* Clean and user-friendly interface

---

## 🛠️ Tech Stack

* Python
* Streamlit
* Pandas
* NumPy
* Scikit-learn
* NLTK
* TMDB API
* Pickle

---

## 📂 Dataset

This project uses the TMDB 5000 Movies Dataset.

The dataset contains information such as:

* Movie title
* Genres
* Keywords
* Cast
* Crew
* Overview

These features are combined to generate meaningful movie recommendations.

---

## ⚙️ How It Works

1. Load the movie dataset.
2. Preprocess and clean the data.
3. Combine important textual features into a single representation.
4. Apply text vectorization using CountVectorizer.
5. Compute cosine similarity between movie vectors.
6. When a user selects a movie, retrieve the most similar movies.
7. Fetch movie posters from the TMDB API and display the recommendations.


## 📁 Project Structure

```
FlixRec/
│
├── app.py
├── requirements.txt
├── artifacts/
│   ├── movie_list.pkl
│   └── similarity.pkl
├── archive/
│   ├── tmdb_5000_movies.csv
│   └── tmdb_5000_credits.csv
├── images/
├── README.md
└── ...
```

---

## 🌐 Live Demo

https://flixrec-5hbktqpewqo2saq6unms7y.streamlit.app/


## 👨‍💻 Author

Nanda Kishore K S

GitHub: https://github.com/N-K7

