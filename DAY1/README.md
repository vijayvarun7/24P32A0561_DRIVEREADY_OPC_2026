# Task 1 – Agentic AI: LLM Integration and Prompt Guard

## 📌 Project Overview
This project demonstrates the implementation of Large Language Models (LLMs) using Groq API and LangChain. It includes a customer-support chatbot for Maya's Home Bakery and a prompt-injection detection example using Meta's Llama Prompt Guard model.

## 🚀 Features

- **Groq LLM Integration:** Uses Groq API to access large language models.
- **LangChain Integration:** Implements the ChatGroq interface for interacting with LLMs.
- **Customer Support Chatbot:** Answers customer queries for Maya's Home Bakery.
- **System Prompt Engineering:** Defines chatbot behavior, rules, and response formatting.
- **Prompt Injection Detection:** Uses Meta Llama Prompt Guard to identify potentially unsafe prompts.

## 🛠️ Technologies Used

- Python
- LangChain
- Groq API
- ChatGroq
- Meta Llama Prompt Guard
- Google Colab

## ⚙️ Installation

Install the required libraries:

```bash
pip install langchain-groq groq
```

## 🔑 API Configuration

1. Create an API key from [Groq Console](https://console.groq.com/).
2. Open Google Colab.
3. Navigate to the Secrets section.
4. Add a secret named `GROQ_API_KEY`.
5. Store your Groq API key as its value.

## 💻 Implementation

### 1. Initialize the LLM

The project uses the `openai/gpt-oss-120b` model through LangChain's ChatGroq integration.

### 2. Customer Support Chatbot

The chatbot is designed for Maya's Home Bakery with the following rules:

- Orders require at least 24 hours' notice.
- All cakes are available in eggless versions.
- Never guarantee delivery times.
- Never invent prices or product availability.
- Respond politely in fewer than 60 words.

### 3. Prompt Injection Detection

The project uses the `meta-llama/llama-prompt-guard-2-22m` model to analyze user prompts and demonstrate protection against prompt-injection attempts.

## ▶️ Execution

Run the Python file or execute the notebook cells sequentially in Google Colab.

Example query:

```python
print(ask("Can I get my order tomorrow?"))
```

The chatbot responds according to the predefined bakery policies.

## 🎯 Learning Outcomes

- Understanding LLM integration with Groq.
- Working with LangChain and ChatGroq.
- Designing effective system prompts.
- Building a domain-specific customer-support chatbot.
- Understanding prompt injection and AI security.
- Exploring LLM-based prompt protection.

## 👨‍💻 Author

**VIJAY VARUN**
