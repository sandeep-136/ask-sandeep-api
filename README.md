# ask-sandeep-api

Small server-side proxy for the "Ask Sandeep" chat on https://portfolio-3d-pyzb.onrender.com/.

- The Gemini API key is read from the `GEMINI_API_KEY` environment variable and never sent to the browser.
- `POST /ask` takes a question and up to 6 matching passages from the portfolio. The model may only answer from those passages, otherwise it replies "I could not find that here."
- Only the portfolio origin is allowed. Limits: 10 requests per minute and 40 per hour per IP, 300 per day in total. Over the limit the site falls back to plain retrieval.
- Nothing is stored. No dependencies.

A project by Sandeep Sagar
