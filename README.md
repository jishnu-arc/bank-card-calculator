# Card & Bank Calculator

Free, private calculators for everyday money decisions. Built for Indian users (₹ and lakh/crore formatting). Everything runs in your browser, with no sign-up, no tracking and no server.

**[Live demo](https://jishnu-arc.github.io/bank-card-calculator/)**

## Calculators

| Tool | What it shows |
|---|---|
| Credit card payoff | Time and interest to clear a balance, compared with paying only the minimum due |
| Loan EMI | Monthly EMI, total interest and total payable |
| Fixed deposit | Maturity amount with quarterly compounding |
| Recurring deposit | Maturity amount for monthly deposits |
| SIP | Estimated value of monthly investments |

## Why the credit card tool matters

Card interest is often 36% to 42% per year. Paying only the minimum due can keep a balance alive for many years. The payoff calculator shows the real cost side by side.

## Features

- Works offline and installs as an app (PWA)
- Automatic light and dark mode
- Mobile friendly and keyboard accessible
- Direct links to each calculator, for example `#emi`
- No dependencies and no build step

## Run locally

```bash
git clone https://github.com/jishnu-arc/bank-card-calculator.git
cd bank-card-calculator
python3 -m http.server 8000
```

Open http://localhost:8000

## Deploy on GitHub Pages

Settings → Pages → Deploy from a branch → `main` and `/ (root)`.

## Disclaimer

Results are estimates for planning only. Actual figures depend on your bank's rules, fees, taxes and compounding. This is not financial advice.

## Contributing

Ideas welcome: GST calculator, home loan prepayment, PPF, tax slab comparison.

## License

[MIT](LICENSE)
