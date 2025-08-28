# 🤖 **ConversAI: Neural NLP Chatbot**

[![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python\&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.12-orange?logo=tensorflow\&logoColor=white)](https://www.tensorflow.org/)
![NLTK](https://img.shields.io/badge/NLTK-NLP-success)
![Accuracy](https://img.shields.io/badge/Accuracy-100%25-brightgreen)

---

## ✨ **Project Overview**

**ConversAI** is an **intelligent neural chatbot** built using **Python**, **NLTK**, and **TensorFlow**. It understands natural language, predicts user intents, and responds intelligently in real-time.

This project showcases skills in:

* ✅ Natural Language Processing
* ✅ Neural Network Modeling
* ✅ Data Preprocessing & Feature Engineering
* ✅ Model Evaluation & Metrics

---

## ⚡ **Key Features**

* 🧠 **Intent Classification** – Understands user messages and classifies them accurately
* ✍️ **Text Preprocessing** – Tokenization, lemmatization, and bag-of-words representation
* 🎯 **Dynamic Responses** – Random response selection per intent for human-like interaction
* 🔄 **Extensible** – Easily add new intents, patterns, and responses in `intents.json`
* 💻 **Interactive CLI** – Chat with the bot directly in the terminal
* 📊 **Evaluation Metrics** – Accuracy and detailed classification report for each intent

---

## 🛠️ **Technologies Used**

* **Python** – Core programming language
* **NLTK** – Text processing and NLP tasks
* **TensorFlow** – Neural network implementation
* **NumPy** – Efficient numerical operations
* **scikit-learn** – Model evaluation metrics
* **JSON** – Stores intents, patterns, and responses

---

## 📁 **Project Structure**

```
project/
│
├── chatbot.py         # Main script to run the chatbot
├── intents.json       # Contains patterns, responses, and tags
└── README.md          # Project documentation
```

---

## 🧩 **How ConversAI Works**

1. **Load & Preprocess Data**

   * Load `intents.json` with patterns, responses, and tags
   * Tokenize & lemmatize user sentences
   * Build vocabulary and map patterns to intent labels

2. **Train Neural Network**

   * Convert sentences to **Bag-of-Words vectors**
   * Dense neural network with **dropout layers** to prevent overfitting

3. **Predict User Intent**

   * Convert input to Bag-of-Words
   * Neural network predicts most probable intent

4. **Generate Response**

   * Randomly select a response from the matching intent in JSON

5. **Interactive Chat**

   * Terminal-based interface
   * Type `"stop"` to exit

---

## 🚀 **Usage**

1. Install required libraries:

```bash
pip install nltk tensorflow numpy scikit-learn
```

2. Download NLTK data:

```python
import nltk
nltk.download('all')
```

3. Run the chatbot:

```bash
python chatbot.py
```

4. Example Interaction:

```text
Type here: Hello
Chatbot: Hi there! How can I help you today?
```

![Chats](https://i.imgur.com/fm6i5Df.png)

---

## 📊 **Model Evaluation**

* **Accuracy**: Measures how well the model predicts training intents
* **Classification Report**: Precision, recall, and F1-score for each intent

![Chatbot report](https://i.imgur.com/km6dH5K.png)

---

## 💡 **Extending ConversAI**

* Add new intents in `intents.json`
* Add patterns and responses to enrich conversation
* Retrain model to include new data
* Experiment with neural network layers, neurons, and dropout

---

## 🌟 **Future Improvements**

* GUI or Web interface for **better UX**
* Multi-turn conversations with **context awareness**
* Real-time integration with APIs (weather, news, jokes)
* Multi-language support

---

## 👤 **Author**

**\[Abdulla Shahzan]** – Aspiring AI Engineer & Developer

* GitHub: \[https://github.com/abdullashahzan/]
* LinkedIn: \[https://www.linkedin.com/in/abdullashahzan/]

---
