<!-- Generated from docs/README.md in the main repository by scripts/sync_wiki.py. Edit there, not here. -->

# streamlit-analytics2 documentation

Privacy-first usage analytics for Streamlit apps. These pages are the
reference for humans and for AI assistants alike: every page states what a
feature does, the exact code to use it, and what data it produces.

| Page | Read it when you want to |
|---|---|
| [Getting started](Getting-started) | add analytics to an app in two minutes |
| [API reference](Api) | know every argument of `track()`, `start_tracking()`, `stop_tracking()`, `event()` |
| [Dashboard](Dashboard) | understand each number and chart at `?analytics=on` |
| [Storage](Storage) | keep data across restarts: JSON, JSONL, SQLite, your own backend |
| [Events and data model](Events) | read the event log with pandas, SQLite or DuckDB |
| [Custom events](Custom-events) | count things your app does, not just widgets |
| [Raw data query](Query) | run SQL on the dashboard, with examples and the security model |
| [Privacy](Privacy) | what is stored, what never is, GDPR notes |
| [Multipage apps](Multipage) | per-page numbers with `pages/` or `st.navigation` |
| [Deployment](Deployment) | Streamlit Community Cloud, Docker, Cloud Run, secrets |
| [Firestore](Firestore) | persist the counters in Firestore, step by step |
| [FAQ](Faq) | the dashboard does not show, numbers look wrong, install problems |
| [Upgrading](Upgrading) | moving from 0.10 or from the original streamlit-analytics |
| [For AI agents](For-ai-agents) | canonical snippets and decisions when integrating on someone's behalf |

Machine-readable summaries: [`llms.txt`](https://github.com/444B/streamlit-analytics2/blob/main/llms.txt) (short) and
[`llms-full.txt`](https://raw.githubusercontent.com/444B/streamlit-analytics2/main/llms-full.txt) (all of these pages in one file).

Source: https://github.com/444B/streamlit-analytics2. Package:
`pip install streamlit-analytics2` or `uv add streamlit-analytics2`.
