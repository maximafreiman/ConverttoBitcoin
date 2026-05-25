# ₿ SATS — Bitcoin Monetary Standard Dashboard

> *"The future monetary standard already exists."*

A futuristic, Bitcoin-native exchange reference dashboard that redefines monetary measurement. Instead of measuring value in fiat, **everything is measured in Satoshis**.

![Bitcoin](https://img.shields.io/badge/Bitcoin-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-0EA5E9?style=for-the-badge&logo=tailwind-css&logoColor=white)

---

## What is this?

Instead of the traditional:
```
1 USD = 16,000 IDR
```

This dashboard shows:
```
1 USD = 1,002 sats
1 IDR = 0.06 sats
1 EUR = 1,091 sats
```

Bitcoin becomes the universal base denominator of value.

---

## Features

- **Live Sats Converter** — type any fiat amount, get real-time satoshi equivalent
- **Global Fiat Grid** — USD, IDR, EUR, GBP, JPY, SGD, AUD all measured in sats
- **Bitcoin Standard Section** — educational visualization of Bitcoin as unit of account
- **API Status Panel** — live monitoring terminal with force-refresh
- **Auto-refresh** — prices update every 30 seconds
- **Offline-safe** — graceful handling when connection drops

---

## Tech Stack

- **React 18** + **Vite** — frontend only, no backend
- **TailwindCSS** — utility-first styling
- **CoinGecko Public API** — free, no API key required
- **Vanilla fetch()** — no extra HTTP libraries

---

## Getting Started

```bash
# Clone the repo
git clone https://github.com/username/btc-sats-dashboard.git

# Enter the folder
cd btc-sats-dashboard

# Install dependencies
npm install

# Run locally
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## Data Source

All price data is fetched from the **CoinGecko public API**:

```
https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd,idr,eur,gbp,jpy,sgd,aud
```

- No API key required
- Refreshes every 30 seconds
- Handles offline/error states gracefully

---

## Project Structure

```
src/
├── components/
│   ├── Hero.jsx                  # Glowing BTC orb + live hero metrics
│   ├── SatsConverter.jsx         # Interactive fiat → sats converter
│   ├── FiatGrid.jsx              # 7-currency card grid
│   ├── CurrencyCard.jsx          # Individual currency card
│   ├── BitcoinStandardSection.jsx # Education + orbital visualization
│   ├── ApiStatusPanel.jsx        # Terminal-style status monitor
│   └── BackgroundEffects.jsx     # Ambient glows + particles
├── hooks/
│   └── useBitcoinRates.js        # Data fetching + polling logic
├── utils/
│   ├── sats.js                   # Satoshi calculation formulas
│   └── formatters.js             # Number + time formatting
├── App.jsx
├── main.jsx
└── index.css
```

---

## License

MIT — free to use, modify, and distribute.
