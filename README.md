# Multi-Turn-AI-chatbot
Python-based AI chatbot using Groq API with multi-turn conversations and interactive responses.
# Amitha's AI – Python Chatbot

## About the Project

Amitha's AI is a Python-based AI chatbot developed using the Groq API. It allows users to interact with an AI assistant through a command-line interface and receive intelligent responses.

The chatbot supports multi-turn conversations by maintaining chat history, making interactions more natural and continuous.

## Features

- AI-powered chatbot using Groq API.
- Multi-turn conversation support.
- Maintains conversation history.
- Interactive command-line interface.
- Simple and beginner-friendly Python implementation.
- Exit option using `quit` or `exit`.

## Technologies Used

- Python
- Groq API
- Python-dotenv
- VS Code

## Project Structure

```text
Amitha's AI/
│
├── chatbot.py
├── .gitignore
│
└── genai-course/
    ├── app.py
    ├── multi-turn-chatbot
    ├── sample.py
    ├── sample1.py
    ├── requirements.txt
    └── .env (local only – not uploaded)
```

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project

```bash
cd Amithas-AI
```

### Step 3: Install Dependencies

```bash
pip install -r genai-course/requirements.txt
```

### Step 4: Configure API Key

Create a `.env` file locally and add your Groq API key.

```env
GROQ_API_KEY=your_api_key_here
```

Never share your API key publicly.

### Step 5: Run the Chatbot

Run the appropriate Python chatbot script:

```bash
python chatbot.py
```

## How to Use

1. Start the chatbot.
2. Enter your question in the terminal.
3. The AI assistant generates a response.
4. Continue asking questions.
5. Type `quit` or `exit` to close the chatbot.

## Future Enhancements

- Develop a graphical user interface.
- Add voice input and output.
- Improve chatbot response handling.
- Add more AI-powered features.

## Author

**Amitha**

## License

This project is created for learning and educational purposes.
