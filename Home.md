Welcome to the data_projects wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here’s a <strong>well-structured and detailed README</strong> for your project <strong>"Knowhow's of Bengal"</strong> so that anyone looking at the repo can easily understand the purpose, features, tools used, and how to run the chatbot.</p>
<hr>
<h1>📚 Knowhow's of Bengal</h1>
<p><strong>The Chatbot That Unravels the Essence of Bengal’s Cultural Heritage</strong></p>
<p><img src="https://chatgpt.com/c/Art-and-Culture-of-West-Bengal-1068x712.jpg" alt="Bengal Culture"></p>
<hr>
<h2>📖 Overview</h2>
<p><strong>Knowhow's of Bengal</strong> is an interactive <strong>AI-powered cultural exploration chatbot</strong> built using <strong>Streamlit</strong> and <strong>OpenAI’s Chat Models</strong>.<br>
It serves as a <strong>digital cultural guide</strong> to Bengal’s heritage — literature, art, music, and history — curating and delivering information in a conversational manner.</p>
<p>Through <strong>NLP</strong>, <strong>vector search</strong>, and <strong>retrieval-based AI</strong>, the chatbot helps users discover:</p>
<ul>
<li>
<p>The Bengal Renaissance &amp; literary luminaries</p>
</li>
<li>
<p>Musical heritage like Rabindra Sangeet</p>
</li>
<li>
<p>Historical facts and cultural traditions</p>
</li>
<li>
<p>Artistic movements and prominent icons</p>
</li>
</ul>
<hr>
<h2>✨ Features</h2>

Feature | Description
-- | --
Cultural Knowledge Base | Information curated from reputable literary, historical, and cultural sources
Streamlit Web Interface | Minimalistic, intuitive GUI for easy interaction
NLP Processing | Text splitting, embeddings, semantic similarity
Vector Store (FAISS) | Efficient storage & retrieval of cultural knowledge
Conversational Retrieval Chain | Seamless Q&A powered by ChatOpenAI + vector store
Session Memory | Tracks chat history for contextual responses
Multi-file Support | Handles multiple uploaded documents at once
Optimized Performance | Fast vector store creation, memory limit of 200MB/file


