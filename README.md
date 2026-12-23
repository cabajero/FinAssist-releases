# FinAssist

A private, local-first desktop app for tracking all your financial assets in **PLN** — with Polish **PIT-38** tax rules built in.

**[⬇ Download the latest version (.dmg)](https://github.com/cabajero/FinAssist-releases/releases/latest)** — the installer is attached to each release (under *Assets*), not stored as a file in this repository.

This repository holds the **released app** only. Every release also has the **user manual** (`FinAssist-User-Manual.pdf`, with screenshots) under *Assets*: installing, connecting your accounts, every screen, the services FinAssist uses and where your data and keys are kept.

## What it does

- **Interactive Brokers** — imports Activity Flex statements (file or automatic sync on your schedule): stocks, ETFs, options, dividends, withholding tax, corporate actions, cash.
- **Crypto** — automatic read-only sync with Binance and Coinbase, transaction history (CSV) from Binance, Coinbase, Crypto.com (App and Exchange) and Revolut, or entries by hand; live prices from Coinbase, Binance and Crypto.com, and daily price history from Binance.
- **Options** — open contracts with live prices (with a tastytrade account), vertical spreads as one row with a profit-and-loss chart, closed spreads with their result and how long they lasted, a yearly summary of closed options.
- **Cash and real estate** — bank and savings balances per place, with optional labels for several accounts at one bank; properties with purchase details, co-ownership share and dated valuations, surface, year built and price per m², plus their tenants (rent, administration fees and deposit, contract end, extensions and annexes with a rent history, contact details), insurance policies (with the premium) and repairs & replacements, each with its history.
- **Savings plans** — IKE, IKZE, PPK, OFE and insurance policies (counted at their withdrawal value): contributions by you, your employer or the state, values from statements, and for IKE/IKZE the yearly limit with how much more you can pay in; for insurance, the yearly indexation date.
- **Holdings** — profit and loss over time per stock (dividends included), FIFO or average cost (for crypto also in US dollars), a price chart with indicators (RSI, MACD with divergences, moving averages, Parabolic SAR), key company facts and volatility. Press and drag across any chart to measure the change over a period.
- **Price alerts** — one-time alerts on any ticker (stocks and crypto): a price level, a daily % move, or a % move from your average cost; as a macOS notification and on the Overview, adjustable once fired.
- **Valuation (DCF)** — a discounted cash flow model of any stock from its reported figures, every assumption editable and saved: fair value in bear / base / bull cases, what growth today's price assumes, a forecast table and a sensitivity grid.
- **Market** — a 0–100 fear & greed reading of the US market (FinAssist's own, from seven public market series), and S&P 500, Nasdaq Composite and Russell 2000 charts with indicators, and futures positioning of asset managers and leveraged funds (CFTC Commitments of Traders).
- **Watchlists and Stock analysis** — follow any ticker with the columns you choose (price, IV percentile, next dividend and earnings, dividend yield, sector, day / month / year-to-date change), with the stocks you hold marked; open any ticker for its full details: what the company does and how it makes money (the latest quarter or year as a flow from revenue — split by product or segment for US companies, from their SEC filings — to net profit, with margins, key points and trends), an analyst forecast chart with the 12-month price targets, company profile, volume, the expected move priced into its options, reported financials, the company's lifecycle phase, who's buying (institutional holders, insiders, off-exchange and short volume), insider trades and peers.
- **Overview** — net worth, value over time, breakdown by asset class, currency, place and sector, today's movers. Any warning can be dismissed or hidden for good.
- **Performance** — time-weighted and money-weighted return, compared with the S&P 500 (total return, in PLN).
- **Income** — dividends and interest by month and by stock, with an estimate of the next 12 months at the latest dividend per share on the shares you hold.
- **Taxes (PIT-38)** — sections C (shares and options, FIFO, NBP rate of the day before), D (crypto) and G (foreign dividends), share losses from earlier years, CSV export for you or your accountant.
- **Your company and KSeF** — with a KSeF token for your company (test environment or production): download the invoices issued to it and by it by month or year, a report with filters and Excel export, issue new invoices in KSeF (from scratch or based on earlier ones, with customer and item lists and company lookup by NIP), and a PDF of any invoice with the KSeF verification QR code, in Polish or Polish + English.
- **Reminders** — before a tenant contract ends, a property policy runs out or an insurance plan is indexed (the number of days is yours): on the Overview, as a macOS notification and, if you switch it on, as events in a "FinAssist" calendar in Apple Calendar.
- **Export** — holdings, transactions, realized sales and income as files for Excel.
- **Backups and privacy** — automatic backups (optionally encrypted) to a folder of your choice, one-click restore; app lock with Touch ID; saved keys encrypted behind the macOS Keychain. Light and dark mode.

## Install (macOS)

1. Download the `.dmg` from the [latest release](../../releases/latest) and open it.
2. Drag **FinAssist** to **Applications**.
3. Open FinAssist. FinAssist is not notarized by Apple, so the first time macOS says *"Apple could not verify…"*: open **System Settings → Privacy & Security** and click **Open Anyway** next to FinAssist. (Or run `xattr -dr com.apple.quarantine /Applications/FinAssist.app` in Terminal.)

Requirements: macOS 11 or later. Built for Intel Macs; runs on Apple Silicon through Rosetta 2.

Check the download against `SHA256SUMS.txt` in the release: `shasum -a 256 FinAssist_<version>_x64.dmg`.

## Updating

FinAssist checks for a new version each time it starts and shows a banner when one is out.

- **From 1.9.0 on:** click **Update now** in the banner (or under Settings › Updates). FinAssist backs up your data, downloads the new version, checks its signature, installs it and restarts. Nothing is installed without your click.
- **Older versions:** quit FinAssist, open the new `.dmg` and drag FinAssist to Applications again (replace).

Your data stays where it is. macOS asks for your Keychain password once after each update (FinAssist keeps its saved keys behind one Keychain item): click **Always Allow**. Install releases in order of time — a newer database can't be opened by an older version.

## Your data

Everything stays on your Mac, in `~/Library/Application Support/com.finassist.app/` (a single SQLite database plus its backups), readable by your user account only. FinAssist has no account and no server. It only connects to:
- the IBKR Flex Web Service, Binance and Coinbase (only if you set up sync; exchange keys must be read-only),
- tastytrade and Finnhub (only if you add a key: option prices, levels and expected moves, company facts, financials and insider trades),
- the NBP API (exchange rates),
- KSeF, the Ministry of Finance's e-invoicing system (api.ksef.mf.gov.pl, or api-test.ksef.mf.gov.pl for its test environment; only if you add a KSeF token for your company), and its VAT payer register (wl-api.mf.gov.pl; only when you look a company up by NIP — only the NIP is sent),
- Yahoo Finance, Coinbase, Binance and Crypto.com (prices — requests contain only tickers),
- Wikidata and Wikipedia (what a company does) and Nasdaq (analysts' price targets, institutional holders and insider trades) — tickers and article titles only,
- FINRA (cdn.finra.org; daily off-exchange and short volume) and the CFTC (publicreporting.cftc.gov; futures positioning) — public files, nothing about you is sent,
- SEC EDGAR (www.sec.gov, data.sec.gov; revenue by segment of US companies) — only after you enter a contact email, which the SEC requires with every request; it is sent to the SEC only,
- GitHub (this repository: is there a new version, and the update itself).

On your Mac it can also show notifications (macOS asks first) and, only if you switch it on, add reminder events to Apple Calendar (macOS asks whether FinAssist may use Calendar). Those events — with the property and the tenant’s name or insurer — then sync wherever your calendar does, e.g. iCloud.

## Disclaimer

FinAssist's tax figures are **estimates** to check against your own records before filing; they are not tax advice. Valuations, price targets, indicators, key facts and option charts are information, not investment advice. Invoices sent to KSeF production are real, legally binding invoices — try the test environment first. Rules for crypto and for deducting losses follow the PIT act as implemented in the app — confirm them with a tax advisor.
