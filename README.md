# 🧠 DeepSeek Code Companion

🚀 Your AI Pair Programmer with Debugging Superpowers, built with **Streamlit**, **LangChain**, and **Ollama**.  
DeepSeek helps you write, debug, and document code interactively in a chat-like interface.

---

## ✨ Features
- 🐍 **Python Expert** — get help with Python coding  
- 🐞 **Debugging Assistant** — identify and fix bugs with smart print suggestions  
- 📝 **Code Documentation** — auto-generate explanations and comments  
- 💡 **Solution Design** — brainstorm architecture and patterns  

---

## ⚙️ Setup

### 1. Install Ollama
Download and install [Ollama](https://ollama.ai/).  
Ensure it is running locally at `http://localhost:11434`.

### 2. Pull DeepSeek Models

ollama pull deepseek-r1:1.5b
ollama pull deepseek-r1:3b

### 3. Clone This Repository
git clone https://github.com/your-username/deepseek-code-companion.git
cd deepseek-code-companion

### 4. Install Dependencies

Create a virtual environment (recommended) and install requirements:
pip install -r requirements.txt

requirements.txt
streamlit
langchain-ollama
langchain-core

5. Run the App
 streamlit run app.py

📂 Project Structure
deepseek-code-companion/
│── app.py               # Main Streamlit app
│── requirements.txt     # Python dependencies
│── README.md            # Project documentation

🚧 Roadmap

 Add error handling when Ollama is not running

 Support more models (e.g. Llama 3, Mistral)

 Export chat history to file

 Dark/light theme toggle
