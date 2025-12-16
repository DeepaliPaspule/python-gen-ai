# 🧠 AI Debugging Assistant (Python GenAI)

A **Generative AI–powered Python debugging tool** that analyzes user-provided code or error logs and returns **clear explanations and corrected solutions** using a clean Streamlit interface.

---

## 🚀 Key Features

* 🔎 Debug Python code & error logs
* 🧠 Beginner-friendly AI explanations
* 🛠️ Suggested fixes with corrected code
* ⚡ Fast, interactive Streamlit UI
* ⚙️ Config-driven Gemini model integration

---

## 🖥️ Example

**Input**

```python
print(Hello World)
```

**Output**

* Explains why the error occurs
* Identifies missing string quotes
* Suggests:

```python
print("Hello World")
```

---

## 🏗️ Project Structure

```
gen-ai/
├── apps/debugging_assistant/   # Streamlit frontend
├── utils/                     # LLM client & prompt builders
├── config/                    # Model configuration
├── .env                       # API keys
├── requirements.txt
└── template.py                # Project generator
```

---

## 🧑‍💻 Tech Stack

* Python 3.10+
* Google Gemini API
* Streamlit
* dotenv, YAML, JSON

---

## ▶️ Run Locally

```bash
python -m venv myenv
source myenv/bin/activate
pip install -r requirements.txt
```

Create `.env`:

```env
GEMINI_API_KEY=your_api_key
```

Run:

```bash
streamlit run apps/debugging_assistant/app.py
```

---

## 🎯 Use Cases

* Learning Python
* Debugging interview problems
* Understanding syntax & runtime errors
* AI-assisted coding practice

---

## 🔮 Future Scope

* Multi-language support
* Line-by-line explanations
* Code diff & highlighting
* Exportable debug reports

---

## 👩‍💻 Author

**Deepali** — CSE Graduate | GenAI Developer

---
