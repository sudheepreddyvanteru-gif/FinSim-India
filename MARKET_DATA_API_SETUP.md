# FinSim India — market quote/API configuration

This file explains how to enable genuine market quotes. **It does not contain an API key.**
Never commit a real provider key to this public repository or put one in `index.html`.

## 1. Existing built-in delayed quote feed

FinSim already has a quote loader that reads:

`data/market-quotes.json`

The repository currently has this feed disabled: `status=awaiting_authorization` and `quoteCount=0`. That is why the site can show dashes. The quote loader and manual historical CSV importer have been kept intact.

The existing exchange-snapshot workflow is for historical closing prices with a minimum 31-calendar-day lag. It is **not a live/intraday feed**, and it does not require an API key.

To enable it, the repository owner must first confirm that the applicable NSE and BSE data-sharing/public-display rights cover this public educational website. After that confirmation:

1. Open the repository on GitHub.
2. Go to **Settings → Secrets and variables → Actions → Variables**.
3. Add the repository variable `FINSIM_MARKET_DATA_AUTHORIZED` with value `true`.
4. Open **Actions → Update 31+ day delayed market data** and run the workflow.
5. Check `data/market-quotes.json` after the workflow completes. The site should only show prices when the file contains a valid dated quote snapshot.

Do not set the authorization variable unless the required rights have actually been confirmed. See [MARKET_DATA_SETUP.md](MARKET_DATA_SETUP.md) for the repository's fuller setup notes.

## 2. If you later add a live/delayed licensed API provider

GitHub Pages is static hosting. A provider API key must be kept on a private backend, not in this website's HTML or any public JSON file.

Use server-side environment variables such as:

```dotenv
MARKET_DATA_PROVIDER=your_licensed_provider
MARKET_DATA_API_BASE_URL=https://provider.example/api
MARKET_DATA_API_KEY=replace_with_your_private_key
```

These are **example names and placeholders only**; they are not a working provider account or a valid API key. Store the real key in your backend host's secret manager (or GitHub Actions Secrets if a server-side workflow uses it). Never commit the real `.env` file.

Your backend should verify the provider response, preserve the exchange/symbol identifiers and timestamps, and return only fields the provider agreement allows you to display. It should not return invented fallback prices. For the current static-site setup, the browser must call your own backend endpoint; it must not call a secret-key API directly.

## 3. Quote integrity

- Missing quotes remain unavailable; FinSim must not fill them with made-up prices.
- Show the provider timestamp and whether data is live, delayed, or historical.
- Keep NSE and BSE identifiers distinct.
- Confirm redistribution/display rights for every instrument class and exchange before publishing a public feed.
