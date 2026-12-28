# Multi-Marketplace Listing Intelligence Platform

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?logo=selenium&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-4%20providers-7C3AED)
![Checks](https://img.shields.io/badge/release%20checks-193-16A34A)

A web application that tracks **price, stock, rank, content quality and delivery promise** for
products across **Amazon, Flipkart, Myntra and Blinkit**, on a schedule, and delivers the result as a
spreadsheet to the people who need to act on it.

Used daily by 20 internal users. Built and operated end to end: extraction, scheduling, the web app,
the LLM layer, deployment and incident response.

> **About the screenshots.** This repository is a design write-up, not the source. The screens below
> are the real interface with **invented product identifiers** (`B0DEMO…`) and placeholder
> recipients. No client name, no employer data, no real listing data and no credentials appear
> anywhere in this repository, and no application source is published.

---

## The problem

An account manager looking after a brand on four marketplaces needs to know, every morning: did a
price change overnight, did anything go out of stock, did we lose the buy box, did rank move, is the
A+ content still live, and what is the delivery promise in the pincodes that matter.

Answering that by hand means opening hundreds of product pages. Answering it for dozens of brands is
not possible by hand at all. And several of the fields that matter most — seller name, total offers,
fastest delivery, frequently-returned flags — **are only visible to a logged-in session**, which rules
out naive scraping.

## What it does

- **Extracts up to ~30 fields per product** across four marketplaces, with the field set chosen per
  run rather than fixed.
- **Separates public fields from login-required fields.** Fields needing an authenticated session are
  marked in the interface and routed through a managed account pool, so the user knows the cost of
  what they are asking for before they ask.
- **Costs every run before it starts.** `fields × products = credits`, shown in the review panel, so
  an expensive run is a deliberate choice rather than a surprise.
- **Resolves delivery by pincode** — delivery date, SLA and fastest-delivery fields are location
  dependent, so the run carries a pincode.
- **Runs once or on a recurring schedule** with timezone and end date, output delivered as XLSX to
  Drive and email.
- **Answers questions in natural language** over the collected data through an LLM layer spanning four
  providers, so a non-technical user can ask rather than filter.

---

## Architecture

```mermaid
flowchart TB
    UI["Web app<br/>FastAPI + Jinja2"] --> SCHED["Scheduler<br/>one-time / recurring"]
    SCHED --> Q["Job queue<br/>resumable state"]
    Q --> ROUTE{"Field type?"}
    ROUTE -->|public| PUB["Stateless fetchers<br/>requests / BeautifulSoup"]
    ROUTE -->|login required| SESS["Session pool<br/>managed cookies"]
    PUB --> PROXY["Residential proxy rotation<br/>backoff + retry"]
    SESS --> PROXY
    PROXY --> MKT["Amazon · Flipkart<br/>Myntra · Blinkit"]
    MKT --> NORM["Normaliser<br/>per-marketplace schema"]
    NORM --> STORE[("Result store")]
    STORE --> XLSX["XLSX report<br/>Drive + email"]
    STORE --> LLM["LLM layer<br/>OpenAI · Claude · Gemini · DeepSeek"]
    LLM --> ASK["Ask in plain English"]
```

### The 9 hours to 18 minutes fix

A 1,083-product job took **nine hours**. The obvious diagnosis was "scraping is slow, add workers",
which would have multiplied the proxy bill and the block rate without fixing anything.

Profiling showed the time was not in the network at all. The job was re-establishing per-product what
should have been established per-run, and the normalisation step was doing work proportional to the
whole result set on every single product rather than once at the end — so the cost grew with the
square of the job size, which is exactly why small jobs felt fine and large ones did not.

Hoisting the per-run setup out of the loop and making normalisation a single pass took the same job to
**18 minutes** — a 30× improvement with no extra concurrency, no extra proxies and no extra cost.

**The lesson worth keeping:** "it is slow, parallelise it" is the expensive answer. Measure first; a
quadratic inner loop does not care how many workers you add.

---

## The interface

### Workspace
Four marketplaces, each with health, multi-pincode and review tooling, plus a natural-language query
tool, scheduler and activity log.

![Workspace](docs/workspace.png)

### Run configuration
Three panels: what to extract, which fields, and what it will cost. Login-required fields are flagged
explicitly. The run is costed before it is launched.

![ASIN health wizard](docs/asin-health-wizard.png)

---

## Engineering decisions

| Decision | Why |
|---|---|
| **Field selection per run, not a fixed schema** | Most runs need six fields. Charging every run for thirty would make the daily check unaffordable and the tool unused. |
| **Explicit login-field marking** | Authenticated extraction is slower, riskier and rate-limited. Surfacing that in the UI makes the trade-off the user's, not a hidden cost. |
| **Credit cost shown before running** | Turns an opaque background job into a decision with a visible price. |
| **Resumable job state** | A four-hour job that fails at 90% and restarts from zero is a job nobody runs twice. |
| **Per-marketplace normalisers** | Four marketplaces disagree about what a price, a rank and a seller even are. One schema with four adapters beats four codebases. |
| **Four LLM providers behind one interface** | Provider outages, pricing changes and model deprecations are routine. None of them should be an outage of this tool. |
| **193 automated release checks** | The failure mode of a scraper is silent and wrong, not loud and broken. Checks assert on shape and plausibility, not just HTTP 200. |

## Stack

**Python** · **FastAPI** · **Jinja2** · **Playwright** · **Selenium** · **BeautifulSoup** ·
**curl_cffi** · **residential proxy rotation** · **scheduling** · **openpyxl / XLSX** ·
**Google Drive API** · **OpenAI / Anthropic Claude / Gemini / DeepSeek** · **nginx** · **Linux**

**In production:** 20 internal users · 4 marketplaces · ~30 extractable fields · 193 release checks ·
a 1,083-product job reduced from 9 hours to 18 minutes.

## More of the interface

**Traffic analytics**

![admin_marketing__traffic](docs/admin_marketing__traffic.png)

**Natural-language queries**

![ai_home](docs/ai_home.png)

**Documentation**

![docs](docs/docs.png)

**Features**

![features](docs/features.png)

**Guide**

![guide](docs/guide.png)

**Marketing**

![marketing](docs/marketing.png)

**Marketplaces**

![marketplace](docs/marketplace.png)

**Tool reference**

![tools_reference](docs/tools_reference.png)

**Use cases**

![usecase](docs/usecase.png)

---

*Design write-up only. No source code, credentials, employer data or client data are published here.
All product identifiers shown are invented.*
