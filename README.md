# Text String Extraction using Morphological Image Processing

## Project Overview
A web application that extracts text strings from images that have 
overlapping periodic background patterns using morphological image processing.

##  Tech Stack
- **Backend:** Python, Django 2.1
- **Image Processing:** OpenCV, NumPy
- **Database:** MySQL (PyMySQL)
- **Frontend:** HTML, CSS, JavaScript

##  Algorithm Pipeline
1. **Otsu's Thresholding** - Converts image to binary automatically
2. **Morphological Opening** - Removes periodic background patterns
3. **Erosion** - Destroys remaining noise
4. **Dilation** - Restores text size and fills gaps
5. **Contour Detection** - Removes leftover background shapes

## 💻 How to Run

### 1. Install Dependencies
pip install -r requirements.txt

### 2. Setup Database
Run the SQL queries inside DB.txt in MySQL

### 3. Run Server
python manage.py runserver

### 4. Open Browser
http://localhost:8000/index.html

##  Features
- User Registration and Login
- Image Upload
- Morphological Text Extraction
- Side by side comparison of original vs extracted image

##  Real World Applications
- Captcha solving
- Watermarked document scanning
- ID card text extraction
- Cheque scanning
- License plate recognition
