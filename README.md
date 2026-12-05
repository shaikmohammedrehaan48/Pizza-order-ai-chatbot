# Pizza Order AI Chatbot

AI chatbot that takes pizza orders in chat and auto-saves them to Google Sheets using n8n.

## How it works
Chat Trigger -> AI Agent -> Google Sheets

User types: "I want Paneer Pizza, my name is Rehaan, phone 9876543210, address Kapra"

Bot extracts Name, Phone, Address, Order and saves to Sheet.

## Tech Used
- n8n
- AI Agent (GPT)
- Google Sheets API
- $fromAI() for structured data

## How to use
1. Import workflow.json into n8n
2. Connect your Google Sheets credentials
3. Activate workflow and open Chat URL