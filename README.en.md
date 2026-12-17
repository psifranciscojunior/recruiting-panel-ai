<p align="center"><a href="README.md">Português</a> · <b>English</b></p>

# Recruiting Panel + J assistant

<img src="https://img.shields.io/badge/type-case_study-a371f7?style=flat-square&labelColor=0d1117" alt="type: case study">

> [!NOTE]
> This repository is a case study. The code belongs to the organization where it was built; here you'll find scope, architecture and lessons learned, using fictitious data.

## The problem

Managers and HR tracked job openings across scattered spreadsheets, and process questions reached HR one by one.

## The solution

- Single web dashboard over the openings database: status, records and per-unit performance
- Access profiles (manager and admin) and an automatic weekly report
- **AI shortlist**: suggests criteria and interview questions from the job post; the recruiter reviews them before use
- **J assistant**: answers questions about the tool from an FAQ

## How it works

```mermaid
flowchart LR
  A[(Base spreadsheet)] --> B[Apps Script]
  B --> C[Web dashboard]
  C --> D{{Manager / HR}}
  B --> E[Anonymization]
  E --> F[LLM: Gemini / OpenAI]
  F --> G[Criteria + questions]
  C --> H[J assistant]
  H --> I[(FAQ)]
```

## Results

- Questions and guidance centralized in one place
- More autonomy to look up information
- Fewer one-on-one requests for recurring questions
- Standardized answers and faster access

## Privacy and LGPD

Personal data is stripped before any AI call. Access is role-based, and each manager sees only their own unit. Credentials never live in the code.

## Screens (fictitious data)

<img src="docs/01-painel.png" width="100%" alt="Openings overview by unit">

<sub>Openings overview by unit</sub>

<img src="docs/02-shortlist.png" width="100%" alt="Shortlist with AI-suggested criteria and questions">

<sub>Shortlist with AI-suggested criteria and questions</sub>

<img src="docs/03-assistente-j.png" width="100%" alt="J assistant answering questions from the FAQ">

<sub>J assistant answering questions from the FAQ</sub>

## Stack

`Google Apps Script` · `Google Sheets` · `HTML/CSS/JS` · `Gemini API` · `OpenAI API`
