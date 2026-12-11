# 🤖 Pixel – Local AI Chatbot

**Pixel** is a Generative AI chatbot built using Python, Streamlit, and Ollama. It provides a ChatGPT-like conversational experience using locally running Large Language Models (LLMs), without requiring OpenAI API credits.

## ✨ Features

- Interactive chatbot interface using Streamlit.
- Supports multiple Ollama models.
- Maintains conversation history during the session.
- Real-time streaming AI responses.
- Adjustable temperature to control response creativity.
- Customizable system prompts.
- Clear chat functionality.
- Runs AI models locally using Ollama.
- Supports multilingual input, including Telugu.

## 🛠️ Technologies Used

- Python
- Streamlit
- Ollama
- Large Language Models (LLMs)
- Requests Library

## 🏗️ Project Architecture

User Input → Streamlit Interface → Ollama API → Local AI Model → AI Response

## 📁 Project Structure

```text
Pixel-Chatbot/
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Pixel-Chatbot.git
cd Pixel-Chatbot
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

**Windows:**
```bash
venv\Scripts\activate
```

**Mac/Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Install Ollama

Download Ollama from:

https://ollama.com

### 6. Download an AI Model

```bash
ollama pull llama3.2
```

### 7. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## 🧠 Available AI Models

Pixel supports several Ollama models:

- Llama 3.2
- Llama 3.1
- Llama 3
- Mistral
- Gemma 2
- Qwen 2.5

Make sure the selected model is downloaded before using it.

## 🎯 Project Objective

The main objective of Pixel is to build a simple and interactive Generative AI application that demonstrates how locally hosted Large Language Models can be integrated into a Python application.

## 🔮 Future Enhancements

- PDF document question answering.
- Voice input and output.
- Persistent conversation storage.
- Improved multilingual support.
- Chat export functionality.

## 👨‍💻 Author

**Sriramsetty Vishnuteja**

GitHub: https://github.com/Vishnuteja2905

LinkedIn: https://linkedin.com/in/sriramsetty-vishnu-teja-6a3bba288

---

⭐ If you find this project useful, consider giving it a star!
