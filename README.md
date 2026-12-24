### Hi, I'm Anastasia

[Русская версия](README.ru.md)

Career changer (sports coaching and customer support, now data science). I'm looking for a **remote Junior Data Analyst / Data Scientist / ML Engineer** role. I like projects where the first question is "can I trust this number?"

## Featured

[![Olist sales dashboard preview](https://raw.githubusercontent.com/nastkalugi3/product-analytics-sql-ab/main/reports/figures/olist_dashboard_preview.png)](https://nastkalugi3.github.io/product-analytics-sql-ab/reports/dashboard/olist_dashboard.html)

**[Open the live dashboard](https://nastkalugi3.github.io/product-analytics-sql-ab/reports/dashboard/olist_dashboard.html)**: a one-page sales and operations view of a Brazilian marketplace. I wrote the requirements and one SQL query per block first, and drew the page last.

## Projects

| Project | What it shows | Result | Stack |
|---|---|---|---|
| [clickhouse-product-analytics](https://github.com/nastkalugi3/clickhouse-product-analytics) | Why did revenue change? A small warehouse over 885k real store events: daily loading, tested models, metric alerts and a Superset dashboard | All of January's +88% revenue came from video cards; the rest of the shop did not grow (−1%, 95% CI −9% to +9%). A 28% audience drop was flagged on its first day. A plain sum of purchases overstates revenue by 29% because baskets are sent repeatedly | ClickHouse, dbt, Airflow, Superset, Docker, CI |
| [product-analytics-sql-ab](https://github.com/nastkalugi3/product-analytics-sql-ab) | SQL analytics, an A/B-test workflow and the dashboard above | Late deliveries (6.79% of orders) go with an average review of 2.27 vs 4.29 on time. In the A/B data (13.98M users) the balance check caught that treatment depends on the features (8 of 8 categorical ones), so the effect's sign is robust but its size is not identifiable | SQL (DuckDB), Python, bootstrap, CUPED |
| [criteo-uplift-targeting](https://github.com/nastkalugi3/criteo-uplift-targeting) | Who should get the message? Uplift models against a plain response model on a randomised experiment with 13.98M users; choices written down before training | With messages for 10% of users the uplift model finds 621 extra visits per 100,000 users vs 526 (+96, 95% CI 70–126). At 20% and 30% the two are tied, so the extra complexity pays off only on a small budget | LightGBM, S/T/X/DR-learners, Qini, bootstrap |
| [knee-mri-abnormality-detection](https://github.com/nastkalugi3/knee-mri-abnormality-detection) | Twelve findings on knee MRI (Kaggle RSNA, 2026): the path from DICOM files to predictions, two versions of a 2.5D network trained on public labels from radiology reports, an error analysis by finding | My own model: private leaderboard AUC 0.918 (first version 0.902, 1st place 0.960). Six findings come close to the experts (0.95 and more), synovitis is the weakest (0.77), probably because reports seldom mention it. My best place, 1,839 of 6,299 with 0.942, came from a copy of a public notebook | PyTorch, timm, DICOM, pytest, CI |
| [kedo-employer-registry](https://github.com/nastkalugi3/kedo-employer-registry) | Registry of Russian employers with 2,000+ staff and their use of electronic HR documents (WEI Group case for Netology, stage 1): an open-data pipeline, source-linked evidence and a [live dashboard](https://datalens.yandex/cu1kv4i9oubwu) | 590 companies from tax open data and DaData (469 active). 11 of 18 target groups show adoption (61.1%, 95% CI 39–80%), a targeted pilot rather than a market share. Full scope estimated at 39–391 person-days. The pipeline re-runs offline: 71 tests, 29 outputs checked by SHA-256 | Python, pandas, DaData API, Yandex DataLens, GitHub Actions |
| [rag-pdf-qa](https://github.com/nastkalugi3/rag-pdf-qa) | Ask a PDF a question, get an answer with its source passages; search quality measured on a test set | Hybrid search puts the right passage in the top 4 for 86% of 29 held-out questions (95% CI 72–97%) vs 34% for the first version. The gain over plain BM25 (76%) is not proven. Test questions were drafted with AI and not yet reviewed by a person; answer quality is not measured | ChromaDB, E5 embeddings, BM25, Streamlit, Docker, CI |
| [customer-churn-api](https://github.com/nastkalugi3/customer-churn-api) | A churn model served as a tested, containerized API | ROC-AUC 0.873 on hold-out. The model was chosen from six by a rule set in advance, the contact threshold by the cost of errors: it finds 81% of leaving customers instead of 50%, at the price of contacting 37% of the base instead of 12%. The costs are my assumption | CatBoost, scikit-learn, FastAPI, Docker, pytest, CI |
| [forklift-market-forecast](https://github.com/nastkalugi3/forklift-market-forecast) | Quarterly market forecast for a manufacturer (Netology case), with a backtest | Honest result: a simple "repeat the last quarter" baseline beat my chosen model in the backtest (26.3% vs 29.2% error on the market), and the model over-forecast by 34% on average. So the plan advice takes the lower part of the interval | Python, ETS/ARX, Chronos-2 |
| [kaggle-playground-s6e9](https://github.com/nastkalugi3/kaggle-playground-s6e9) | Tabular competition: leak-free target encoding and a rank blend of GBDT models and TabM | Private LB 0.94504, rank 1236 of 3575 (top 35%) | CatBoost, XGBoost, LightGBM |
| [claude-agent-team](https://github.com/nastkalugi3/claude-agent-team) | A multi-agent setup on Claude Code: 18 agents and a conductor, with separate checkers for code, facts and plans | In a real run, independent review caught a future-data leak in a backtest before publication | Claude Code |

## Skills

**Python** (pandas, NumPy, scikit-learn, PyTorch) · **SQL** (CTEs, window functions, cohorts) · **Data stack** (ClickHouse, dbt, Airflow, Superset) · **A/B testing** (power, SRM, bootstrap, CUPED, uplift modelling) · **ML** (gradient boosting, time series, leak-free validation) · **LLM** (RAG, retrieval evaluation) · **Engineering** (FastAPI, Docker, pytest, GitHub Actions, Git)

## Currently

Studying the Data Scientist program at Netology (graduating spring 2027), competing on Kaggle, and looking for a remote junior role. English: B1, I read technical documentation on my own.

## Contacts

[LinkedIn](https://www.linkedin.com/in/anastasia-kalugina-089448444/) · [Kaggle](https://www.kaggle.com/nastijakalugina) · [nastija.av@gmail.com](mailto:nastija.av@gmail.com) · Telegram [@nastija_av](https://t.me/nastija_av)
