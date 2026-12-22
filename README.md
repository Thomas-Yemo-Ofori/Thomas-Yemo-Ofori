# Thomas Yemo Ofori

I build and run infrastructure, and I came to it from financial risk. Most of my work sits
where those overlap: systems that have to be correct under failure, and where the cost of
being wrong is measurable.

Currently finishing a master's in strategic corporate finance at HSE University in Moscow,
with a thesis on M&A diversification and financial resilience in BRICS markets. Before that I
led enterprise risk management at Margins ID Systems in Accra.

## What I work on

Distributed systems that ingest data from unreliable sources and have to stay correct anyway.
The problems I find interesting are the ones where the obvious design loses data quietly:
acknowledgement ordering, idempotent writes under at-least-once delivery, and what a system
does when the network it depends on is the thing that failed.

On the finance side: quantitative risk modelling, Monte Carlo and loss-distribution methods,
econometric work in Python and R, and automating the reporting that usually gets done by hand.

## Selected projects

**[tro-tro-tracker](https://github.com/Thomas-Yemo-Ofori/tro-tro-tracker)** — Real-time
tracking and arrival prediction for Ghana's minibus network. GPS trackers report over TCP;
riders get live positions through an app, or through USSD and SMS without a data plan. The
design documents the parts that are genuinely hard: withholding the tracker acknowledgement
until the stream has durably accepted a batch, hysteresis in route matching where corridors
share road, and a dwell model at terminals because tro-tros leave when full rather than on a
timetable. Python, FastAPI, Redis, PostgreSQL, Kubernetes, Terraform on AWS.

**[ai-code-security-agent](https://github.com/Thomas-Yemo-Ofori/ai-code-security-agent)** —
Automated security review for pull requests. Semgrep, Trivy and Gitleaks do detection; an LLM
triages the combined output, ranks findings by exploitability, marks likely false positives
and proposes fixes. Reports to the PR, Slack and email. FastAPI, Docker, Kubernetes,
Terraform, with a CI pipeline that scans the image it just built before pushing it.

Earlier infrastructure work is in `prod-level-deployment`, `Three_Tier_Architecture` and
`three-tier-tf-project`. Some finance and risk projects are private; happy to walk through
them on request.

## Tools

Terraform, Kubernetes, Docker, GitHub Actions, Jenkins, Ansible, AWS, Prometheus and Grafana,
Python, Bash, PostgreSQL, Redis.

## Elsewhere

- Writing: [medium.com/@thomasofori74](https://medium.com/@thomasofori74)
- Email: thomasofori74@gmail.com
