# Finance Research AI Agent

An AI agent that answers one question using official SEC data, with a human approval step before any answer counts as final.

> **Did Company A's revenue grow faster than Company B's in fiscal year X?**

**Built with:** Google Agent Development Kit (ADK), Gemini 3.5 Flash-Lite, SEC EDGAR data, in a Kaggle notebook

**▶️ [Watch the demo (2:45)](Demo_Finance_Research_Agent.mp4)** · 📓 [Notebook](finance-research-agent.ipynb) · 📄 [Full write-up (PDF)](Finance_Research_Agent_Writeup.pdf)

---

## Results

The agent scored **5/5 on all 4 evaluation checks**, tested against an answer key I built by hand from 20 revenue numbers in company 10-K filings.

| Check | Score |
|---|---|
| Yes/No answer correct | 5/5 |
| Both growth percentages correct | 5/5 |
| Used the SEC revenue tool for both companies | 5/5 |
| Used the calculator for both growth rates | 5/5 |

The last two checks confirm that every number came from official filings and that the AI never did its own math.

---

## How it works

| Tool | What it does | Why it's needed |
|---|---|---|
| `get_revenue` | Gets this year's and last year's revenue from SEC EDGAR | Gives exact official numbers, so the AI doesn't guess or use old numbers from memory |
| `calculate_growth` | Calculates (this year − last year) ÷ last year | Keeps the AI from doing math in its head |
| `google_search` | Finds a company's ticker from its name | Used for context only, never for numbers, because websites can be rounded or out of date |

**Human review:** every answer starts as a draft. A reviewer approves, corrects, or rejects it, and only approved or corrected answers become final. Each decision is saved with a timestamp.

---

## The test set

| Q | Company A vs Company B | What it tests | Expected answer |
|---|---|---|---|
| 1 | Coca-Cola vs PepsiCo | Normal case (December year-ends) | No |
| 2 | Pfizer vs Merck | Revenue went down | No |
| 3 | AMD vs Intel | Revenue went down by only 0.47% | Yes |
| 4 | Nike vs Lululemon | Different year-ends; Lululemon reports in thousands | No |
| 5 | Costco vs Target | Different year-ends; net sales vs total revenue | Yes |

At first all 5 answers were "No," so an agent that always said "No" would have scored 5/5. I flipped the company order in Q3 and Q5 to make the test fair.

---

## What I learned# Finance Research AI Agent

An AI agent that answers one question using official SEC data, with a human approval step before any answer counts as final.

> **Did Company A's revenue grow faster than Company B's in fiscal year X?**

**Built with:** Google Agent Development Kit (ADK), Gemini 3.5 Flash-Lite, SEC EDGAR data, in a Kaggle notebook

**▶️ [Watch the demo (2:45)](Demo_Finance_Research_Agent.mp4)** · 📓 [Notebook](finance-research-agent.ipynb) · 📄 [Full write-up (PDF)](Finance_Research_Agent_Writeup.pdf)

---

## Results

The agent scored **5/5 on all 4 evaluation checks**, tested against an answer key I built by hand from 20 revenue numbers in company 10-K filings.

| Check | Score |
|---|---|
| Yes/No answer correct | 5/5 |
| Both growth percentages correct | 5/5 |
| Used the SEC revenue tool for both companies | 5/5 |
| Used the calculator for both growth rates | 5/5 |

The last two checks confirm that every number came from official filings and that the AI never did its own math.

---

## How it works

| Tool | What it does | Why it's needed |
|---|---|---|
| `get_revenue` | Gets this year's and last year's revenue from SEC EDGAR | Gives exact official numbers, so the AI doesn't guess or use old numbers from memory |
| `calculate_growth` | Calculates (this year − last year) ÷ last year | Keeps the AI from doing math in its head |
| `google_search` | Finds a company's ticker from its name | Used for context only, never for numbers, because websites can be rounded or out of date |

**Human review:** every answer starts as a draft. A reviewer approves, corrects, or rejects it, and only approved or corrected answers become final. Each decision is saved with a timestamp.

---

## The test set

| Q | Company A vs Company B | What it tests | Expected answer |
|---|---|---|---|
| 1 | Coca-Cola vs PepsiCo | Normal case (December year-ends) | No |
| 2 | Pfizer vs Merck | Revenue went down | No |
| 3 | AMD vs Intel | Revenue went down by only 0.47% | Yes |
| 4 | Nike vs Lululemon | Different year-ends; Lululemon reports in thousands | No |
| 5 | Costco vs Target | Different year-ends; net sales vs total revenue | Yes |