<hr>
<h2>📂 Project Structure</h2>
<pre><code>Knowhows_of_Bengal/
│
├── app.py                      # Main Streamlit app script
├── requirements.txt            # Python dependencies
├── key.env                     # API key storage (not committed)
├── Art-and-Culture-of-West-Bengal-1068x712.jpg
├── data/                       # Cultural text sources
│   ├── pdfs/
│   ├── articles/
│
└── README.md                   # Project documentation
</code></pre>
<hr>
<h2>⚙️ Installation &amp; Setup</h2>
<h3>1️⃣ Clone the Repository</h3>
<pre><code class="language-bash">git clone https://github.com/yourusername/knowhows-of-bengal.git
cd knowhows-of-bengal
</code></pre>
<h3>2️⃣ Create Virtual Environment</h3>
<pre><code class="language-bash">python -m venv venv
source venv/bin/activate   # On Mac/Linux
venv\Scripts\activate      # On Windows
</code></pre>
<h3>3️⃣ Install Dependencies</h3>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
<h3>4️⃣ Set API Keys</h3>
<p>Create a <code inline="">.env</code> file (or <code inline="">key.env</code> as used in the code) with:</p>
<pre><code>OPENAI_API_KEY=your_openai_api_key_here
</code></pre>
<hr>
<h2>▶️ Running the Chatbot</h2>
<pre><code class="language-bash">streamlit run app.py
</code></pre>
<p>This will start a <strong>local web server</strong>. Open the link provided in the terminal (usually <code inline="">http://localhost:8501</code>) to use the chatbot.</p>
<hr>
<h2>💬 How It Works</h2>
<ol>
<li>
<p><strong>Data Collection</strong></p>
<ul>
<li>
<p>Cultural text sources are extracted from PDFs, blogs, and historical archives.</p>
</li>
</ul>
</li>
<li>
<p><strong>NLP Processing</strong></p>
<ul>
<li>
<p>The content is split into chunks, embedded using OpenAI embeddings, and stored in a <strong>FAISS vector store</strong>.</p>
</li>
</ul>
</li>
<li>
<p><strong>User Interaction</strong></p>
<ul>
<li>
<p>User enters a query in the Streamlit interface.</p>
</li>
<li>
<p>The chatbot uses <strong>LangChain’s Conversational Retrieval Chain</strong> to search the vector store.</p>
</li>
<li>
<p>The <strong>OpenAI chat model</strong> generates context-aware responses.</p>
</li>
</ul>
</li>
<li>
<p><strong>Session Memory</strong></p>
<ul>
<li>
<p>Conversation history is maintained using <code inline="">ConversationBufferMemory</code>.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>📜 Code Snippet Example</h2>
<pre><code class="language-python">def handle_userinput(user_question):
    response = st.session_state.conversation({'question': user_question})
    st.session_state.chat_history = response['chat_history']
    for i, mess in enumerate(st.session_state.chat_history):
        if i % 2 == 0:
            message(mess.content, is_user=True, key=f'user_message_{i}')
        else:
            message(mess.content, key=f'bot_message_{i}')
</code></pre>
<hr>
<h2>🌐 Knowledge Sources</h2>
<ul>
<li>
<p><a href="https://www.anandabazar.com/">Ananda Bazar Patrika</a></p>
</li>
<li>
<p><a href="https://sahitya-akademi.gov.in/">Sahitya Akademi</a></p>
</li>
<li>
<p><a href="https://rbu.ac.in/">Rabindra Bharati University</a></p>
</li>
<li>
<p><a href="https://www.bengali-literature.com/">Bengali Literature Portal</a></p>
</li>
<li>
<p><a href="https://www.victoriamemorial-cal.org/">Victoria Memorial</a></p>
</li>
</ul>
<hr>
<h2>📹 GUI Preview</h2>
<ul>
<li>
<p>Minimalistic design with Bengal’s cultural imagery.</p>
</li>
<li>
<p>Prompt box for questions.</p>
</li>
<li>
<p>Real-time display of conversation history.</p>
</li>
<li>
<p>Supports multiple uploads and fast processing.</p>
</li>
</ul>
<hr>
<h2>🚀 Future Enhancements</h2>
<ul>
<li>
<p>Voice interaction support.</p>
</li>
<li>
<p>Multilingual support (English &amp; Bengali).</p>
</li>
<li>
<p>Integration with live cultural event APIs.</p>
</li>
<li>
<p>Mobile-friendly interface.</p>
</li>
</ul>
<hr>
<h2>📜 License</h2>
<p>This project is open-sourced under the <strong>MIT License</strong>.</p>
<hr>
<p>If you want, I can <strong>also add a visual architecture diagram</strong> to the README so the workflow from user → chatbot → vector store → LLM is easier to understand.<br>
Do you want me to create that diagram?</p></body></html><!--EndFragment-->
</body>
</html>Here’s a **well-structured and detailed README** for your project **"Knowhow's of Bengal"** so that anyone looking at the repo can easily understand the purpose, features, tools used, and how to run the chatbot.

---

# 📚 Knowhow's of Bengal

**The Chatbot That Unravels the Essence of Bengal’s Cultural Heritage**

![Bengal Culture](Art-and-Culture-of-West-Bengal-1068x712.jpg)

---

## 📖 Overview

**Knowhow's of Bengal** is an interactive **AI-powered cultural exploration chatbot** built using **Streamlit** and **OpenAI’s Chat Models**.
It serves as a **digital cultural guide** to Bengal’s heritage — literature, art, music, and history — curating and delivering information in a conversational manner.

Through **NLP**, **vector search**, and **retrieval-based AI**, the chatbot helps users discover:

* The Bengal Renaissance & literary luminaries
* Musical heritage like Rabindra Sangeet
* Historical facts and cultural traditions
* Artistic movements and prominent icons

---

## ✨ Features

| Feature                            | Description                                                                   |
| ---------------------------------- | ----------------------------------------------------------------------------- |
| **Cultural Knowledge Base**        | Information curated from reputable literary, historical, and cultural sources |
| **Streamlit Web Interface**        | Minimalistic, intuitive GUI for easy interaction                              |
| **NLP Processing**                 | Text splitting, embeddings, semantic similarity                               |
| **Vector Store (FAISS)**           | Efficient storage & retrieval of cultural knowledge                           |
| **Conversational Retrieval Chain** | Seamless Q\&A powered by ChatOpenAI + vector store                            |
| **Session Memory**                 | Tracks chat history for contextual responses                                  |
| **Multi-file Support**             | Handles multiple uploaded documents at once                                   |
| **Optimized Performance**          | Fast vector store creation, memory limit of 200MB/file                        |

---

## 🛠️ Tools & Technologies

| Module            | Purpose                             |
| ----------------- | ----------------------------------- |
| **Python 3.x**    | Base programming language           |
| **Streamlit**     | GUI development                     |
| **LangChain**     | Conversational AI pipelines         |
| **OpenAI API**    | Chat model for generating responses |
| **FAISS**         | Vector store for semantic search    |
| **dotenv**        | Environment variable management     |
| **NLP Libraries** | Text processing & embeddings        |

---

## 📂 Project Structure

```
Knowhows_of_Bengal/
│
├── app.py                      # Main Streamlit app script
├── requirements.txt            # Python dependencies
├── key.env                     # API key storage (not committed)
├── Art-and-Culture-of-West-Bengal-1068x712.jpg
├── data/                       # Cultural text sources
│   ├── pdfs/
│   ├── articles/
│
└── README.md                   # Project documentation
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/knowhows-of-bengal.git
cd knowhows-of-bengal
```

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate   # On Mac/Linux
venv\Scripts\activate      # On Windows
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Set API Keys

Create a `.env` file (or `key.env` as used in the code) with:

```
OPENAI_API_KEY=your_openai_api_key_here
```

---

## ▶️ Running the Chatbot

```bash
streamlit run app.py
```

This will start a **local web server**. Open the link provided in the terminal (usually `http://localhost:8501`) to use the chatbot.

---

## 💬 How It Works

1. **Data Collection**

   * Cultural text sources are extracted from PDFs, blogs, and historical archives.

2. **NLP Processing**

   * The content is split into chunks, embedded using OpenAI embeddings, and stored in a **FAISS vector store**.

3. **User Interaction**

   * User enters a query in the Streamlit interface.
   * The chatbot uses **LangChain’s Conversational Retrieval Chain** to search the vector store.
   * The **OpenAI chat model** generates context-aware responses.

4. **Session Memory**

   * Conversation history is maintained using `ConversationBufferMemory`.

---

## 📜 Code Snippet Example

```python
def handle_userinput(user_question):
    response = st.session_state.conversation({'question': user_question})
    st.session_state.chat_history = response['chat_history']
    for i, mess in enumerate(st.session_state.chat_history):
        if i % 2 == 0:
            message(mess.content, is_user=True, key=f'user_message_{i}')
        else:
            message(mess.content, key=f'bot_message_{i}')
```

---

## 🌐 Knowledge Sources

* [[Ananda Bazar Patrika](https://www.anandabazar.com/)](https://www.anandabazar.com/)
* [[Sahitya Akademi](https://sahitya-akademi.gov.in/)](https://sahitya-akademi.gov.in/)
* [[Rabindra Bharati University](https://rbu.ac.in/)](https://rbu.ac.in/)
* [[Bengali Literature Portal](https://www.bengali-literature.com/)](https://www.bengali-literature.com/)
* [[Victoria Memorial](https://www.victoriamemorial-cal.org/)](https://www.victoriamemorial-cal.org/)

---

## 📹 GUI Preview

* Minimalistic design with Bengal’s cultural imagery.
* Prompt box for questions.
* Real-time display of conversation history.
* Supports multiple uploads and fast processing.

---

## 🚀 Future Enhancements

* Voice interaction support.
* Multilingual support (English & Bengali).
* Integration with live cultural event APIs.
* Mobile-friendly interface.

---

## 📜 License

This project is open-sourced under the **MIT License**.

