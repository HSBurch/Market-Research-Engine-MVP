# Market Research Engine — MVP

Bull / bear / institutional research summaries generated from real SEC 13F
filing data. No scraping, no copyrighted content, no API keys besides your
own Anthropic key.

## What this does

1. Looks up a fund/manager on SEC EDGAR (by ticker, name, or CIK).
2. Pulls their latest two 13F-HR filings (this quarter + last quarter).
3. Computes what changed: new positions, closed positions, share/value deltas.
4. Runs that data through four Claude calls — bull, bear, institutional
   positioning, and a synthesis that reconciles the three.
5. Writes a markdown report with every number traceable back to the
   source filing.

## Setup

```bash
pip install -r requirements.txt --break-system-packages   # or use a venv
cp .env.example .env
# edit .env: add your real email (SEC requires it) and your Anthropic API key
```

## Usage

```bash
python3 main.py "Berkshire Hathaway"
python3 main.py AAPL
python3 main.py 0001067983              # raw CIK also works
python3 main.py "Renaissance Technologies" --no-compare   # skip quarter diff
```

Reports are saved to `reports/<fund>_<timestamp>.md`.

## Why it's built this way

**Why EDGAR only, no MarketWatch/news sources yet:** SEC 13F and the
underlying filing infrastructure are genuinely free and public — no
licensing question. News articles are copyrighted; scraping them into a
commercial product is a real legal exposure that's separate from "the SEC
data is public." Keep the MVP on the data you can use cleanly, add
licensed sources later if you still want them.

**Why four plain API calls instead of a swarm framework:** orchestration
tooling (Ruflo, or anything else) is worth adding once you know the bull/
bear/institutional prompts actually produce analysis worth orchestrating.
Adding a framework before that just adds a second thing that can break.

**Why no self-learning yet:** tools like SONA learn fast when there's a
quick, clean success signal (tests pass/fail). A sector call doesn't
resolve for months, so "learn which agent combo calls markets best" needs
a long history of resolved calls before it has anything real to learn
from. That's a Month 6+ feature, not a Day 1 one.

**Why no database, accounts, or payment yet:** none of that is needed to
find out whether the bull/bear/institutional analysis is actually useful.
Validate that first.

## Known limitations (also stated in every generated report)

- 13F filings are filed up to 45 days after quarter-end — positions may
  have already changed by the time you're reading this.
- 13F excludes short positions, cash, non-US securities, and most
  derivatives. It's a partial view of any fund's actual book.
- Some 13F filers report under a different CIK than their public ticker,
  or file as part of a larger filer group. If `resolve_cik` can't find a
  fund, search "[fund name] 13F EDGAR" to find their filer CIK manually
  and pass it directly.
- The EDGAR full-text company search only returns filers who have filed a
  13F-HR before, by design — it's the right tool for this use case but
  won't find arbitrary public companies.

## Where this goes next (not built yet, on purpose)

- **Congressional trading data**: House/Senate clerk disclosure sites are
  the next clean public source. Same shape as `edgar_client.py` — a new
  `congress_client.py` that fetches and parses disclosures, plus a new
  agent prompt that reads both 13F and congressional data together.
- **Earnings transcripts**: pull from 8-K exhibits on EDGAR rather than a
  scraped transcript site, for the same licensing reason MarketWatch was
  dropped.
- **Web UI**: once the CLI output is something you'd actually want to
  read regularly, wrap it in a small Flask/FastAPI app. Don't build the
  UI before you trust the underlying analysis.
- **Self-learning topology (SONA/Ruflo or custom)**: once you have a few
  months of generated reports and can check which agent combos' calls
  actually held up, that history becomes the training signal.

## A note on legal positioning

This generates research summaries from public filings, framed as "the
data shows" rather than recommendations — that's the right instinct. But
once you add personalized alerts, portfolio-tracking, or anything tuned
to an individual user's specific holdings, you're closer to
investment-adviser territory under the Advisers Act. Worth a real
securities lawyer's input before a paid tier goes live, not after. This
README is not legal advice.
