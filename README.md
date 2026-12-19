# MerchMind AI

**AI-powered merchandising intelligence dashboard** built with Flask, Pandas, Chart.js, Bootstrap 5, and Google Gemini.

Upload your inventory CSV to get real-time KPI metrics, automated pricing/restock decisions, interactive analytics charts, and context-aware AI insights — wrapped in a responsive glassmorphism UI with **Dark** and **Light** themes.

---

## Features

- **Dynamic KPI Cards** — Live metrics calculated directly from the loaded dataset:
  - **Active Products** (total SKU rows)
  - **Low Demand Alerts** (items flagged as `Low` demand)
  - **Total Stock Units** (sum of stock quantities)
  - **AI Interventions** (products requiring `Reduce Price` or `Restock`)
- **CSV Inventory Upload** — Upload any CSV with `product`, `demand`, and `stock` columns to refresh the table, KPIs, stock chart, and AI assistant context immediately.
- **Automated Decision Engine** — Evaluates each item on the fly:
  - `Low` demand & stock `> 30` → **Reduce Price**
  - `High` demand & stock `< 20` → **Restock**
  - Otherwise → **Hold**
- **AI Assistant (Google Gemini)** — Answers questions against your current inventory table using `gemini-flash-lite-latest` with `gemini-2.5-flash-lite` backup and a keyword-based fallback so the UI stays usable even if API quota is exhausted.
- **4-Chart Analytics Grid (Chart.js)**:
  - **Predicted Revenue** (line chart — illustrative trend data)
  - **Projected Loss** (line chart — illustrative trend data)
  - **Net Profit** (line chart — illustrative trend data)
  - **Active Stock Units** (bar chart — dynamically bound to your CSV data)
- **Dark & Light Theme Switcher** — Smooth theme toggle that updates cards, tables, inputs, and all Chart.js colors/tooltips together.
- **Responsive Design** — Adapts smoothly across desktop, tablet, and mobile screens using Bootstrap 5.

---

## Screenshots

### Dark Theme & Light Theme

| Dark Theme | Light Theme |
| :---: | :---: |
| ![MerchMind AI Dark Theme](screenshots/dark-theme.png) | ![MerchMind AI Light Theme](screenshots/light-theme.png) |

### Responsive Mobile View

<p align="center">
  <img src="screenshots/responsive-mobile.png" alt="MerchMind AI Responsive Mobile View" width="280">
</p>

---

## Tech Stack

- **Backend:** Python, Flask, Pandas, `python-dotenv`
- **AI Integration:** Google Generative AI SDK (`google-generativeai`)
- **Frontend:** HTML5, CSS3 (Glassmorphism + CSS Variables), Bootstrap 5.3, Bootstrap Icons, Google Fonts (`Outfit`), Chart.js

---

## Project Structure

```text
Merchmind/
├── app.py                   # Flask server, CSV handler, decision logic & Gemini AI copilot
├── requirements.txt         # Python dependencies
├── .env.example             # Environment variable template
├── .gitignore               # Ignores .env, virtual environments, caches, OS files
├── templates/
│   └── index.html           # Responsive dashboard UI with Dark/Light themes & Chart.js
├── static/
│   └── style.css            # Base styles
└── screenshots/
    ├── dark-theme.png       # Desktop dark mode preview
    ├── light-theme.png      # Desktop light mode preview
    └── responsive-mobile.png # Mobile responsive preview
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/rabishankar21/Merchmind.git
cd Merchmind
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**
```powershell
python -m venv env
.\env\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv env
source env/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure your Gemini API key

Copy `.env.example` to `.env` and add your key from [Google AI Studio](https://aistudio.google.com/):

```env
GOOGLE_API_KEY=your_gemini_api_key_here
```

### 5. Run the application

```bash
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

---

## CSV Upload Format

Upload a `.csv` file containing these three columns (case-insensitive headers):

```csv
product,demand,stock
Shoes,Low,50
Dress,High,10
TV,Medium,30
Laptop,High,5
Mobile,Low,60
```

If an uploaded file cannot be parsed or is missing required columns, the app safely falls back to the default sample dataset.

---

## Notes & Next Steps

- Inventory data is currently stored in memory (`df_global`) and resets on server restart; migrating to SQLite/PostgreSQL is a great next step.
- Revenue, Loss, and Profit charts currently display illustrative weekly trend series while Active Stock Units, KPIs, table rows, and AI context reflect the live CSV.
- For production deployment, run with a WSGI server (e.g., Gunicorn) with `debug=False`.
- Never commit your `.env` file or API keys — `.env` is already excluded in `.gitignore`.
