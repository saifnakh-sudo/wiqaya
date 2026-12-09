# WIQAYA -- AI-Powered Post-Breach Identity Shield
> © 2026 Ahmed Saifeddine Nakhli / LUMIVYN LTD · All Rights Reserved  
> Proprietary software. Viewing permitted for portfolio evaluation only.  
> Unauthorized use, cloning, or reproduction is strictly prohibited.

> Prototype de cybersécurité — compétition à préciser

## Description

WIQAYA is a synthetic-data demonstration of post-breach identity protection, inspired by Moroccan cybersecurity challenges. It does not check real breach records or determine whether a real person was affected.

### Three modules:

1. **Breach Exposure Scanner** -- Check a fictional DEMO identifier or example.invalid email in the synthetic dataset
2. **AI Protection Plan** -- Personalized action plan based on Moroccan law (Loi 09-08, 05-20)
3. **Phishing Simulator** -- Learn to detect targeted scams exploiting your exposed data

## Installation

### Prerequisites
- Python 3.10+
- Optional OpenAI API key (predefined demo fallback available)

### Steps

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Set the OpenAI API key
# Windows PowerShell:
$env:OPENAI_API_KEY="sk-your-key-here"
# Mac/Linux:
export OPENAI_API_KEY="sk-your-key-here"

# 3. Create the synthetic database (required on first run)
python seed_database.py

# 4. Run the application
python app.py
```

Open http://localhost:5000 in your browser.

### Important note
The generated database contains 5,000 synthetic records. Use DEMO000001 or demo000001@example.invalid, never real identifiers. Existing databases require an explicit --reset-demo flag to regenerate. Demo fallback is labelled in the interface. Only category/source/score metadata is sent to the AI provider, not identifiers. Run locally; this is not a production breach lookup or legal advice.

## Tech Stack

| Component  | Technology         |
|------------|--------------------|
| Backend    | Python + Flask     |
| Database   | SQLite             |
| AI         | OpenAI GPT-4o      |
| Frontend   | HTML / CSS / JS    |
| Languages  | French / Arabic    |

## Project Structure

```
wiqaya/
-- app.py              Flask server + API endpoints
-- seed_database.py    Synthetic data generator
-- requirements.txt    Python dependencies
-- wiqaya.db           SQLite database
-- index.html          Main interface
-- style.css           Stylesheet
-- app.js              Frontend logic
```

## Legal Framework

WIQAYA references:
- Loi 09-08 -- Personal data protection
- Loi 05-20 -- Cybersecurity
- CNDP -- National Data Protection Commission
- DGSSI -- General Directorate of Information Systems Security

---

ENSA Kenitra -- Universite Ibn Tofail -- Mai 2026

## Recovery roadmap
After a successful demo scan, track category-specific recovery actions and export a local text summary without personal identifiers. Progress measures completed checklist items, not a reduction in real-world risk. The checklist is not persisted.

## Tests
`python -m unittest -v` and `node --check app.js` (Node.js optional for syntax checking).

## Competition demonstration
Start locally, choose the demo identifier, scan, show the risk categories, open the protection plan and quiz, then complete roadmap tasks and export the summary. Never enter actual personal information. The French/Arabic interface can be switched during the demo.

## Demonstration safeguards
The paid AI request cap is 20 calls per server process by default (`WIQAYA_AI_CALL_LIMIT`, range 0–100). Once exhausted, clearly labelled predefined content is used. This is a local demo safeguard, not an account billing limit. Restarting the server resets the counter. No real personal data should be submitted. Browser screenshots from CI are available as short-lived Actions artifacts.
