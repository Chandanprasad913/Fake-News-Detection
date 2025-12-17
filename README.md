📰 Fake News Detection System

A Machine Learning–based **Fake News Detection System** that classifies news articles as **Real** or **Fake** using **Natural Language Processing (NLP)** techniques. The project also includes a **Streamlit web application** for interactive predictions.

---

Features

Text preprocessing (cleaning, tokenization, stopword removal)
Feature extraction using TF-IDF Vectorizer
Machine Learning model for classification (Logistic Regression / Naive Bayes)
User-friendly **Streamlit UI**
Real-time prediction for custom news text

---

Tech Stack

Programming Language: Python
Libraries & Frameworks:

Scikit-learn
Pandas
NumPy
NLTK
Streamlit

---

📂 Project Structure

```
Fake-News-Detection/
│
├── app.py                  # Streamlit application
├── model.pkl               # Trained ML model
├── vectorizer.pkl          # TF-IDF vectorizer
├── fake_news.csv           # Dataset (optional)
├── requirements.txt        # Required dependencies
├── README.md               # Project documentation
```

---

⚙️ Installation & Setup

1️⃣ Clone the Repository

```bash
git clone https://github.com/Chandanprasad913/Fake-News-Detection.git
cd Fake-News-Detection
```

### 2️⃣ Create Virtual Environment (Optional but Recommended)

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Streamlit Application

```bash
streamlit run app.py
```

After running the command, open your browser and go to:

```
http://localhost:8501
```

---

## 🧪 How It Works

1. User enters a news article or headline
2. Text is preprocessed using NLP techniques
3. TF-IDF converts text into numerical features
4. Trained ML model predicts:

   * ✅ **Real News**
   * ❌ **Fake News**

---

## 📦 requirements.txt

```
streamlit
scikit-learn
pandas
numpy
nltk
```

---

## 📊 Model Performance

* Accuracy: ~90% (may vary depending on dataset and model)
* Evaluated using train-test split

---

📌 Future Enhancements

* Add Deep Learning (LSTM / BERT)
* Deploy on cloud (Heroku / Streamlit Cloud)
* Add news URL scraping
* Improve UI with charts and confidence scores

---

👨‍💻 Author

Prasad Chandankumar Someshwar
MCA | Machine Learning & AI Enthusiast

🔗 GitHub: https://github.com/Chandanprasad913?tab=repositories
🔗 LinkedIn: https://www.linkedin.com/in/chandan-prasad-bbb486327/

---

⭐ If you like this project, don’t forget to star the repository!
