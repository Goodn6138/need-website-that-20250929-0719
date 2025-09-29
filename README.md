# Simple Flask Website

This repository contains a minimal Flask application that serves a static HTML page.

## Files

- **index.html** – The frontend HTML page that displays a welcome message and the requested words.
- **app.py** – The Flask backend that serves `index.html` at the root URL (`/`).
- **requirements.txt** – Lists the required Python package (`flask`).
- **README.md** – This documentation.

## How to run

1. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
2. **Start the server**
   ```bash
   python app.py
   ```
3. Open your browser and navigate to `http://127.0.0.1:5000/` to see the webpage.

The page simply displays the phrase \"Hello, welcome to the site!\" and a short paragraph indicating that it shows the requested words.
