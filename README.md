# Samwel Njogu Mwaniki

Data engineer in Nairobi. I build data platforms for civil-liberties research, and the checks that make their numbers trustworthy.

## What I'm working on

**[CLIO](https://github.com/Sanjomwa/Civil-Liberties-Intelligence-Observatory)** (Civil Liberties Intelligence Observatory) is a verification method for information-controls findings: internet censorship, shutdowns, throttling and content takedowns. It is being built to trace each finding back to the record of the source that produced its data. Findings are confidence-qualified, with "insufficient evidence" as an allowed answer, and CLIO is moving to separate evidence grades for observation, mechanism and actor. A pilot observatory (Kenya now, Uganda planned) is its test bench.

Start here: the [CLIO live dashboard](https://civil-lliberties-intelligence-observatory-toafjdj5xoc.streamlit.app/).

```mermaid
flowchart LR
    OONI["OONI network measurements"] --> P["Bruin pipelines on BigQuery"]
    CR["Cloudflare Radar outage signals (planned)"] -.-> P
    IODA["IODA outage signals (planned)"] -.-> P
    P --> R["Evidence-graded records of information controls"]
    R --> V["Verification: findings audited against the source's own record"]
```

## Selected work

| Project | What it shows |
|---|---|
| [CLIO](https://github.com/Sanjomwa/Civil-Liberties-Intelligence-Observatory) | The platform itself: ingestion, SQL data marts, and the audit checks that verify each finding against its source. |
| [CLIO Findings Explorer](https://github.com/Sanjomwa/clio-findings-explorer) | A public app for curated CLIO findings, with tests that recompute every published number from a versioned snapshot. Offline while it's rebuilt on network-measurement data only. |
| [Civil Liberties Knowledge Assistant](https://github.com/Sanjomwa/Civil-Liberties-Knowledge-Assistant) | A RAG assistant on internet censorship and digital rights in East Africa (2022 to 2026), grounded in OONI, Access Now, CIPESA and Freedom House sources. Every answer cites its source. |
| [agent-relay](https://github.com/Sanjomwa/agent-relay) | An HTTP task relay extended with OpenTelemetry, a per-route 5xx alert and a read-only incident responder gated by code policy and human approval. |

## How I work with coding agents

Agents write much of my code. I put the effort into the checks around them: a git hook that stops agents from committing, a spec-first guard on edits, tests that recompute every published number, and a public log of what each agent did and what a human decided.

## Tools

BigQuery · SQL · Python · Bruin · Terraform · FastAPI · PostgreSQL · Docker · GitHub Actions · OpenTelemetry · Grafana

## Community

Answers I've contributed to the DataTalksClub course FAQ: [#497](https://github.com/DataTalksClub/faq/issues/497), [#422](https://github.com/DataTalksClub/faq/issues/422), [#409](https://github.com/DataTalksClub/faq/issues/409), [#314](https://github.com/DataTalksClub/faq/issues/314).

I write about what I build and what went wrong on [LinkedIn](https://www.linkedin.com/in/samwel-mwaniki-6482563b2/) and [X](https://x.com/sam_njogu9).
