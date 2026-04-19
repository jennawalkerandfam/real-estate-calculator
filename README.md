# Real Estate Leverage Calculator

A single-file interactive calculator for planning real estate investments using leveraged and cash assets.

## Features

- **Leveraged assets** — input equity assets with individual deploy percentages, subject to your LTV setting
- **Cash assets** — input liquid assets with individual deploy percentages, leveraged the same as equity
- **LTV slider** — set your loan-to-value ratio to calculate purchasing power across all assets
- **Target properties** — add properties with custom purchase price, down payment, cap rate, and monthly debt expense
- **Per-property metrics** — gross income, net income, and cash-on-cash return calculated automatically
- **Other income** — add any additional monthly income sources (salary, dividends, etc.)
- **Combined total assets** — tracks leveraged assets + cash + property values in one place
- **Persistent storage** — all data saves automatically to localStorage so your inputs survive page refreshes

## Usage

Open `index.html` directly in any browser — no server or build step required.

To host on GitHub Pages:
1. Push this repo to GitHub
2. Go to Settings → Pages
3. Set source to `main` branch, root folder
4. Your calculator will be live at `https://yourusername.github.io/your-repo-name`

## How the math works

- **Purchasing power** = remaining equity ÷ (1 − LTV)
- **Remaining equity** = total deployed equity − committed down payments
- **Net monthly income** = (property price × cap rate ÷ 12) − monthly debt expense
- **Cash-on-cash return** = (net monthly income × 12) ÷ down payment × 100
