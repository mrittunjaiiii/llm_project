# LLM Mini Project

A Python mini project helps HR teams compare resumes with a job description and shortlist candidates whose experience and skills best match the role, connects to the Groq API and uses a language model to work with a job description and resume information.

## About

This project was created as a hands-on exercise in using a large language model (LLM) from Python. It loads an API key from a local `.env` file, sends information to the Groq API, and uses Pydantic for structured data.

## Features

- Connects to the Groq API
- Loads the API key from an environment file
- Uses a job description as input
- Uses Pydantic models to structure information

## Requirements

- Python 3.10 or later
- A Groq API key

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/mrittunjaiiii/llm_project.git
cd llm_project
```

### 2. Create and activate a virtual environment

**Windows PowerShell:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS or Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install groq python-dotenv pydantic
```

### 4. Add your Groq API key

Create a file named `.env` in the project folder and add:

```env
GROQ_API_KEY=your_api_key_here
```

Replace `your_api_key_here` with your own key. Keep `.env` private; never commit API keys to GitHub.

## Run

From the project folder, run:

```bash
python mini_project.py
```

## Project structure

```text
llm_project/
├── mini_project.py
├── .gitignore
└── README.md
```

## Security and privacy

- Do not upload your `.env` file or share your API key.
- Use only resume data that you have permission to process.
- Avoid publishing personal resume files in this repository.
