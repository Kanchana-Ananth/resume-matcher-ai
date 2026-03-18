# 🚀 Resume Matcher AI

An AI-powered web application that compares resumes with job descriptions and calculates a **match score** using Natural Language Processing (NLP).

---

## 📌 Features

* 📄 Upload PDF Resume
* 📝 Enter Job Description
* 🤖 AI-based similarity scoring (Sentence Transformers)
* 📊 Displays match percentage
* 🎨 Clean and modern UI (Flask + HTML + CSS)

---

## 🧠 How It Works

1. Extracts text from the uploaded resume (PDF)
2. Converts both resume & job description into embeddings
3. Uses cosine similarity to compare them
4. Outputs a match score (%)

---

## 🛠️ Tech Stack

* **Frontend:** HTML, CSS
* **Backend:** Flask (Python)
* **AI/NLP:** Sentence Transformers
* **Libraries:**

  * scikit-learn
  * pymupdf
  * transformers

---

## 📂 Project Structure

```
resume-matcher-ai/
│── app.py
│── pyproject.toml
│── templates/
│     └── index.html
│── static/
│     └── style.css
│── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Kanchana-Ananth/resume-matcher-ai.git
cd resume-matcher-ai
```

---

### 2️⃣ Create virtual environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

---

### 3️⃣ Install dependencies

```bash
pip install flask pymupdf scikit-learn sentence-transformers
```

---

### 4️⃣ Run the application

```bash
python app.py
```

---

### 5️⃣ Open in browser

```
http://127.0.0.1:5000
```

---

## 📸 Screenshots (Optional)

*Add your project screenshots here*

---

## 🎯 Future Improvements

* 🔄 Drag & drop resume upload
* 📊 Better score visualization (graphs)
* 🌐 Deploy online (Render / Railway)
* 🧠 Improve AI model accuracy

---

## 🤝 Contributing

Feel free to fork this repo and improve it!

---

## 👩‍💻 Author

**Kanchana Ananth**
GitHub: https://github.com/Kanchana-Ananth

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
s