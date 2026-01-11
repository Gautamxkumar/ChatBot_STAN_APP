# 🤖 Human-Like Conversational Chatbot

## 🎯 Objective
Design and implement a human-like conversational chatbot agent that can be embedded into a **consumer-facing application** (e.g., social platform or UGC platform).  

The chatbot must go beyond a basic Q&A bot — it should demonstrate:

- Empathy  
- Contextual awareness  
- Memory  
- Scalability 


## 📝 Key Functional 

### 1. Human-Like Interaction
- Deliver **natural, emotionally engaging conversations**  
- Adapt **tone and behavior** based on conversational context  
- Avoid robotic or generic replies; make responses feel **authentic**

### 2. Personalized Memory
- Implement **long-term memory** (e.g., per-user profiles, preferences, chat history summaries)  
- Responses should **evolve over time**, remembering prior conversations and adapting accordingly

### 3. Use Google-Free Gemini APIs
- Use APIs or open-source models wisely (e.g., OpenAI, Claude, LLaMA2, RAG, etc.)  
- Minimize runtime costs using **efficient vector stores**, memory handling, and **stateless functions with stateful storage**

## Features

- **Google Generative AI Integration**: The chatbot is powered by Google’s Generative AI, delivering high-quality responses.
- **Session Memory**: User-specific conversation history is preserved, enabling the bot to refer back to previous messages within a session.
- **Gradio Interface**: An interactive, user-friendly interface for real-time conversation, displaying both user queries and AI responses.
- **Dynamic Prompting**: The chatbot uses LangChain’s prompt templates to customize its conversational style.

## Requirements

- **Python 3.10+**
- **API Key for Google Generative AI**
- **LangChain, dotenv, and Gradio** libraries

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Gautamxkumar/ChatBot_STAN_APP
   cd ChatBot1
   ```

2. **Install dependencies**:
   ```bash
   pip install langchain langchain-google-genai gradio pydantic python-dotenv
   ```

3. **Set up environment variables**:
   - Create a `.env` file in the root directory and add your Google Generative AI API key and model configuration:

   ```plaintext
   GOOGLE_API_KEY=<your_google_api_key>
   GOOGLE_MODEL=<your_google_model>
   ```

## Usage

### Running the Chatbot

1. Start the chatbot by running the main script:

   ```bash
   python your_script.py
   ```

2. Open the Gradio interface in your browser (it will provide a link in the terminal).

3. **Chat with the Bot**:
   - Enter a username and a query in the provided fields.
   - Each query and response will be displayed in the chat history with labels `[username]` and `[AI]`.

### 🗨️ Example Chat Flow

**Username:** `Gautam`

1. **User Query 1:**  
   "Hi, I would like to know a brief overview of AI."  
   **Bot Response 1:**  
   "Artificial Intelligence (AI) is the simulation of human intelligence processes by machines, especially computer systems. It includes learning, reasoning, and self-correction."

2. **User Query 2:**  
   "Do you remember my name?"  
   **Bot Response 2:**  
   "Yes, your name is Gautam."  

> ⚠️ Note: This demonstrates **short-term memory within the session**. In your implementation, ensure the bot consistently recalls user details accurately and updates if any changes occur.


The chatbot recalls prior messages, providing a seamless and contextually rich interaction.

## 💻 Code Overview (Summary)

1. **Environment Setup**  
   Loads `.env` for Google Generative AI API credentials.

2. **Model & Prompt Initialization**  
   Configures the AI model and conversational prompt template.

3. **Session Memory**  
   - Uses `InMemoryHistory` to store and retrieve conversation history.  
   - Supports multiple sessions with context retention.

4. **Gradio Interface**  
   - Displays chat using `gr.Chatbot`.  
   - Clearly labels **User** and **Bot** messages sequentially.


## File Structure

```plaintext
.
├── main.py                # Main script to run the chatbot
├── README.md              # Documentation
├── .env                   # Environment variables file
└── requirements.txt       # Python dependencies
```

### Sample `.env` file

```plaintext
GOOGLE_API_KEY=your_google_api_key
GOOGLE_MODEL=your_google_model_name
```

## Dependencies

This project requires the following libraries:
- `langchain` - Core library for language model integration and prompt management.
- `gradio` - For creating a web-based chat interface.
- `pydantic` - Data validation and settings management.
- `python-dotenv` - Loads environment variables from a `.env` file.

Install dependencies using:
```bash
pip install -r requirements.txt
```



## License

This project is licensed under the MIT License. See `LICENSE` for details.

## Acknowledgments

- [LangChain](https://github.com/hwchase17/langchain) for enabling robust prompt and memory management.
- [Gradio](https://github.com/gradio-app/gradio) for the intuitive and easy-to-use chat interface.
- [Google Generative AI](https://cloud.google.com/generative-ai) for powering high-quality conversational responses.
