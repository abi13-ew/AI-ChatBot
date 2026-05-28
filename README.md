# 🤖 Hugging Face AI Chatbot

This project is a simple AI chatbot built using **Streamlit** and **Hugging Face Transformers**.
The chatbot uses the **SmolLM2-360M-Instruct** model for conversational AI and provides an interactive chat interface directly in the browser.

---

# 🚀 Features

* Interactive chatbot UI using Streamlit
* Supports Hugging Face instruction/chat models
* Adjustable generation parameters
* Conversation memory using Streamlit session state
* Temporary public access using Cloudflare Tunnel
* Lightweight and beginner-friendly project

---

# 🛠️ Technologies Used

* Python
* Streamlit
* Hugging Face Transformers
* PyTorch
* Accelerate
* Cloudflare Tunnel

---

# 📂 Project Structure

```bash
├── app.py
├── requirements.txt
└── README.md
```

---

# 📦 Installation

Clone the repository:

```bash
git clone <your-repository-link>
cd <repository-folder>
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Application

Start the Streamlit app:

```bash
streamlit run app.py
```

The application will run locally at:

```bash
http://localhost:8501
```

---

# 🌐 Temporary Public Access (Optional)

To create a temporary public URL using Cloudflare Tunnel:

```bash
wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb

dpkg -i cloudflared-linux-amd64.deb

cloudflared tunnel --url http://localhost:8501 --no-autoupdate
```

---

# ⚙️ Default Model

The default Hugging Face model used:

```python
HuggingFaceTB/SmolLM2-360M-Instruct
```

You can also change the model directly from the Streamlit sidebar.

---

# 📋 Requirements

```txt
transformers
torch
accelerate
streamlit
```

---

# 📸 Application Workflow

1. User enters a message
2. Streamlit sends the prompt to the Hugging Face model
3. Model generates a response
4. Chat history is stored using session state
5. Response is displayed in the chat interface

---

# 🎯 Learning Outcomes

Through this project, you can learn:

* Basics of LLM-powered chatbot development
* Hugging Face Transformers integration
* Prompt formatting and chat templates
* Streamlit UI development
* AI application deployment basics

---

# 🙌 Acknowledgement

This project was developed during the **Applied LLM Engineering & AI Chatbot Deployment Bootcamp** conducted by Wrench Wise.

---

# 📄 License

This project is open-source and available for learning and educational purposes.
