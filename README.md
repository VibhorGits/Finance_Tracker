# Finance Tracker

A personal finance dashboard for importing transaction statements, organizing accounts, and reviewing spending. It provides account-based analytics, transaction categorization, subscription tracking, and AI-powered answers to questions about your finances.

## Features

- Import CSV transaction statements into an account
- View spending, income, cash flow, and transaction counts
- Explore spending by category
- Review transactions and update their categories
- Track subscriptions
- Ask questions about account activity using Google Gemini

## Tech Stack

- **Frontend:** React 19, Vite 7, Tailwind CSS 4
- **Charts and UI:** Chart.js, `react-chartjs-2`, Lucide React
- **HTTP and CSV utilities:** Axios, Papa Parse
- **Backend:** Python, FastAPI, Uvicorn, Pydantic
- **Data:** MongoDB Atlas, PyMongo, pandas
- **AI:** Google Generative AI (Gemini)

## Prerequisites

- Node.js and npm
- Python 3.10 or later
- A MongoDB database
- A Google AI API key for the Ask AI feature

## Installation

Clone the repository and install frontend dependencies:

~~~bash
git clone https://github.com/VibhorGits/Finance_Tracker.git
cd Finance_Tracker
npm ci
~~~

Install backend dependencies:

~~~bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install fastapi "uvicorn[standard]" pandas pymongo pydantic python-multipart google-generativeai python-dotenv
~~~

On Windows, activate the virtual environment with:

~~~powershell
.venv\Scripts\Activate.ps1
~~~

Set the Google API key in `backend/.env`:

~~~dotenv
GOOGLE_API_KEY=your_google_ai_api_key
~~~

The backend currently defines its MongoDB connection URI in `backend/main.py`. Replace it with your own MongoDB URI before starting the app, and keep database credentials private. If the URI already in the repository is a real credential, rotate it.

## Run the App

Start the backend from the repository root in one terminal:

~~~bash
source .venv/bin/activate
python -m uvicorn backend.main:app --reload
~~~

Start the frontend in another terminal:

~~~bash
npm run dev
~~~

Open the local URL printed by Vite, usually `http://localhost:5173`. The frontend expects the API at `http://127.0.0.1:8000`.

## Usage

1. Open **Accounts** and create an account.
2. From the dashboard, choose **Import More Data** and upload a CSV statement for that account.
3. Use **Dashboard** to review account totals and spending by category.
4. Visit **Transactions**, **Needs Review**, or **Subscriptions** to explore and manage the imported data.
5. Open **Ask AI** to ask a question about the selected account. This feature requires `GOOGLE_API_KEY`.

The backend API is also available at `http://127.0.0.1:8000/docs` when running. For example, create an account with:

~~~bash
curl -X POST http://127.0.0.1:8000/accounts/ \
  -H "Content-Type: application/json" \
  -d '{"account_name":"Everyday account","account_type":"Checking"}'
~~~

## Project Structure

~~~text
Finance_Tracker/
├── backend/
│   ├── main.py                 # FastAPI app, database operations, analytics, AI
│   └── check_models.py         # Lists available Google Generative AI models
├── public/                     # Static assets
├── src/
│   ├── components/             # Dashboard, accounts, transactions, uploads, AI, and UI
│   ├── App.jsx                 # Main app and navigation
│   ├── App.css                 # App styles
│   ├── index.css               # Global styles
│   └── main.jsx                # React entry point
├── index.html
├── package.json                # Frontend dependencies and scripts
├── package-lock.json
├── vite.config.js
└── eslint.config.js
~~~

## Frontend Scripts

~~~bash
npm run dev      # Start the development server
npm run build    # Create a production build
npm run preview  # Preview the production build
npm run lint     # Run ESLint
~~~
