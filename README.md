# Day Trader research toolkit for Codex

Eleven project-local Codex skills for market research, historical replay, risk checks, and simulated orders. The Python utilities use the standard library and run from the checkout root. Paper trading is a local simulation with manually supplied fills. The toolkit has no brokerage integration or credential setup.

## Install on Windows in VS Code

1. Install [Git for Windows](https://git-scm.com/download/win), [Python 3.13](https://www.python.org/downloads/windows/), and the [OpenAI Codex extension](https://developers.openai.com/codex/ide). Sign in to Codex in VS Code.
2. In PowerShell, clone and enter the Codex branch.

   ```powershell
   git clone --branch codex/trading-research-toolkit https://github.com/sambadrupakheti-byte/day-trader-skill.git
   Set-Location day-trader-skill
   code .
   ```

   You can also open the checkout with **File > Open Folder**. If you use the Codex CLI, start it from the same checkout root. Codex discovers the eleven manifests at `.agents/skills/<skill>/SKILL.md`. Start a new Codex conversation in that folder and use a skill by name, for example `$trader-news`.

3. In the integrated PowerShell terminal, create your local workspace and run the tests.

   ```powershell
   New-Item -ItemType Directory -Force trader | Out-Null
   Copy-Item trader-budget/config.example.json trader/config.json
   py -3 -X utf8 -m unittest discover -s tests -v
   py -3 trader-alerts/alerts.py clock
   ```

   On macOS or Linux, use `mkdir -p trader`, `cp trader-budget/config.example.json trader/config.json`, and `python3` in place of `py -3`. If a terminal has an activated Python environment, `python` works on any OS. Poppler's `pdftotext` is optional for automatic House disclosure PDF extraction. SEC requests use a name-and-email User-Agent set in `trader/config.json` or `SEC_USER_AGENT`.

## Skills

| Skill | Use |
|---|---|
| `$trader-scanner` | Build a symbol universe and scan daily or opening-range setups. |
| `$trader-news` | Review headlines, SEC filings, and intraday moves. |
| `$trader-entry` | Check an opening-range or price-level entry against closed bars. |
| `$trader-exit` | Plan stops, targets, and a closing time. |
| `$trader-timemachine` | Replay a plan with historical bars. |
| `$trader-risk` | Check risk limits and record a verdict for each proposal. |
| `$trader-budget` | Size orders and write proposals. |
| `$trader-broker` | Approve paper tickets and record simulated fills against a local portfolio. |
| `$trader-alerts` | Track levels and market clock alerts using available quotes. |
| `$trader-analyst` | Research company fundamentals and filings from SEC EDGAR. |
| `$trader-pelosi` | Research public congressional trade disclosures. |

## Try a paper trade without network access

Run these from the checkout root after copying the example configuration. Use a fresh `trader/` workspace for this historical example, or use separate config, portfolio and state paths to keep existing research intact.

```powershell
Copy-Item tests/fixtures/trader-risk/orders-tsla.json trader/orders.json
py -3 trader-risk/check.py --now "2026-10-19 10:15"
py -3 trader-broker/ticket.py show --now "2026-10-19 10:15"
py -3 trader-broker/ticket.py approve --index 1 --reply "yes" --now "2026-10-19 10:15"
py -3 trader-broker/ticket.py result --index 1 --status placed --filled-qty 8 --filled-price 364.20 --now "2026-10-19 10:16"
py -3 trader-broker/ticket.py log --now "2026-10-19 10:16"
```

The example records a historical scenario, including a manually chosen fill price. The approval depends on a same-day risk PASS for the order fingerprint. The simulator rejects live-mode configuration. It also rejects fills beyond an order's approved quantity or notional and fills that violate its limit. It keeps the decision log in `trader/state/broker.json` and balances and lots in `trader/portfolio.json`. Bracket exits, slippage, partial fills, and liquidity depend on the scenario you supply. Run ledger commands serially and use separate workspaces for separate simulations.

## Security and data reliability audit

- **Execution and local files.** Removed brokerage setup and connector calls from the workflow. The local ledger rejects non-finite fill values and prevents a simulated buy from spending more than available cash. JSON files are replaced atomically per file. Portfolio and ledger updates span separate files, so an interrupted write may require checking both before a retry.
- **Untrusted disclosures.** House document IDs are numeric before being used as filenames. Disclosure downloads and ZIP index expansion are bounded. PDF extraction runs an optional local Poppler executable with a timeout. Keep Poppler patched and treat extracted text and URLs as research data.
- **Market quotes.** Yahoo Finance and Stooq are best-effort sources. Endpoints can throttle, change format, lag, or return partial data. Read the reported quote timestamp and source, and use the existing `--offline` fixtures where available for reproducible analysis. Do not infer a fill from an alert or a missing quote.
- **Regulatory and reference data.** SEC EDGAR requires an identifying User-Agent. The news skill reports when SEC filings are skipped. SEC responses have bounded reads and gzip expansion. House disclosures can be delayed or corrected. Scanner symbol lists can change, and the exchange holiday calendar only covers the years listed by the clock tool.
- **Verification scope.** The unit suite uses checked-in fixtures and covers offline behavior. It does not establish live provider availability, quote latency, or execution quality.

Research and simulation are educational and are not financial advice.
