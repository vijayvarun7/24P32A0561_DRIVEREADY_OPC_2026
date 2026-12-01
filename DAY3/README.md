# AI-Powered Indoor Plant Store Assistant

## Project Overview

The AI-Powered Indoor Plant Store Assistant is an intelligent customer support and ordering chatbot developed using Python, LangChain, and Groq-hosted Large Language Models.

The system helps customers explore indoor plants, understand plant-care requirements, check product availability, calculate order prices, and enquire about purchasing. It uses AI-powered conversations and tool-calling capabilities to provide accurate and context-aware customer assistance.

## Key Features

1. AI-Powered Customer Support: Provides natural and context-aware responses using Groq-hosted language models.

2. Plant Recommendations: Suggests suitable indoor plants based on customer requirements and environmental conditions.

3. Plant Care Guidance: Provides simple and practical information about indoor plant maintenance.

4. Product Catalogue: Maintains plant names and their corresponding prices.

5. Stock Availability Checking: Uses custom tools to verify the available quantity of each plant.

6. Automated Price Calculation: Calculates order totals based on plant quantities and decorative pot requirements.

7. AI Tool Calling: Integrates custom Python functions with the language model to perform stock verification and price calculations.

8. Business Rule Enforcement: Prevents the chatbot from inventing prices, stock information, delivery details, or order confirmations.

9. Automated Testing: Uses CSV-based test cases to evaluate chatbot responses and calculate the test pass rate.

10. Prompt Engineering: Uses structured system prompts to maintain consistent and reliable chatbot responses.

## Technologies Used

Python for application development.

LangChain for LLM orchestration and prompt management.

LangChain-Groq for connecting to Groq-hosted language models.

GPT-OSS-20B for AI-powered customer interactions.

ChatPromptTemplate for structured prompt creation.

StrOutputParser for processing model responses.

Python CSV Module for automated chatbot testing.

Python Functions and Decorators for business logic and reusable operations.

## Product Catalogue

| Plant Name | Price |
|---|---:|
| Snake Plant | Rs. 450 |
| Money Plant | Rs. 250 |
| Peace Lily | Rs. 550 |
| Areca Palm | Rs. 700 |
| ZZ Plant | Rs. 600 |

Additional Information:

Decorative pot price: Rs. 100 per pot.

Each plant includes a basic care instruction card.

Orders require at least 12 hours' advance notice.

Delivery is available only within the business service area.

## Project Structure

```text
AI-Indoor-Plant-Assistant/
|
|-- task3.py
|-- test.csv
|-- README.md
```

The test.csv file is required for executing the CSV-based testing function and should contain the question and must_include columns.

## Installation and Setup

### Install Dependencies

```bash
pip install langchain langchain-groq langchain-core
```

Additional dependencies used by the notebook:

```bash
pip install langchain-community mypy_extensions
```

### Configure API Key

Obtain a Groq API key and configure it through Google Colab Secrets using the key name GROQ_API_KEY.

The uploaded implementation uses Google Colab userdata to retrieve the API key.

### Initialize the Language Model

The project uses the GPT-OSS-20B model through the Groq API with LangChain integration.

### Run the Project

Open the Python notebook export in Google Colab, configure the API key, install the dependencies, and execute the cells in sequence.

## Core Implementation

### Language Model Integration

Connects the GPT-OSS-20B model through Groq and LangChain to generate intelligent customer responses.

### Prompt Engineering

Defines the chatbot's role, product catalogue, business information, customer interaction guidelines, and response restrictions.

### Plant Availability Verification

Implements the check_stock() tool to retrieve the available quantity of a requested plant.

### Automated Price Calculation

Implements the calculate_price() tool to calculate the total order cost based on plant quantity and decorative pots.

### Agentic AI Tool Calling

Uses LangChain tool integration and model binding to allow the AI assistant to invoke custom Python functions when required.

### Automated Testing

Implements a CSV-based testing mechanism that compares chatbot responses against expected keywords and calculates the overall test pass rate.

### Plant Recommendation

Uses the language model to recommend indoor plants based on customer requirements, including low-sunlight environments.

## Sample Interactions

Customer: I want two Peace Lilies with two decorative pots. Check availability and calculate the total price.

Assistant: Five Peace Lilies are available. The total price for two plants and two decorative pots is Rs. 1300.

Customer: My room receives very little sunlight. Suggest a suitable indoor plant.

Assistant: The assistant recommends a suitable plant from the available catalogue and explains its suitability.

## Security and Reliability

API credentials are retrieved through Google Colab Secrets.

The assistant follows predefined business rules to avoid generating unsupported information.

Stock availability is checked using predefined catalogue data.

Price calculations are performed through Python functions rather than relying solely on AI-generated calculations.

The chatbot avoids claiming that an order is confirmed without actual confirmation.

## Future Enhancements

Integration with a database for real-time inventory management.

Online ordering and order confirmation functionality.

Customer order history and personalized recommendations.

Integration with WhatsApp and web-based platforms.

Plant image recognition and disease detection.

Real-time delivery tracking and payment integration.

Enhanced multilingual customer support.

## Author

Vijay Varun

## License

This project is developed for educational and demonstration purposes. A formal license can be added before public distribution.
