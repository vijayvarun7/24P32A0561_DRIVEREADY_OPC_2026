# **Sweet Crumbs Home Bakery – AI Order Assistant**

## **Project Overview**

This project implements an AI-powered order assistant for Sweet Crumbs Home Bakery using LangChain and Groq. It helps customers check bakery opening hours, calculate product prices, place cake orders, and save order details to Google Sheets.

## **Features**

- AI-powered customer interaction using LangChain.
- Answers questions about bakery opening hours.
- Calculates prices based on product and quantity.
- Supports plum cake, chocolate cake, and cupcakes.
- Collects customer details before confirming orders.
- Supports eggless cake orders.
- Saves confirmed orders to Google Sheets.
- Maintains conversation history.
- Supports English and Telugu communication.

## **Technologies Used**

- Python
- LangChain
- LangChain Groq
- Groq LLM (openai/gpt-oss-20b)
- Pydantic
- Google Colab
- Google Sheets API
- Google Authentication

## **Menu and Pricing**

| Product        | Price  |
| -------------- | ------ |
| Plum Cake      | Rs 500 |
| Chocolate Cake | Rs 650 |
| Cupcake        | Rs 80  |

## **Business Rules**

- Orders must be placed at least 24 hours in advance.
- Eggless versions are available for every cake.
- Price-related questions are handled using the price tool.
- Business-hour questions are handled using the opening-hours tool.
- Orders are saved only after collecting all required customer details.

## **Setup and Execution**

1. Open the notebook in Google Colab.
2. Install the required Python packages.
3. Configure the `GROQ_API_KEY` in Google Colab Secrets.
4. Execute the notebook cells sequentially.
5. Complete Google authentication when prompted.
6. Allow the notebook to create the Google Sheet.
7. Run the final cell to interact with the AI assistant.

## **Google Sheets Integration**

The project creates a Google Spreadsheet named `Sweet Crumbs Orders`.

It stores the following information:

- Customer Name
- Product Name
- Quantity
- Pickup Date
- Eggless Preference
- Total Price

## **Example Interaction**

**Customer:** What are your opening hours on Saturday?

**Customer:** What is the price of three cupcakes?

**Customer:** My name is VIJAY VARUN. I would like to order two eggless chocolate cakes for 24 Dec.

The AI assistant collects the required details, calculates the order price, and saves the confirmed order to Google Sheets.

## **Important Notes**

- This notebook is designed to run in Google Colab.
- A valid Groq API key is required.
- Google authentication is required for spreadsheet access.
- Keep API keys confidential.
- Ensure the connected Google account has permission to create and edit spreadsheets.
