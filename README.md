# Hi, I build automation tools that remove repetitive office work

I publish **70 zero-dependency Python tools** for office data automation, e-commerce operations, AI customer service, and content production — **3,680 automated tests** in total, all MIT-licensed, all runnable with nothing but Python 3.11+.

专注办公数据自动化与 AI 业务工具的开源开发者。

## How these tools are built

- **Zero dependencies** — Python 3.11+ standard library only. Clone and run; nothing to install, nothing to break.
- **Tested before published** — every repository ships with a test suite (unit tests plus randomized checks against independent brute-force references). Test counts below are the real, re-run numbers.
- **Honest examples** — README outputs are captured from actual runs and re-verified verbatim, not hand-written.
- **Built for real workflows** — each tool targets a job someone actually pays to get done: reconciling invoices, cleaning CSV exports, answering support tickets, processing orders.

## Office & Data Automation

| Tool | What it does | Tests |
|---|---|---|
| [invoice-automation-kit](https://github.com/xx6708603-sys/invoice-automation-kit) | Batch-parses invoice texts (Chinese & English) into validated expense data; duplicates and amount anomalies flagged; Excel-ready CSV + monthly summary out. | 63 |
| [spreadsheet-automation-pro](https://github.com/xx6708603-sys/spreadsheet-automation-pro) | Recurring spreadsheet chores as a repeatable pipeline: merge, clean, validate, pivot, schedule, with before/after reports. | 40 |
| [data-quality-checker](https://github.com/xx6708603-sys/data-quality-checker) | Checks tabular data across completeness, uniqueness, consistency, and validity; returns a 0-100 quality score, located issues, and executable fix suggestions. | 36 |
| [file-organizer-automation](https://github.com/xx6708603-sys/file-organizer-automation) | File organization automation: recursive scan, rule-based classification, template batch renaming, SHA-256 duplicate detection, year/month archiving, JSON journal with one-click rollback, dry-run by default. | 53 |
| [payroll-calculator-lite](https://github.com/xx6708603-sys/payroll-calculator-lite) | Payroll calculator: salary components with overtime at 150%/200%/300%, China monthly individual-income-tax estimation, configurable social-insurance and housing-fund rates with base floors/caps, text and Markdown payslips, monthly department summaries. Estimation tool, not tax filing. | 43 |
| [task-priority-manager](https://github.com/xx6708603-sys/task-priority-manager) | Task priority manager: Eisenhower quadrant classification, deadline urgency scoring, dependency ordering with cycle detection, daily plan generation with deferral and blocker reports, completion and overdue statistics. | 42 |
| [expense-approval-kit](https://github.com/xx6708603-sys/expense-approval-kit) | Expense approval workflow: multi-level approval chains, budget pre-reservation, and overspend alerts. | 41 |
| [backup-automation-tool](https://github.com/xx6708603-sys/backup-automation-tool) | Backup automation: incremental backups, retention policies, and restore drills so restores are verified before you need them. | 38 |
| [data-sync-tool](https://github.com/xx6708603-sys/data-sync-tool) | Incremental CSV/JSON data sync: primary-key diff with content hashing, configurable conflict policies, reconciliation reports, checkpoint resume for large batches. | 44 |
| [pdf-form-filler](https://github.com/xx6708603-sys/pdf-form-filler) | Batch PDF form filling: define fields and validation rules once, feed CSV/JSON rows, get one printable PDF per row plus a per-row success/failure report. Pure-stdlib PDF 1.4 writer. | 64 |
| [report-scheduler](https://github.com/xx6708603-sys/report-scheduler) | Scheduled reporting: group-by aggregation of CSV/JSON data into Markdown/CSV reports with daily/weekly/monthly schedules, automatic retries, and run-history summaries. | 58 |

## AI Customer Service & Sales

| Tool | What it does | Tests |
|---|---|---|
| [ai-support-agent-kit](https://github.com/xx6708603-sys/ai-support-agent-kit) | Local-first AI support agent: evidence-grounded reply drafts with citations, human escalation rules, ticket triage, analytics. No network calls in local mode. | 48 |
| [review-reply-assistant](https://github.com/xx6708603-sys/review-reply-assistant) | Classifies e-commerce and local-business reviews by sentiment and topic, drafts editable replies, escalates negative/high-risk reviews, and produces batch review reports. | 80 |
| [email-automation-kit](https://github.com/xx6708603-sys/email-automation-kit) | Bulk-email workflow rehearsal: mail merge, recipient cleaning, rate-limited simulated send queue, open/click analytics, bounce suppression. Never sends real email. | 57 |
| [quote-generator-pro](https://github.com/xx6708603-sys/quote-generator-pro) | Sales quoting: product catalog, tiered and threshold discounts, tax-inclusive/exclusive modes with Decimal precision, version comparison, follow-up reminders. | 45 |
| [appointment-booking-kit](https://github.com/xx6708603-sys/appointment-booking-kit) | Appointment booking toolkit: service catalog with durations, prices and buffers, open-slot generation around working hours and breaks, per-resource conflict detection, cancellation and rescheduling rules with no-show flags, utilization and cancellation statistics. | 62 |
| [crm-lite](https://github.com/xx6708603-sys/crm-lite) | Lightweight CRM for small sales teams: customer records with tags, follow-up reminders, and sales-funnel statistics. | 39 |

## AI Content Production

| Tool | What it does | Tests |
|---|---|---|
| [prompt-optimizer](https://github.com/xx6708603-sys/prompt-optimizer) | Toolkit for the mechanical parts of prompt engineering: strict templates, deterministic few-shot selection, and scoring. | 124 |
| [social-post-scheduler](https://github.com/xx6708603-sys/social-post-scheduler) | Multi-platform social post queue planning with scheduling-conflict detection. | 63 |
| [social-media-analytics-lite](https://github.com/xx6708603-sys/social-media-analytics-lite) | Social media analytics: engagement rates, content ranking, best posting time, and weekly Markdown reports from CSV/JSON post exports. | 44 |
| [content-calendar-planner](https://github.com/xx6708603-sys/content-calendar-planner) | Creator content calendar: topic library, per-platform publishing slots, holiday awareness, gap analysis, weekly/monthly exports. | 51 |

## AI Automation & Agents

| Tool | What it does | Tests |
|---|---|---|
| [agent-framework-pro](https://github.com/xx6708603-sys/agent-framework-pro) | Deterministic multi-agent framework. | 108 |
| [mcp-agent-runtime](https://github.com/xx6708603-sys/mcp-agent-runtime) | Embeddable MCP-style agent runtime. | 50 |
| [agent-eval-kit](https://github.com/xx6708603-sys/agent-eval-kit) | Deterministic evaluation toolkit for LLM agents. | 43 |
| [llm-cost-router](https://github.com/xx6708603-sys/llm-cost-router) | Routes each LLM request to the cheapest model that can do the job, given task complexity and a per-request budget cap. | 44 |

## E-commerce & Marketing

| Tool | What it does | Tests |
|---|---|---|
| [order-management-kit](https://github.com/xx6708603-sys/order-management-kit) | E-commerce order management: CSV/JSON order import, status state machine with audit log, warehouse-by-carrier picking lists, 7 anomaly rules, sales statistics. | 52 |
| [price-monitor-toolkit](https://github.com/xx6708603-sys/price-monitor-toolkit) | E-commerce price monitoring: clean messy price CSVs, build price history, detect price changes and anomalies. | 44 |
| [inventory-tracker-lite](https://github.com/xx6708603-sys/inventory-tracker-lite) | Lightweight inventory tracker: product CSV import, stock in/out ledger, low-stock alerts, turnover and dead-stock analysis, reorder suggestion reports. | 38 |
| [shipping-rate-calculator](https://github.com/xx6708603-sys/shipping-rate-calculator) | Shipping rate calculator: billable weight from actual versus volumetric weight, destination zone rate tables, first-weight plus additional-weight pricing, multi-parcel merge optimization, multi-carrier comparison reports. | 38 |

## Trading Tools

| Tool | What it does | Tests |
|---|---|---|
| [orderbook-engine](https://github.com/xx6708603-sys/orderbook-engine) | Limit order book matching engine in pure Python. | 34 |
| [solana-token-risk-mcp](https://github.com/xx6708603-sys/solana-token-risk-mcp) | MCP server scoring Solana-ecosystem token risk 0-100 with every subscore explained. | 25 |
| [grid-dca-backtest](https://github.com/xx6708603-sys/grid-dca-backtest) | Minimal backtester comparing grid trading, DCA, and buy-and-hold on the same candle series with per-side fees. | 24 |

## Systems & Engineering Foundations

| Tool | What it does | Tests |
|---|---|---|
| [wasm-interpreter](https://github.com/xx6708603-sys/wasm-interpreter) | WebAssembly interpreter subset: LEB128 codec, binary module parser, stack-machine execution. | 146 |
| [sqlite-lite](https://github.com/xx6708603-sys/sqlite-lite) | SQL engine subset: hand-written lexer, recursive-descent parser, typed AST, and tree-walking executor. | 106 |
| [search-engine](https://github.com/xx6708603-sys/search-engine) | In-memory full-text search engine. | 82 |
| [mini-git](https://github.com/xx6708603-sys/mini-git) | A small implementation of Git's core in pure Python. | 92 |
| [log-analyzer-pro](https://github.com/xx6708603-sys/log-analyzer-pro) | Log analyzer: multi-format log parsing, error clustering, and spike detection for spotting incidents early. | 48 |

Full catalog with all 70 tools, grouped by category: **[https://xx6708603-sys.github.io/dishaodev-notes/tools.html](https://xx6708603-sys.github.io/dishaodev-notes/tools.html)**

## Hire me / buy the packaged versions

The open-source tools are free. If you want them adapted to your files, your rules, and your systems — or want the job done for you — I sell that as a service:

| Service | Price | Order |
|---|---|---|
| Data Cleaning — Excel/CSV to analysis-ready files | from $30 | [Fiverr gig](https://www.fiverr.com/dishaodev/clean-your-messy-excel-or-csv-data-and-return-a-tidy-analysis-ready-file) |
| AI Workflow Automation — n8n / Make, end to end | from $60 | [Fiverr gig](https://www.fiverr.com/dishaodev/build-your-ai-workflow-automation-with-n8n-or-make-end-to-end-4329) |
| AI UGC Video Ads — TikTok & Meta product demos | from $40 | [Fiverr gig](https://www.fiverr.com/dishaodev/create-ai-ugc-video-ads-for-tiktok-and-meta-with-ai-avatars) |
| AI Customer-Support Chatbot — grounded in your own docs | from $80 | [Fiverr gig](https://www.fiverr.com/dishaodev/build-an-ai-customer-support-chatbot-for-your-website-with-your-own-docs) |

Ready-made toolkits (CSV cleaner, backtest starter kit, prompt packs): **[https://dishaodev.gumroad.com](https://dishaodev.gumroad.com)**

## Working with me

- **Custom automation** — bring a recurring spreadsheet/CSV chore; I turn it into a tested, repeatable pipeline.
- **Data cleaning & reporting** — messy exports in, analysis-ready files and auditable reports out.
- **AI support bots** — reply drafts grounded in your own documents with citations and human escalation, not a black box.
- Order through the Fiverr gigs above so payment and delivery stay protected. Bug reports and feature requests are welcome as GitHub issues on each repository.

---

*70 open-source tools · 3,680 tests · Python 3.11+ · MIT. Tools were developed with AI assistance and verified by automated test suites and independent re-runs before publishing.*
