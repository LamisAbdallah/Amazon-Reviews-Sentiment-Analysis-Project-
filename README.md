# Amazon-Reviews-Sentiment-Analysis-Project-

##This project uses LSTM and GRU to classify Amazon reviews.

## 📌 Overview

This project focuses on performing **Sentiment Analysis** on Amazon product reviews using deep learning techniques.
The goal is to classify customer reviews as **positive** or **negative** based on the text content.

Two advanced neural network models are implemented and compared:

* Long Short-Term Memory (LSTM)
* Gated Recurrent Unit (GRU)

## 🎯 Objectives

* Analyze textual data from Amazon reviews
* Preprocess and clean text data for modeling
* Build and train LSTM and GRU models
* Compare performance between the two models
* Evaluate model accuracy on unseen data

## 📂 Dataset

The dataset is collected from **Kaggle** and contains:

* Review text
* Sentiment label (positive / negative)


## ⚙️ Technologies Used

* Python 🐍
* TensorFlow / Keras
* NumPy & Pandas
* Scikit-learn

## 🔄 Workflow

### 1. Data Preprocessing

* Convert text to lowercase
* Remove HTML tags and special characters
* Tokenization
* Padding sequences

### 2. Data Splitting

* Train/Test split (80/20)

### 3. Model Building

#### 🔹 LSTM Model

* Embedding layer
* LSTM layer
* Dense output layer (Sigmoid)

#### 🔹 GRU Model

* Embedding layer
* GRU layer
* Dense output layer (Sigmoid)

## 📊 Model Evaluation

Both models are evaluated using:

* Accuracy
* Loss function (Binary Crossentropy)


## ⚖️ Comparison

| Model | Advantages                            | Notes                    |
| ----- | ------------------------------------- | ------------------------ |
| LSTM  | Better at capturing long dependencies | More complex             |
| GRU   | Faster and simpler                    | Slightly less expressive |

---

## 🧪 Sample Prediction

The model can predict sentiment for new reviews such as:

> "This product is amazing!"


## 📈 Results

* LSTM achieved: **XX% accuracy**
* GRU achieved: **XX% accuracy**

*(Update these values after training)*


## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/your-username/your-repo-name.git

# Install dependencies
pip install -r requirements.txt

# Run the notebook or script
```


## 📁 Project Structure

```
├── data/
├── notebooks/
├── models/
├── README.md
└── requirements.txt
```

---

## 📌 Future Improvements

* Add Neutral sentiment classification
* Use pre-trained embeddings (Word2Vec / GloVe)
* Try advanced models like BERT

## 👩‍💻 Author

* Lamis Abdallah

## 📜 License

This project is for educational purposes only.
