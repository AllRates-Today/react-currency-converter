# react-currency-converter

A currency converter in React + Vite that works the moment you clone it. Rates are the **official tables published by 141 central banks and 68 [tax and customs authorities](https://allratestoday.com/tax-authority-rates-api/)** (ECB, Fed, Bank of England, RBI, HMRC and more), fetched from a keyless, CORS-open endpoint. No API key, no backend, nothing to configure.

## Use this template

Click **Use this template** on GitHub, or:

```sh
npm install
npm run dev
```

## How it works

`src/rates.js` fetches `https://allratestoday.com/api/open/central-bank/<bank>` and resolves any pair from the published table: directly, by inverse, or as a cross via the bank's home currency. The UI shows which, because that distinction matters on invoices and tax filings.

Want the same data as static files? [central-bank-exchange-rates](https://github.com/AllRates-Today/central-bank-exchange-rates) publishes every table daily as JSON and CSV on jsDelivr.

## Real-time rates

Official tables are once-a-day fixings. For live mid-market rates across 160+ currencies you need a [free API key](https://allratestoday.com/register), and the call must be made from a server so the key is never shipped to the browser. The [Next.js starter](https://github.com/AllRates-Today/nextjs-currency-starter) shows that pattern.

## License

MIT. Rate data is free to use with attribution to [AllRatesToday](https://allratestoday.com).

## 🔗 Links

- **AI agents:** Claude Code plugin `/plugin marketplace add AllRates-Today/claude-code-plugin` · hosted MCP endpoint `https://allratestoday.com/api/mcp` (keyless)
- **New in Oct 2026:** agents can self-issue a trial key — `POST https://allratestoday.com/api/agent/keys` (JSON) → 100 calls / 7 days — and read the keyless [Daily Reference Rate](https://allratestoday.com/reference-rate/) (16:00 London fix) at `https://allratestoday.com/api/open/reference-rate`
- **API Documentation:** [allratestoday.com/developers](https://allratestoday.com/developers)
- **Register (Free):** [allratestoday.com/register](https://allratestoday.com/register)
- **Dashboard:** [allratestoday.com/profile](https://allratestoday.com/profile)
- **Status:** [allratestoday.com/status](https://allratestoday.com/status)
- **Postman:** [allratestoday.com/postman](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- **GitHub:** [github.com/AllRates-Today/react-currency-converter](https://github.com/AllRates-Today/react-currency-converter)
