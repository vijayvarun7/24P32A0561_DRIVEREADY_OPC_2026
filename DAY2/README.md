# AI-Powered Home Bakery Assistant

## Project Overview

The AI-Powered Home Bakery Assistant is an intelligent chatbot designed to handle customer inquiries for a home bakery. It uses Large Language Models through the Groq API to provide quick, friendly, and context-aware responses.

The assistant helps customers explore bakery products, check prices, inquire about eggless options, and understand ordering requirements. It also supports conversation history, automated price calculation, function logging, and API error handling.

## Key Features

1. AI-Powered Conversations: Generates natural and context-aware responses using Groq-hosted language models.

2. Product and Pricing Information: Provides bakery menu details and calculates prices based on product quantities.

3. Eggless Options: Informs customers about available eggless cake options.

4. Order Guidelines: Communicates the 24-hour advance ordering requirement.

5. Conversation Memory: Maintains recent chat history to preserve conversational context.

6. Function Logging: Uses Python decorators to monitor function calls and their results.

7. Error Handling: Handles API rate limits and connection failures gracefully.

8. Multilingual Support: Supports English and Telugu responses based on customer language.

9. Prompt Safety Screening: Demonstrates the use of Llama Prompt Guard for identifying potentially unsafe prompts.

## Technologies Used

Python for core application development.

Groq API for language model inference.

LangChain for LLM integration.

OpenAI Python SDK for chat completion interfaces.

GPT-OSS-120B and GPT-OSS-20B for AI-powered conversations.

Llama Prompt Guard for prompt safety screening.

JSON for menu and conversation data handling.

## Project Structure

```text
AI-Home-Bakery-Assistant/
|
|-- task2.py
|-- README.md
```

## Installation and Setup

### Install Dependencies

```bash
pip install langchain-groq langchain-core groq openai
```

### Configure API Key

Obtain a Groq API key and configure it securely using environment variables or Google Colab Secrets.

```python
import os
os.environ["GROQ_API_KEY"] = "your_api_key"
```

Never expose API credentials in public repositories.

### Run the Project

The uploaded script is exported from Google Colab. Open it in Google Colab, configure the required dependencies and API key, and execute the notebook cells.

## Sample Interactions

Customer: Do you have eggless cakes?

Assistant: Yes, all cakes have eggless versions.

Customer: What is the price of a chocolate cake?

Assistant: The price of a chocolate cake is Rs. 650.

Customer: What is the price of six cupcakes?

Assistant: The total price is Rs. 480.

Customer: How early should I place an order?

Assistant: Orders require 24 hours' advance notice.

## Core Implementation

### LLM Integration

Integrates Groq-hosted language models using LangChain and the OpenAI-compatible chat completion interface.

### System Prompt Engineering

Defines the chatbot's role, bakery information, response guidelines, language preferences, and customer interaction rules.

### Price Calculation

Implements a reusable get_price() function to calculate product prices based on quantity.

### Conversation Management

Maintains recent conversation history using message lists and a configurable conversation turn limit.

### Logging and Error Handling

Uses Python decorators for function logging and exception handling for API rate limits and connection failures.

## Security Considerations

Store API credentials securely using environment variables or Google Colab Secrets.

Avoid committing API keys to public repositories.

Use prompt safety screening to identify potentially unsafe inputs.

Validate customer inputs before processing application functions.

## Future Enhancements

Integration with WhatsApp and web-based customer support.

Database integration for persistent customer and order management.

Automated order placement and tracking.

Payment gateway integration.

Advanced multilingual conversational capabilities.

Personalized product recommendations.

## Author

Vijay Varun

## License

This project is developed for educational and demonstration purposes. A formal license can be added before public distribution.
