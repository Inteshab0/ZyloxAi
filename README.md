# Zylo AI starter

A responsive starter UI for an all-in-one AI workspace using plain HTML, CSS, and JavaScript.

## Run it locally
1. Download and unzip `zylo-ai-starter.zip`.
2. Open the `zylo-ai` folder.
3. Easiest: open `index.html` in a browser. Or run `python -m http.server 8000` in the folder and visit `http://localhost:8000`.

## What works now
- Responsive UI and animated hover states
- AI Chat, Writer, Code Assistant, Idea Generator, and Summarizer tabs
- Demo replies and new conversation reset

## Demo only / not implemented
Replies are built-in examples and do not come from a live AI model. There is no real login, database, payment processing, or AI API connection. Do not collect real passwords or card details.

## Make it real
Connect a model provider through a server-side `/api/chat` endpoint. Store API keys in server environment variables, never in `app.js` or browser code. Add rate limiting, input limits, privacy disclosures, and usage limits. Real login needs an authentication provider; payments need a trusted payment processor and server-side verification.

## Free front-end deployment
You can host this static demo using GitHub Pages: upload `index.html`, `styles.css`, `app.js`, and this README to a repository, then open Settings → Pages and deploy from the `main` branch/root. GitHub Pages hosts the front end only; it cannot protect a private API key or run your AI backend. Check current free-tier limits before selecting a backend host/provider.
