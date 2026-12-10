# Hi, I build automation tools that remove repetitive office work

I publish **79 zero-dependency Python tools** for office data automation, e-commerce operations, AI customer service, and content production — **6,595 automated tests** in total, all MIT-licensed, all runnable with nothing but Python 3.11+.

专注办公数据自动化与 AI 业务工具的开源开发者。

## How these tools are built

- **Zero dependencies** — Python 3.11+ standard library only. Clone and run; nothing to install, nothing to break.
- **Tested before published** — every repository ships with a test suite (unit tests plus randomized checks against independent brute-force references). Test counts below are the real, re-run numbers.
- **Honest examples** — README outputs are captured from actual runs and re-verified verbatim, not hand-written.
- **Built for real workflows** — each tool targets a job someone actually pays to get done: reconciling invoices, cleaning CSV exports, answering support tickets, processing orders.

## God-tier line

17 repositories meet the god-tier standard: complete feature loops with error paths, 80+ tests per new repo and 120+ per flagship v2 (including randomized checks against brute-force references), reproducible local benchmarks printed in each README, plus llms.txt and CI. Highlights: [invoice-automation-kit](https://github.com/shaodi2026/invoice-automation-kit) v2.0.1 (173 tests; 10,000 invoices in 5.075s locally), [excel-workbook-automation](https://github.com/shaodi2026/excel-workbook-automation) (210 tests; real .xlsx in pure stdlib), [wechat-muse-bridge](https://github.com/shaodi2026/wechat-muse-bridge) (626 tests; official ClawBot/iLink WeChat bridge), [ai-support-agent-kit](https://github.com/shaodi2026/ai-support-agent-kit) v2 (195 tests), [data-quality-checker](https://github.com/shaodi2026/data-quality-checker) v2 (163 tests; 50,000 rows in 0.228s locally), [spreadsheet-automation-pro](https://github.com/shaodi2026/spreadsheet-automation-pro) v2 (149 tests; 10,000-cell formula chain in 174ms locally). Benchmarks are local measurements — every repo ships benchmarks/bench.py so you can re-run them.

## Office & Data Automation

| Tool | What it does | Tests |
|---|---|---|
| [invoice-automation-kit](https://github.com/shaodi2026/invoice-automation-kit) | Batch-parses invoice texts (Chinese & English) into validated expense data. v2.0.1 god-tier: 10-currency rate table, SHA-256 exact/near-duplicate fingerprints, ledger reconciliation with row locations, Excel-safe CSV (BOM + formula-injection guard), docs site and a head-to-head benchmark vs invoice2data. Benchmark (local): 10,000 invoices full pipeline in 5.075s. | 173 |
| [spreadsheet-automation-pro](https://github.com/shaodi2026/spreadsheet-automation-pro) | Recurring spreadsheet chores as a repeatable pipeline: merge, clean, validate, pivot, schedule. v2 god-tier: formula dependency graph with cycle-path reports and error propagation, 4-way multi-table joins with blowup guard, incremental recalculation verified against full recompute. Benchmark (local): 10,000-cell formula chain in 174ms. | 149 |
| [data-quality-checker](https://github.com/shaodi2026/data-quality-checker) | Checks tabular data across completeness, uniqueness, consistency, and validity; returns a 0-100 quality score, located issues, and executable fix suggestions. v2 god-tier: rule DSL with line-numbered parse errors, SHA-256 incremental checks with JSON snapshots, quality trend reports; benchmarked head-to-head vs Great Expectations, Miller and cleanlab. Benchmark (local): 50,000 rows in 0.228s. | 163 |
| [file-organizer-automation](https://github.com/shaodi2026/file-organizer-automation) | File organization automation: recursive scan, rule-based classification, template batch renaming, SHA-256 duplicate detection, year/month archiving, JSON journal with one-click rollback, dry-run by default. | 53 |
| [payroll-calculator-lite](https://github.com/shaodi2026/payroll-calculator-lite) | Payroll calculator: salary components with overtime at 150%/200%/300%, China monthly individual-income-tax estimation, configurable social-insurance and housing-fund rates with base floors/caps, text and Markdown payslips, monthly department summaries. Estimation tool, not tax filing. | 43 |
| [task-priority-manager](https://github.com/shaodi2026/task-priority-manager) | Task priority manager: Eisenhower quadrant classification, deadline urgency scoring, dependency ordering with cycle detection, daily plan generation with deferral and blocker reports, completion and overdue statistics. | 42 |
| [expense-approval-kit](https://github.com/shaodi2026/expense-approval-kit) | Expense approval workflow: multi-level approval chains, budget pre-reservation, and overspend alerts. | 41 |
| [backup-automation-tool](https://github.com/shaodi2026/backup-automation-tool) | Backup automation: incremental backups, retention policies, and restore drills so restores are verified before you need them. | 38 |
| [data-sync-tool](https://github.com/shaodi2026/data-sync-tool) | Incremental CSV/JSON data sync: primary-key diff with content hashing, configurable conflict policies, reconciliation reports, checkpoint resume for large batches. | 44 |
| [pdf-form-filler](https://github.com/shaodi2026/pdf-form-filler) | Batch PDF form filling: define fields and validation rules once, feed CSV/JSON rows, get one printable PDF per row plus a per-row success/failure report. Pure-stdlib PDF 1.4 writer. | 64 |
| [report-scheduler](https://github.com/shaodi2026/report-scheduler) | Scheduled reporting: group-by aggregation of CSV/JSON data into Markdown/CSV reports with daily/weekly/monthly schedules, automatic retries, and run-history summaries. | 58 |
| [meeting-action-tracker](https://github.com/shaodi2026/meeting-action-tracker) | Meeting action tracker: tolerant minutes parsing with missing-field reports, owner/deadline extraction with relative-date conversion, 3-level overdue escalation with audit trail, weekly reports by person and project. Benchmark (local): 500 minutes parsed in 0.434s. | 133 |
| [onboarding-automation-pro](https://github.com/shaodi2026/onboarding-automation-pro) | Onboarding automation: dependency-ordered onboarding plans (topological scheduling, cycle paths, work calendars), document checklist verification, JSON/Markdown progress dashboards. Benchmark (local): 1,000 hires / 21,800 tasks in 0.942s. | 127 |
| [excel-workbook-automation](https://github.com/shaodi2026/excel-workbook-automation) | Real .xlsx read/write with nothing but the Python standard library (zip + XML): shared strings, styled headers, freeze panes, CSV conversion, merge/dedupe, split by column, 5-aggregate pivots, template fill, validation reports, folder batches. Benchmark (local): 20,000-row write 1.313s, 50,000-row pivot 0.100s. | 210 |
| [pdf-table-extractor](https://github.com/shaodi2026/pdf-table-extractor) | Zero-dependency PDF table extraction: tolerant stream reader (FlateDecode/ASCIIHex/ASCII85, encrypted files rejected explicitly), positioned text fragments, row/column clustering, Decimal parsing (currency, percents, Chinese units), CSV/JSON/Markdown export with quality reports. Benchmark (local): 200 pages / 2,000 rows in 0.886s. | 182 |
| [sales-report-automation](https://github.com/shaodi2026/sales-report-automation) | Turns raw order CSV exports into clean, auditable sales reports. v2 god-tier: multi-period growth (QoQ/rolling/CAGR), funnel conversion, cohort retention, z-score + IQR anomaly detection, trend forecasting with backtest MAPE 0.0317, Excel-safe CSV. Benchmark (local): 20,000 orders in 0.698s. | 191 |

## AI Customer Service & Sales

| Tool | What it does | Tests |
|---|---|---|
| [ai-support-agent-kit](https://github.com/shaodi2026/ai-support-agent-kit) | Local-first AI support agent: evidence-grounded reply drafts with citations, ticket triage, analytics. v2 god-tier: multi-turn slot memory with TTL/LRU, confidence thresholds with an SLA human-handoff queue, incremental knowledge-base indexing verified against full rebuild; benchmarked vs ChatterBot. Benchmark (local): 5,000-document index in 1.1-1.9s, 100-doc incremental update in ~0.02s. | 195 |
| [review-reply-assistant](https://github.com/shaodi2026/review-reply-assistant) | Classifies e-commerce and local-business reviews by sentiment and topic, drafts editable replies, escalates negative/high-risk reviews, and produces batch review reports. | 80 |
| [email-automation-kit](https://github.com/shaodi2026/email-automation-kit) | Bulk-email workflow rehearsal: mail merge, recipient cleaning, rate-limited simulated send queue, open/click analytics, bounce suppression. Never sends real email. | 57 |
| [quote-generator-pro](https://github.com/shaodi2026/quote-generator-pro) | Sales quoting: product catalog, tiered and threshold discounts, tax-inclusive/exclusive modes with Decimal precision, version comparison, follow-up reminders. | 45 |
| [appointment-booking-kit](https://github.com/shaodi2026/appointment-booking-kit) | Appointment booking toolkit: service catalog with durations, prices and buffers, open-slot generation around working hours and breaks, per-resource conflict detection, cancellation and rescheduling rules with no-show flags, utilization and cancellation statistics. | 62 |
| [crm-lite](https://github.com/shaodi2026/crm-lite) | Lightweight CRM for small sales teams: customer records with tags, follow-up reminders, and sales-funnel statistics. | 39 |
| [email-triage-automation](https://github.com/shaodi2026/email-triage-automation) | Email triage automation: weighted rule classification with confidence and hit details, SLA overdue/near-due lists, safe archive plans (plan only — nothing is deleted), Markdown daily reports. Benchmark (local): 20,000 messages in 1.462s. | 135 |

## AI Content Production

| Tool | What it does | Tests |
|---|---|---|
| [prompt-optimizer](https://github.com/shaodi2026/prompt-optimizer) | Toolkit for the mechanical parts of prompt engineering: strict templates, deterministic few-shot selection, and scoring. | 124 |
| [social-post-scheduler](https://github.com/shaodi2026/social-post-scheduler) | Multi-platform social post queue planning with scheduling-conflict detection. | 63 |
| [social-media-analytics-lite](https://github.com/shaodi2026/social-media-analytics-lite) | Social media analytics: engagement rates, content ranking, best posting time, and weekly Markdown reports from CSV/JSON post exports. | 44 |
| [content-calendar-planner](https://github.com/shaodi2026/content-calendar-planner) | Creator content calendar: topic library, per-platform publishing slots, holiday awareness, gap analysis, weekly/monthly exports. | 51 |
| [short-video-caption-kit](https://github.com/shaodi2026/short-video-caption-kit) | Subtitle QA and repair for short video: SRT/VTT/ASS parsing and export, reading-speed checks for Douyin/TikTok/YouTube, timing repair, frame-rate conversion, bilingual overlap alignment, transcript cutting. Benchmark (local): 20,000 cues parsed, checked and repaired in 1.078s. | 174 |
| [xiaohongshu-content-kit](https://github.com/shaodi2026/xiaohongshu-content-kit) | Offline, local-only text toolkit for Xiaohongshu-style notes — no scraping, no login, no network calls: title scoring, 82 sensitive-word checks with fixes, six note-structure templates, hashtag generation, readability analysis, A/B title variants, 7-day posting plans. Benchmark (local): 10,000 notes in 1.719s. | 183 |

## AI Automation & Agents

| Tool | What it does | Tests |
|---|---|---|
| [agent-framework-pro](https://github.com/shaodi2026/agent-framework-pro) | Deterministic multi-agent framework. | 108 |
| [mcp-agent-runtime](https://github.com/shaodi2026/mcp-agent-runtime) | Embeddable MCP-style agent runtime. | 50 |
| [agent-eval-kit](https://github.com/shaodi2026/agent-eval-kit) | Deterministic evaluation toolkit for LLM agents. | 43 |
| [llm-cost-router](https://github.com/shaodi2026/llm-cost-router) | Routes each LLM request to the cheapest model that can do the job, given task complexity and a per-request budget cap. | 44 |
| [wechat-muse-bridge](https://github.com/shaodi2026/wechat-muse-bridge) | WeChat bridge for Muse and AI assistants via Tencent's official ClawBot/iLink protocol: QR login, office automation (CSV cleaning, invoice reconciliation, meeting actions), media repair, reply policies, call analysis, encrypted vault. Core bridge MIT-free; Pro tiers (personal/business/enterprise) via Gumroad. | 626 |
| [vector-search-lite](https://github.com/shaodi2026/vector-search-lite) | Vector search library. v2 god-tier: HNSW and IVF indexes, int8 scalar quantization, JSON persistence round-trips, tombstone deletes with compaction, metadata filters — every index checked against brute-force references. Benchmark (local): HNSW recall@10 = 1.0000 at n=1000, dim=32. | 129 |

## E-commerce & Marketing

| Tool | What it does | Tests |
|---|---|---|
| [order-management-kit](https://github.com/shaodi2026/order-management-kit) | E-commerce order management: CSV/JSON order import, status state machine with audit log, warehouse-by-carrier picking lists, 7 anomaly rules, sales statistics. | 52 |
| [price-monitor-toolkit](https://github.com/shaodi2026/price-monitor-toolkit) | E-commerce price monitoring: clean messy price CSVs, build price history, detect price changes and anomalies. | 44 |
| [inventory-tracker-lite](https://github.com/shaodi2026/inventory-tracker-lite) | Inventory tracker with stock ledger and reorder reports. v2 god-tier: reorder point and EOQ with safety stock, ABC classification, aging buckets and dead-stock flags, multi-warehouse transfers with conservation checks, SES demand forecasting. Benchmark (local): 200 SKUs / 10,000 stock moves in 1.084s. | 185 |
| [shipping-rate-calculator](https://github.com/shaodi2026/shipping-rate-calculator) | Shipping rate calculator: billable weight from actual versus volumetric weight, destination zone rate tables, first-weight plus additional-weight pricing, multi-parcel merge optimization, multi-carrier comparison reports. | 38 |
| [price-intelligence-kit](https://github.com/shaodi2026/price-intelligence-kit) | Price intelligence kit: multi-source price normalization (Chinese/English field aliases, Decimal money), three anomaly detectors, competitor gap reports with repricing suggestions, trend statistics. Benchmark (local): 100,000 rows in 7.123s. | 122 |

## Trading Tools

| Tool | What it does | Tests |
|---|---|---|
| [orderbook-engine](https://github.com/shaodi2026/orderbook-engine) | Limit order book matching engine in pure Python. | 34 |
| [solana-token-risk-mcp](https://github.com/shaodi2026/solana-token-risk-mcp) | MCP server scoring Solana-ecosystem token risk 0-100 with every subscore explained. | 25 |
| [grid-dca-backtest](https://github.com/shaodi2026/grid-dca-backtest) | Minimal backtester comparing grid trading, DCA, and buy-and-hold on the same candle series with per-side fees. | 24 |

## Systems & Engineering Foundations

| Tool | What it does | Tests |
|---|---|---|
| [wasm-interpreter](https://github.com/shaodi2026/wasm-interpreter) | WebAssembly interpreter subset: LEB128 codec, binary module parser, stack-machine execution. | 146 |
| [sqlite-lite](https://github.com/shaodi2026/sqlite-lite) | SQL engine subset: hand-written lexer, recursive-descent parser, typed AST, and tree-walking executor. | 106 |
| [search-engine](https://github.com/shaodi2026/search-engine) | In-memory full-text search engine. | 82 |
| [mini-git](https://github.com/shaodi2026/mini-git) | A small implementation of Git's core in pure Python. | 92 |
| [raft-lite](https://github.com/shaodi2026/raft-lite) | Deterministic Raft consensus simulation. v2 god-tier: pre-vote, membership change, ReadIndex linearizable reads, exactly-once sessions, invariant checker, fault scenarios (60/60 seeds converge). | 137 |
| [log-analyzer-pro](https://github.com/shaodi2026/log-analyzer-pro) | Log analyzer: multi-format log parsing, error clustering, and spike detection for spotting incidents early. | 48 |

Full catalog with all 79 tools, grouped by category: **[https://shaodi2026.github.io/dishaodev-notes/tools.html](https://shaodi2026.github.io/dishaodev-notes/tools.html)**

## Hire me / buy the packaged versions

The open-source tools are free. If you want them adapted to your files, your rules, and your systems — or want the job done for you — I sell that as a service:

| Service | Price | Order |
|---|---|---|
| Data Cleaning — Excel/CSV to analysis-ready files | from $30 | [Fiverr gig](https://www.fiverr.com/dishaodev/clean-your-messy-excel-or-csv-data-and-return-a-tidy-analysis-ready-file-1c14) |
| AI Workflow Automation — n8n / Make, end to end | from $60 | [Fiverr gig](https://www.fiverr.com/dishaodev/build-your-ai-workflow-automation-with-n8n-or-make-end-to-end-915d) |
| AI UGC Video Ads — TikTok & Meta product demos | from $40 | [Fiverr gig](https://www.fiverr.com/dishaodev/create-ai-ugc-video-ads-for-tiktok-and-meta-with-ai-avatars) |
| AI Customer-Support Chatbot — grounded in your own docs | from $80 | [Fiverr gig](https://www.fiverr.com/dishaodev/build-an-ai-customer-support-chatbot-for-your-website-with-your-own-docs) |
| SEO & AI-Search Articles — optimized for Google and AI answers | packages on Fiverr | [Fiverr gig](https://www.fiverr.com/dishaodev/write-seo-and-ai-search-optimized-articles-for-your-website) |

Ready-made toolkits (CSV cleaner, backtest starter kit, prompt packs): **[https://dishaodev.gumroad.com](https://dishaodev.gumroad.com)**

## Working with me

- **Custom automation** — bring a recurring spreadsheet/CSV chore; I turn it into a tested, repeatable pipeline.
- **Data cleaning & reporting** — messy exports in, analysis-ready files and auditable reports out.
- **AI support bots** — reply drafts grounded in your own documents with citations and human escalation, not a black box.
- Order through the Fiverr gigs above so payment and delivery stay protected. Bug reports and feature requests are welcome as GitHub issues on each repository.

---

*79 open-source tools · 6,595 tests · Python 3.11+ · MIT. Tools were developed with AI assistance and verified by automated test suites and independent re-runs before publishing.*
