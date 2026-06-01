# 🎬 Movie Recommendation System

A Machine Learning based Movie Recommendation System that suggests similar movies based on user selection using Content-Based Filtering and Cosine Similarity. The application provides movie recommendations along with movie posters fetched from the TMDB API.

---

## 🚀 Features

- 🔍 Search movies by title
- 🎯 Get personalized movie recommendations
- 🖼️ Display movie posters dynamically
- ⚡ Fast recommendation generation using Cosine Similarity
- 🎨 Interactive user interface built with Streamlit
- 📊 Content-Based Filtering approach
- 🧠 NLP-based text preprocessing and vectorization

---

## 🛠️ Tech Stack

### Programming Language
- Python

### Libraries & Frameworks
- Pandas
- NumPy
- Scikit-Learn
- NLTK
- Streamlit
- Pickle

### Machine Learning Concepts
- Content-Based Filtering
- Text Vectorization
- Cosine Similarity
- Natural Language Processing (NLP)

### API
- TMDB (The Movie Database) API

---

## 📂 Project Structure

```bash
Movie-Recommendation-System/
│
├── app.py
├── movie_list.pkl
├── similarity.pkl
├── movies.pkl
├── requirements.txt
├── README.md
│
├── notebooks/
│   └── movie_recommendation.ipynb
│
└── assets/
    └── screenshots
```

---

## ⚙️ How It Works

### 1. Data Collection
Movie data is collected from the TMDB dataset.

### 2. Data Preprocessing
- Handling missing values
- Combining important features
- Text cleaning
- Feature extraction

### 3. Vectorization
Movies are converted into vectors using:

- Count Vectorizer
- NLP preprocessing techniques

### 4. Similarity Calculation

The similarity between movies is calculated using:

\[
Cosine Similarity
\]

This helps identify movies with similar content.

### 5. Recommendation Generation

When a user selects a movie:
- Find its vector representation
- Calculate similarity scores
- Return top similar movies

---

## 📥 Installation

### Clone Repository

```bash
git clone https://github.com/AdityaSrivastava20/Movie-Recommendation-System.git
```

### Navigate to Project Folder

```bash
cd Movie-Recommendation-System
```

### Create Virtual Environment

```bash
python -m venv myenv
```

### Activate Environment

#### Windows

```bash
myenv\Scripts\activate
```

#### Linux/Mac

```bash
source myenv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

After running, open:

```bash
http://localhost:8501
```

---

## 📸 Screenshots

### Home Page

Add screenshot here:

```md
![Home Page](screenshots/home.png)
```

### Recommendations

```md
![Recommendations](screenshots/recommendations.png)
```

---

## 📊 Machine Learning Workflow

```text
Dataset
   │
   ▼
Data Cleaning
   │
   ▼
Feature Engineering
   │
   ▼
Text Vectorization
   │
   ▼
Cosine Similarity Matrix
   │
   ▼
Movie Recommendation
   │
   ▼
Streamlit UI
```

---

## 🔑 TMDB API Setup

1. Create an account on TMDB.
2. Generate an API key.
3. Replace your API key in the project file.

Example:

```python
api_key = "YOUR_TMDB_API_KEY"
```

---

## 🎯 Future Improvements

- User Authentication
- Collaborative Filtering
- Hybrid Recommendation System
- Movie Trailers Integration
- Watchlist Feature
- User Ratings System
- Genre-Based Filtering
- AI-powered Recommendations

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit changes

```bash
git commit -m "Added new feature"
```

4. Push changes

```bash
git push origin feature-name
```

5. Create a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

### Aditya Srivastava

- GitHub: https://github.com/AdityaSrivastava20
- LinkedIn: Add Your LinkedIn Profile

---

## ⭐ Support

If you found this project useful:

⭐ Star the repository

🍴 Fork the project

📢 Share it with others

---

### Made with ❤️ using Python, Machine Learning, and Streamlit
