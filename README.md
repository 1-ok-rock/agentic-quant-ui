# Agentic Quant UI

Mobile-first UI prototype for the Agentic Quant Harness.

**Demo:** https://agentic-quant-ui-demo.vercel.app

## Run locally

Open `index.html` in a browser, or serve the repository using `python -m http.server 8000` and open http://localhost:8000. No package installation or build step is required. HTTPS or localhost is recommended for microphone access.

## Main features

- Agent-driven workspace built from reusable UI blocks.
- Branching research graph, model retraining and validation AUC comparison.
- Artifact Vault for research reports and charts.
- Strategy Vault and simulated deployment and monitoring.
- Loading indicators, button feedback, animated charts and completion notifications.

Try these commands in sequence: `Show learning curve`, `Make features stationary`, `Train again`, `Compare AUC`, `Open artifacts`. Browser speech recognition is optional; text commands always remain available.

## Files

- `index.html`: HTML, CSS and JavaScript for the prototype.
- `INTEGRATION.md`: suggested backend and Telegram integration points.
- `UI_REPORT.md`: short UI section for the final report.

## Current limitations

This is a frontend prototype. Data, ML operations, command interpretation and TradeStation deployment are simulated. No actual broker orders, live backend calls or Telegram integration are implemented here. State resets on reload. Browser speech recognition depends on device and browser support. The demo approval code is not production authentication.
