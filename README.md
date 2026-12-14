# Multi-Agent Data Analysis Agent

Multi-agent data analysis platform, upload a CSV file, ask a question in plain English, and specialised AI agents plan, query, check, chart and explain the data.

## The Problem

Business teams have data in CSV (Comma-Separated Values) and Excel files, but answering a simple question like "Why did sales drop in Texas last month?" needs SQL (Structured Query Language), Python code, data quality checks and a chart. This takes time and technical skill.

## The Solution

This project uses multiple AI agents that work in sequence, each with one job:

1. **Planner Agent** - reads the question and makes a step-by-step plan
2. **Data Agent** - writes and runs SQL and Python on the uploaded data
3. **Data Quality Agent** - checks for missing values, wrong types and errors in the result
4. **Chart Agent** - creates the right chart for the answer
5. **Reviewer Agent** - checks the final answer against the data before showing it

The user only uploads a file and asks in plain English. The agents do the technical work.

## Real-Time Example

**User uploads:** `sample_sales.csv`
**User asks:** "Which region had the highest total sales?"

**Agents:**
- Planner creates the plan
- Data Agent groups sales by region and calculates the total
- Data Quality Agent checks the totals
- Chart Agent creates a bar chart by region
- Reviewer confirms the answer and explains it in simple words

## Tech Stack

- **Python** — main programming language
- **LLM (Large Language Model)** — the AI model that understands the question and plans the work
- **LangGraph** — connects the agents in order and passes work between them (multi-agent orchestration)
- **pandas** — Python library for working with table data
- **SQL** — language used to query the data
- **Plotly** — creates charts
- **Streamlit** — the web screen where the user uploads a file and asks a question
- **FastAPI (Fast Application Programming Interface)** — exposes the system as an API (Application Programming Interface)

## Key Features

- Multi-agent orchestration — 5 agents, each with a clear role
- Tool-calling — agents call SQL, Python and chart tools to do real work, not just chat
- Data quality check before the answer is shown
- Reviewer check to reduce wrong answers
- Evaluation — 5 fixed questions with pass / fail results
- Works on any uploaded CSV file, not only the sample file

## Project Status

In progress — built step by step.

## Author

**Snehitha Borra**
AI Software Engineer

GitHub: https://github.com/SBorra25
LinkedIn: https://www.linkedin.com/in/b-snehitha-391750295
