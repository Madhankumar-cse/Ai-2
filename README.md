# Ai-2
# AI Support Ticket Triage Agent

## Project Overview

An AI-powered customer support triage agent built using Google Gemini API and Python.

The agent reads customer support tickets, identifies their categories, gathers relevant information using Python tools, and generates professional customer replies.

## Technologies Used
- Python
- Google Gemini API
- Google Colab
- JSON
- Function Calling

## Tools
1. `classify_ticket_category()` – Classifies tickets into billing, shipping, bug, or other.
2. `check_refund_eligibility()` – Checks refund eligibility using an order ID.

## Key Features
- Processes 12 sample support tickets.
- Uses Gemini function calling.
- Supports multiple tool calls.
- Implements a multi-turn tool-calling loop.
- Includes a maximum 5-round safety limit.
- Generates customer reply drafts.
- Saves ticket results in JSON format.

## Execution

1. Install the Google Gemini SDK.
2. Configure the Gemini API key using Google Colab Secrets.
3. Run the notebook cells.
4. Process all sample tickets.
5. Review the generated categories and replies.

## Project Files
- `Week_2_AI_Support_Triage_Agent.ipynb`
- `tickets.json`
- `agent_results.json`
- `README.md`

## Learning Outcomes

Learned how to design Python tools, configure Gemini function calling, implement multi-turn agent workflows, and handle tool execution safely.

**Project:** AI Support Ticket Triage Agent  
**Developer:** Madhan Kumar S L
