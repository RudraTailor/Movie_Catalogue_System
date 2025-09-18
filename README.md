# 🎬 Movie Catalogue – Flask + MongoDB App

# WIREFRAME 
![mongodbPLUSflask_wireframe](https://github.com/user-attachments/assets/5f047e24-5f3f-4573-aa9c-6eb5c0fbea44)


This is a simple web-based movie catalog app built using **Flask** (Python backend) and **MongoDB** (NoSQL database). Users can:

- Add movies with details like title, year, genre, director, rating (0–10), and actors.
- View a list of movies.
- Edit movie information.
- Delete movies from the catalog.
- Filter/search movies via API.

## ✅ Features Implemented

- RESTful API for all CRUD operations
- Rating validation (must be between 0 and 10)
- Complete input validation before saving to the database
- Data persistence with MongoDB
- Frontend form integration with backend API

## ⚙️ Requirements

- Python 3.10 or higher
- MongoDB installed and running locally
- Google Chrome or any modern web browser

## 📦 Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/mitresh-dabhi/Movie_Catalogue.git
cd Movie_Catalogue
```

### 2. Set Up a Virtual Environment

```bash
python -m venv env
env\Scripts\activate  # Windows
# or
source env/bin/activate  # macOS/Linux
```

### 3. Install Required Packages

```bash
pip install -r movie_catalog/requirements.txt
```

### 4. Start MongoDB Locally

Ensure MongoDB is installed and running.  
MongoDB should be listening on the default port: `mongodb://localhost:27017`.

### 5. Run the Flask App

```bash
cd movie_catalog
python app.py
```

Visit [http://localhost:5000](http://localhost:5000) in your browser.

## 📁 Project Structure

```
movie_catalog/
│
├── app.py               # Main Flask application
├── requirements.txt     # Python dependencies
├── static/
│   └── style.css        # CSS styling
├── templates/
│   ├── index.html       # Homepage UI
│   └── edit.html        # Edit movie page
└── README.md
```

## 💡 Notes

- Ratings are strictly validated to be between `0` and `10`.
- No data is stored unless all fields are valid and complete.
- Uses JSON API and HTML forms for input and updates.

## 🤝 Contributing

Make a new branch and work on it Never merge direcly, since everyone has the admin permission.