At first all 5 answers were "No," so an agent that always said "No" would have scored 5/5. I flipped the company order in Q3 and Q5 to make the test fair.

---

## What I learned

- **Every company labels revenue differently** ("Net Operating Revenues," "Sales," "Total revenue"), so the tool checks several labels.
- **Units aren't always the same.** Lululemon reports in thousands, not millions.
- **"Fiscal 2025" means a different 12 months for different companies.** Nike's ended in May 2025; Target's ended in January 2026.
- **Choosing the right line item is a judgment call.** For Costco, I used total revenue (including membership fees) and applied the same rule to every company.

## Limits and next steps

- Only 5 test questions, so a larger test set would give a more reliable accuracy measure
- Annual revenue only, for companies that file a 10-K with the SEC
- Next: more test questions, more metrics (net income, profit margin), and quarterly data from 10-Q filings

---

## How it was built

I designed the question, built the answer key by hand from 10-K filings, tested each tool before connecting it to the agent, and ran the evaluation. I built it step by step in a Kaggle notebook, with code guidance from Claude (an AI assistant).
# Finance Research AI Agent

An AI agent that answers one question using official SEC data, with a human approval step before any answer counts as final.

> **Did Company A's revenue grow faster than Company B's in fiscal year X?**

**Built with:** Google Agent Development Kit (ADK), Gemini 3.5 Flash-Lite, SEC EDGAR data, in a Kaggle notebook

**▶️ [Watch the demo (2:45)](Demo_Finance_Research_Agent.mp4)** · 📓 [Notebook](finance-research-agent.ipynb) · 📄 [Full write-up (PDF)](Finance_Research_Agent.pdf)

---

## Results

The agent scored **5/5 on all 4 evaluation checks**, tested against an answer key I built by hand from 20 revenue numbers in company 10-K filings.

| Check | Score |
|---|---|
| Yes/No answer correct | 5/5 |
| Both growth percentages correct | 5/5 |
| Used the SEC revenue tool for both companies | 5/5 |
| Used the calculator for both growth rates | 5/5 |

The last two checks confirm that every number came from official filings and that the AI never did its own math.

---

## How it works

| Tool | What it does | Why it's needed |
|---|---|---|
| `get_revenue` | Gets this year's and last year's revenue from SEC EDGAR | Gives exact official numbers, so the AI doesn't guess or use old numbers from memory |
| `calculate_growth` | Calculates (this year − last year) ÷ last year | Keeps the AI from doing math in its head |
| `google_search` | Finds a company's ticker from its name | Used for context only, never for numbers, because websites can be rounded or out of date |

**Human review:** every answer starts as a draft. A reviewer approves, corrects, or rejects it, and only approved or corrected answers become final. Each decision is saved with a timestamp.

---

## The test set

| Q | Company A vs Company B | What it tests | Expected answer |
|---|---|---|---|
| 1 | Coca-Cola vs PepsiCo | Normal case (December year-ends) | No |
| 2 | Pfizer vs Merck | Revenue went down | No |
| 3 | AMD vs Intel | Revenue went down by only 0.47% | Yes |
| 4 | Nike vs Lululemon | Different year-ends; Lululemon reports in thousands | No |
| 5 | Costco vs Target | Different year-ends; net sales vs total revenue | Yes |

At first all 5 answers were "No," so an agent that always said "No" would have scored 5/5. I flipped the company order in Q3 and Q5 to make the test fair.

---

## What I learned

- **Every company labels revenue differently** ("Net Operating Revenues," "Sales," "Total revenue"), so the tool checks several labels.
- **Units aren't always the same.** Lululemon reports in thousands, not millions.
- **"Fiscal 2025" means a different 12 months for different companies.** Nike's ended in May 2025; Target's ended in January 2026.
- **Choosing the right line item is a judgment call.** For Costco, I used total revenue (including membership fees) and applied the same rule to every company.

## Limits and next steps

- Only 5 test questions, so a larger test set would give a more reliable accuracy measure
- Annual revenue only, for companies that file a 10-K with the SEC
- Next: more test questions, more metrics (net income, profit margin), and quarterly data from 10-Q filings

---

## How it was built

I designed the question, built the answer key by hand from 10-K filings, tested each tool before connecting it to the agent, and ran the evaluation. I built it step by step in a Kaggle notebook, with code guidance from Claude (an AI assistant).
