# 🧠 Custom AI Agent with Memory

This project is a personalized AI agent that not only answers questions intelligently but also **remembers past interactions**. It uses memory-enhanced chains with LangChain and OpenAI to simulate human-like conversation history and contextual awareness.

## ✨ Features

- 💬 Intelligent Q&A with context retention
- 🧠 Memory support using `ConversationBufferMemory` or `ConversationSummaryMemory`
- 🛠️ Modular design for easy extension
- 📚 Knowledge-grounded conversations
- 🧪 Easily testable through command-line or UI

---

## 🛠 Tech Stack

- **Python 3.10+**
- [LangChain](https://www.langchain.com/)
- [OpenAI GPT models](https://platform.openai.com/)
- [Streamlit](https://streamlit.io/) *(optional UI)*
- [dotenv](https://pypi.org/project/python-dotenv/) for managing secrets

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/HemanthKumar817/Custom-AI-Agent-with-Memory.git
cd Custom-AI-Agent-with-Memory
2. Install Dependencies
bash
Copy code
pip install -r requirements.txt
3. Setup Environment Variables
Create a .env file in the root directory and add your OpenAI key:

env
Copy code
OPENAI_API_KEY=your_openai_api_key_here
🧠 Types of Memory Available
ConversationBufferMemory: remembers entire conversations

ConversationSummaryMemory: stores a summarized version

VectorStoreRetrieverMemory: enables semantic memory from vector DBs

You can switch between these in the code depending on the use case.

💻 Usage
CLI Mode (Example)
bash
Copy code
python agent.py
The agent will engage in back-and-forth conversation while retaining memory.

Streamlit UI (Optional)
If available:

bash
Copy code
streamlit run app.py
🧪 Example Prompt
You: What's my name?
Bot: I don't know yet. What should I call you?
You: Call me Hemanth.
Bot: Got it, Hemanth!
You: What’s my name?
Bot: Your name is Hemanth.

📂 Project Structure
bash
Copy code
Custom-AI-Agent-with-Memory/
├── agent.py              # Core conversational agent logic
├── memory_config.py      # Memory setup and management
├── app.py                # Optional Streamlit UI
├── .env                  # Environment config (ignored in git)
├── requirements.txt      # Dependencies
└── README.md             # Project overview
📌 To-Do Ideas
 Add long-term vector memory support

 Integrate file-based knowledge (e.g., PDFs, notes)

 Create persistent memory with a database (e.g., Redis)

 Add persona or role-playing features

🙏 Credits
Based on concepts from LangChain and OpenAI documentation.

📜 License
MIT License – free to use, modify, and share.

yaml
Copy code

---

Would you like me to:
- Save this directly into a `README.md` file in your project folder?
- Customize it further (e.g., if you use a special type of memory, or have a demo
