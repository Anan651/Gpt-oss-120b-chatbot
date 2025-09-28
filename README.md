# 🤖Gpt-oss-120b-chatbot

A simple Streamlit-based chatbot powered by the OpenAI API (via Hugging Face router).
This app lets you chat with an AI model in a clean ChatGPT-like interface.

---

## 📂 Project Structure

```
gpt-oss-120b-chatbot/
│── requirements.txt
│── src/
│   ├── main.py
│   └── .env
```

* **`src/main.py`** → main Streamlit app
* **`src/.env`** → environment variables (API key)
* **`requirements.txt`** → Python dependencies

---

## ⚙️ Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/gpt-oss-120b-chatbot.git
   cd gpt-oss-120b-chatbot
   ```

2. Create a virtual environment (recommended):

   ```bash
   python -m venv venv
   source venv/bin/activate   # On Linux/Mac
   venv\Scripts\activate      # On Windows
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file inside the `src/` folder with:

   ```
   HF_TOKEN=your_huggingface_api_key
   ```

---

## 🚀 Run the App

From the project root:

```bash
streamlit run src/main.py
```

---

## 🛠 Requirements

Your `requirements.txt` should include:

```
streamlit
python-dotenv
openai
```

(You can add any extra dependencies if needed.)

---

## 📸 Demo
<img width="1913" height="958" alt="Screenshot (371)" src="https://github.com/user-attachments/assets/098a6c9c-d3ec-4637-95f4-e0e81cbc5f97" />


## 📜 License

MIT License. Feel free to use and modify.
