# 🎵 – Mood-Based Song Recommendation System

## 📌 About the Project

**Paattu Finder** is a mood-based song recommendation web application developed using Python and Flask. It recommends songs based on the user's current mood, feelings, or search keywords.

Users can enter simple words or sentences describing how they feel, and the application suggests songs that match their mood using Natural Language Processing (NLP) and machine learning techniques.

## ✨ Features

- Search for songs based on mood and feelings.
- Get recommendations for different moods such as Happy, Sad, Romantic, and more.
- Understands related keywords and synonyms.
- Uses TF-IDF and Cosine Similarity to find relevant songs.
- Displays song names, artists, genres, and matching keywords.
- Provides Spotify and YouTube search links for recommended songs.
- Simple and responsive user interface.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| Pandas | Dataset handling |
| Scikit-learn | Machine learning |
| TF-IDF | Text feature extraction |
| Cosine Similarity | Song recommendation |
| HTML | Web page structure |
| CSS | Styling and design |
| CSV | Song dataset storage |

## ⚙️ How It Works

1. The user enters a mood, feeling, or keyword.
2. The application processes the search query.
3. Related keywords and synonyms are identified.
4. TF-IDF converts song information into numerical vectors.
5. Cosine Similarity compares the user's query with the song dataset.
6. The most relevant songs are displayed as recommendations.

## 📂 Project Structure

```text
Paattu-Finder/
│
├── app.py
├── songs.csv
├── requirements.txt
│
├── static/
│   └── style.css
│
└── templates/
    └── index.html
```

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Paattu-Finder.git
```

### 2. Navigate to the Project Folder

```bash
cd Paattu-Finder
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python app.py
```

### 7. Open in Browser

```text
http://127.0.0.1:5000/
```

## 📊 Dataset

The project uses a CSV dataset named `songs.csv`.

It contains 44 song records with the following columns:

- `song` – Song name
- `artist` – Artist name
- `genre` – Song genre
- `mood` – Associated mood
- `keywords` – Related descriptive keywords

## 💡 Example Searches

Users can try searches such as:

- I am feeling sad.
- I am in love.
- I want energetic songs.
- I miss someone.
- I want motivational songs.
- I feel lonely.
- I want peaceful music.

## 🔮 Future Enhancements

- Increase the size of the song dataset.
- Add more regional language songs.
- Integrate Spotify API for richer song information.
- Add user login and personalized recommendations.
- Improve recommendation accuracy.
- Add a music player integration.

## 👨‍💻 Author

**Your Name**

GitHub: https://github.com/YOUR-USERNAME

---<img width="931" height="483" alt="image" src="https://github.com/user-attachments/assets/35213ae0-1958-4a82-beb5-e5313df04f4d" />


⭐ If you like this project, consider giving the repository a star!

