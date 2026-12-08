# AI-55: App Review Feature-Request Miner

## Project objective
Upload app-store reviews, validate the CSV, classify each review with the Groq API as Bug, Feature Request, Praise, or Other, group actionable reviews into backlog items, and calculate verified counts with Pandas.

## Mandatory CSV columns
- `review_id`
- `app_version`
- `stars` (1–5)
- `review_date`
- `review_text`
- `device` (Android/iOS)

The application checks that the CSV has at least 150 rows, all required columns, valid stars, valid dates, non-empty review text, unique review IDs, and valid device values.

## Setup
1. Install Python 3.10 or newer.
2. Open a terminal in this project folder.
3. Create and activate a virtual environment (recommended).
4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Copy `.env.example` to `.env`.
6. Add your own Groq API key to `.env`:

   ```text
   GROQ_API_KEY=your_real_key
   GROQ_MODEL=llama-3.3-70b-versatile
   ```

7. Run the application:

   ```bash
   streamlit run app.py
   ```

8. Upload `data/app_reviews.csv` to test the sample dataset.

## Groq API key security
- Never paste a real key into `app.py`.
- Never commit `.env` or a real API key to GitHub.
- For Streamlit Community Cloud, add `GROQ_API_KEY` under App Settings > Secrets.
- The app removes common email and @username patterns before sending review text to Groq. Synthetic sample data is included; do not test with real personal or confidential reviews.

## Processing workflow
CSV upload → CSV validation → username/email cleaning → Groq classification → grouping by normalized backlog title → Pandas verification of request counts using assigned review IDs → backlog display and CSV download.

Groq is used only for review classification and generating short backlog titles/user stories. Pandas calculates all counts, averages, filters, and version/device splits.

## Important limitations to document in your submission
- The starter implementation groups reviews when the model returns the same backlog title. Similar requests may receive slightly different titles; manually inspect at least three clusters as required by the assignment.
- Groq API model availability and rate limits can change. If the configured model is unavailable, choose a currently supported model in the sidebar or update `GROQ_MODEL`.
- This is a beginner starter implementation. Complete the required 10-input test log, inspect three clusters manually, make exactly one prompt improvement, and record the re-test honestly before submission.
