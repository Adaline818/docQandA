# docQandA: RAG Document Q&A Chatbot

A command-line chatbot that answers questions **only from your own documents**, using **Retrieval-Augmented Generation (RAG)** with **Azure AI Search** and **Azure OpenAI**.

Ask a question, and the bot finds the most relevant document passages, sends them to the LLM as context, and returns a grounded answer along with the source files it used.

## How it works

```
Your question
     │
     ▼
Azure AI Search  ──►  top 5 matching document chunks
     │
     ▼
Prompt = strict system rules + retrieved context + question
     │
     ▼
Azure OpenAI (LLM)  ──►  answer + list of source documents
```

1. **Retrieve:** the question is sent to an Azure AI Search index, which returns the top 5 matching passages with their file names.
2. **Augment:** the passages are combined into a context block, each labelled with its source file.
3. **Generate:** Azure OpenAI answers using only that context, and the bot prints the answer and its sources.

## Reducing hallucinations

The system prompt tells the model to:
- answer **only** from the retrieved context, not general knowledge
- reply *"I am not sure about that based on the available documents."* when the context does not clearly support an answer
- point out when documents **contradict** each other instead of picking one
- keep answers short and direct

If search returns no documents, the bot gives the same "not sure" reply without calling the LLM at all.

## Tech stack

`Python` · `Azure AI Search` · `Azure OpenAI` · `OpenAI Python SDK` · `python-dotenv`

## Setup

1. Create an Azure AI Search index over your documents, and an Azure OpenAI model deployment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Copy `.env.example` to `.env` and fill in your own values. Never commit `.env`.
4. Run:
   ```bash
   python app.py
   ```

## Example session

```
Enter your question: What is the leave policy for new employees?

Bot: <answer taken from your documents>

Sources:
- <document name>

Enter your question: exit
Goodbye!
```

## Possible improvements

- Vector or hybrid search with embeddings instead of keyword search only
- A simple web interface (for example Flask or Streamlit)
- Evaluating answer quality on a small set of test questions
