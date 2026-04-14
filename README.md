# 🎓 College Chatbot using Machine Learning & NLP

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.2.3-000000?style=flat&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![NLTK](https://img.shields.io/badge/NLTK-3.8.1-CBA135?style=flat)](https://www.nltk.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.2.1-F7931E?style=flat&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)

An intelligent conversational agent designed to assist students, parents, and visitors with college-related inquiries. Built using **Natural Language Processing (NLP)** and **Machine Learning**, this chatbot provides rapid, accurate responses to common questions about admissions, courses, facilities, and more.

---

## 🚀 Overview

The **College Chatbot** streamlines communication by providing a 24/7 automated helpdesk. It leverages a TF-IDF vectorization approach combined with a classification model to understand user intent and deliver the most relevant response from a curated knowledge base.

### ✨ Key Features
- **Intent Recognition:** Understands the context of user queries using NLP.
- **Dynamic Responses:** Randomly selects from multiple available responses for a more "human" feel.
- **Web Interface:** A sleek, user-friendly interface built with Flask for real-time interaction.
- **Extensible Knowledge Base:** Easily update `dataset/intents1.json` to add new topics or refine existing ones.
- **Rich Interaction:** Handles greetings, farewells, specific academic questions, and campus life inquiries.

---

## 🛠️ Tech Stack

- **Backend:** [Flask](https://flask.palletsprojects.com/)
- **Machine Learning:** [Scikit-learn](https://scikit-learn.org/) (Linear SVM/Logistic Regression)
- **NLP:** [NLTK](https://www.nltk.org/) (Tokenization, Lemmatization, Synonym replacement)
- **Data Handling:** [Pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/)
- **Frontend:** HTML, CSS (integrated via Flask templates)

---

## 📸 Preview

![Chatbot Interface](first_image.png)

---

## 📂 Project Structure

```text
.
├── app.py                 # Main Flask application
├── Chatbot.ipynb          # Development and training notebook
├── requirements.txt       # Project dependencies
├── dataset/
│   └── intents1.json      # Structured intent-response data
├── model/
│   ├── chatbot_model.pkl  # Trained classification model
│   └── vectorizer.pkl     # TF-IDF Vectorizer
├── static/                # CSS and JS files
└── templates/             # HTML templates (index.html)
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/ML-Chatbot-Using-NLP.git
cd ML-Chatbot-Using-NLP
```

### 2. Set Up Virtual Environment (Recommended)
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

---

## 🚀 Usage

### Running via Terminal (Web App)
To launch the Flask web application:
```bash
python app.py
```
After running, open your browser and navigate to `http://127.0.0.1:5000`.

### Running via Jupyter Notebook
For exploration, data preprocessing, and model training:
1. Open `Chatbot.ipynb` or `College Chatbot.ipynb`.
2. Run all cells to see the data processing and training pipeline.

---

## 🧠 Methodology

1.  **Data Preparation:** User patterns and intents are defined in a JSON format.
2.  **Preprocessing:** Text is tokenized, stemmed/lemmatized, and converted to lowercase.
3.  **Vectorization:** Patterns are converted into numerical vectors using **TF-IDF (Term Frequency-Inverse Document Frequency)**.
4.  **Training:** A classification model (e.g., SVM) is trained on the vectorized data.
5.  **Inference:** New user input is vectorized and passed to the model to predict the intent `tag`, then a response is fetched.

---

## 🤝 Contributing

Contributions are welcome! If you have suggestions for new features or improvements, feel free to open an issue or submit a pull request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

**Developed with ❤️ by Pranav**