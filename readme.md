# Founding Engineer Task: LLM-Powered Company Profiler

We'd like to see how you approach building a simple, end-to-end product using an LLM.

## Goal

Build a small app (CLI, script, or web app — your choice) that takes a **company name** as input and outputs a **structured profile** of that company, using an LLM to fill in the fields.

## Input

A string input representing the company name (e.g., `"Apple"`)

## Output

A structured object (JSON or UI) with the following fields:

- `company_name`
- `industry`
- `Founding date`
- `business_model` (e.g., B2B SaaS, marketplace, etc.)
- `target_customers` (e.g., enterprise, SMBs, developers, etc.)
- `key_value_proposition` (A short paragraph of few sentences)
- `geographical_focus` (e.g., US, Europe, Global)
- `funding_stage` (e.g., Seed, Series A, Public)

## 🔧 What to Build

1. Use any **public data source** (e.g., Wikipedia, Crunchbase, Clearbit) or mock a static response
2. Use an **LLM (e.g., OpenAI API)** to extract or infer the above fields from the data
3. Output the structured profile in a clear format (console, JSON file, or rendered in a browser)

## Bonus Points

- Clear prompt design and structure
- Thoughtful fallback logic when data is missing
- Unit tests or description of your testing approach
- Lightweight README with setup steps and assumptions
- Clean code and separation of concerns

## Timebox

Please aim to spend **4–5 hours** on this. We're not looking for production-ready polish — just enough to showcase how you think, structure things, and work with LLMs.

## Submission

You can send:
- A GitHub repo (with README)
- Or walk through the code live with us

Looking forward to seeing what you build!