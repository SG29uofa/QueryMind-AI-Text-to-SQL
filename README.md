# QueryMind AI: Natural Language to SQL Analytics System

QueryMind AI is a local AI-powered Text-to-SQL analytics system that converts business questions written in plain English into SQL queries using LangChain, Ollama, and MySQL.

## Project Overview

The goal of this project is to make database analytics more accessible by allowing users to ask questions in natural language instead of manually writing SQL queries.

Example question:

> What is the total sales for Geiss Company?

The system generates a SQL query, executes it against a MySQL database, and validates the result against manually written SQL and Excel outputs.

## Tech Stack

- Python
- LangChain
- Ollama
- Local LLM
- MySQL
- MySQL Workbench
- SQLAlchemy
- PyMySQL
- Pandas
- Canva for demo presentation

## Workflow

1. User asks a business question in natural language.
2. LangChain sends the question and database schema to a local LLM through Ollama.
3. The LLM generates a SQL query.
4. The SQL query is executed against a MySQL database.
5. The result is compared with manual SQL and Excel validation.
6. Final output is verified for correctness.

## Key Features

- Natural language to SQL query generation
- Local LLM execution using Ollama
- MySQL database integration
- LangChain-based prompt and chain workflow
- Manual SQL validation
- Excel-based result verification
- No paid API key required

## Example

Natural language question:

```text
What is the total sales for Geiss Company?
