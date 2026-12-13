# KyatScope

KyatScope is a static, single-page web app that shows foreign-exchange rates in Myanmar kyat (MMK). The interface is in Burmese, with currency names also given in English.

## မြန်မာဘာသာ အကျဉ်းချုပ်

KyatScope သည် ငွေကြေး ၁၀၀ မျိုးအတွက် မြန်မာကျပ် (MMK) လဲလှယ်နှုန်းများကို ပြသသော ဝဘ်အက်ပ်ဖြစ်ပါသည်။ ငွေကြေးလဲလှယ်တွက်ချက်ကိရိယာ၊ နှုန်းထားဂရပ်များ၊ crypto နှင့် အမေရိကန်စတော့အချက်အလက်များလည်း ပါဝင်ပြီး အသုံးပြုသူမျက်နှာပြင်မှာ မြန်မာဘာသာဖြင့် ဖြစ်ပါသည်။ Live demo ကို လက်ရှိတွင် ခေတ္တရပ်နားထားပါသည်။

**Live demo:** https://kyatscope.vercel.app (currently paused)

## What it does

- **Exchange rates for 100 currencies:** 38 currencies have market rates, each showing a market buy price, a market sell price, and the daily change in percent; the other 62 show bank rates only. Some currencies are quoted per 100 or 1,000 units (for example, JPY per 100 and KRW and VND per 1,000); the page states the unit for each currency.
- **Market and bank rates:** switch between market rates and bank rates. The rates table shows market buy/sell prices, the daily change, bank buy/sell prices, and the market-bank gap as a percentage. 62 of the 100 currencies are bank-only — for example, AED is shown as bank-only on the live site.
- **Rates ticker:** a scrolling ticker at the top of the page shows rates for the currencies, with a button to pause it.
- **Top movers and most-used currencies:** the page highlights the five currencies with the largest daily rise and the currencies most commonly used in Myanmar, such as USD, THB, CNY, JPY, KRW, VND, SGD, MYR, EUR, GBP, and AUD.
- **Search:** find a currency by name, code, or country name.
- **Currency converter:** choose a currency and an amount, then calculate the kyat amount using the buy rate or the sell rate. A reverse button swaps the conversion direction.
- **Basic calculator:** add, subtract, multiply, divide, and work with percentages. It also works with the keyboard. Its result can be sent into the currency converter as the amount.
- **Rate chart:** a candlestick chart for the selected currency, with open, high, low, and close values, LIVE, 1D, 1W, and 1M ranges, and a line-chart view.
- **Global Live crypto:** 201 crypto listings from Binance spot prices, each showing its price in USDT, the 24-hour change, and the 24-hour high and low. The list can be searched and paged through. If Binance is unavailable, the CoinGecko fallback shows 200 listings priced in USD.
- **Foreign stocks Live:** 237 listings, including the S&P 500 index; the other listings are labeled NASDAQ / NYSE. 210 stocks show a company logo from `logos/`; the remaining listings show a letter monogram. Each listing shows its price in USD and the daily change in percent, and the list can be searched and paged through.

## How to use

1. Open the live demo at https://kyatscope.vercel.app — no account or sign-in is needed. (The demo is currently paused.)
2. Choose **Market** or **Bank** rates, or search for a currency by name, code, or country.
3. In the converter, pick a currency, enter an amount, and choose the buy rate or the sell rate to see the kyat amount.
4. Scroll down to the rate chart for the selected currency, and to the crypto and stocks sections.

## Data and scope

- The rates shown when the page loads come from an embedded snapshot in `js/data01.js`, dated 2026-10-30. The market values for USD, THB, CNY, JPY, KRW, VND, and EUR in that snapshot were checked against EgCurrency's visible buy/sell blocks on 2026-10-30 (see the comment at the top of `js/data01.js`). The app then tries to fetch newer market rates, and the page says so while it is fetching.
- Rates change over time. The site itself warns visitors to confirm the latest rate before exchanging money. The rates here are indicative only — KyatScope does not buy or sell currency, and it is not financial advice.
- There is no account, sign-in, or backend in this repository. Everything runs in the browser from the files in this repo.

## Data sources

As credited in the site footer and in the code:

- Currency market rates: EgCurrency (visible buy/sell blocks; see `js/data01.js` and `js/app04.js`)
- Crypto: Binance / CoinGecko
- Stocks: Yahoo Finance
- Stock logos: official company websites

## How to run it

There is no build step and nothing to install. The site is plain HTML, CSS, and JavaScript.

Option 1 — open it directly:

1. Download or clone this repository.
2. Open `index.html` in a browser.

Option 2 — serve it locally:

```sh
git clone https://github.com/aungzayyanaing/kyatscope.git
cd kyatscope
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser.

## Project structure

```text
index.html   The whole app: markup and styles (921 lines)
js/
  data01.js  Embedded exchange-rate snapshot (2026-10-30) and currency list
  hist01.js - hist06.js
             Historical data used by the rate chart
  app01.js - app04.js
             App logic: rates, converter, calculator, chart, crypto, and stocks
logos/       Company logos for the stocks section, named by ticker (for example, AAPL, MSFT)
LICENSE      MIT License
```

## License

MIT — see [LICENSE](LICENSE).
