# Work1C. Adopting AI agents in 1C development

[Русская документация](README.md)

Work1C is an internal engineering platform for 1C development teams that use AI agents. I built it and began rolling it out for other 1C developers. It connects GitLab revisions and task context to test evidence and the delivered extension file. This repository contains public technical documentation and anonymized case studies. [Oleg Akulov](https://akumail.ru/experience/) · [Project website](https://akumail.ru/work1c/)

I lead a 1C implementation and development team and work directly on problems raised by accounting, treasury and other departments. When I bring an AI agent into a task, I choose an example the user and I can use to check the result. In my query walkthrough, I show how I check an agent’s draft when a document has no matching record. [Business case studies (Russian)](https://akumail.ru/cases/) · [Worked query example (Russian)](https://akumail.ru/1c/kak-pisat-zaprosy-1c-s-ii/) · [Contact Oleg](https://akumail.ru/#contacts)

The process uses a designated 1C test database for changes. MCP diagnostics in production are read-only for permitted profiles. A developer reviews the evidence and decides whether to install the release. The public demo uses synthetic data to show saved report calculations and extension file verification. [Approach](implementation.md) · [Architecture](docs/architecture.md) · [Demo with transcript](https://akumail.ru/work1c/demo/otchety-po-zadolzhennosti/)

[My LinkedIn post about introducing Work1C (in Russian)](https://www.linkedin.com/feed/update/urn:li:activity:7532364766569467904/)

By 28 November 2026, the published evidence covered an extension delivery, onboarding checks on one workstation, MCP read access for verified profiles, and recovery scenarios on a test bench. An end-to-end run on a colleague's workstation was still ahead. [Cases](cases.md) · [Roadmap](ROADMAP.md)

A colleague connected to the Zernotreyd project from their own workstation and used Work1C to fix a bug that prevented a user from posting a new transfer order without first saving a draft. I compared the versions on two isolated copies of the database. After the fix, the new order posted successfully, and 1C still rejected a quantity change on an already posted order. I estimate that doing this task by hand would have taken five to six times as long as my colleague spent using Work1C. [How we checked the fix (in Russian)](https://akumail.ru/1c/zernotreyd-raschet-hraneniya-work1c/#work1c)

In a separate research project, I study how two local models divide work, review each other's decisions, and verify results with tools. Both projects tie verification to a specific revision. In Work1C, for example, an extension is checked in a designated test database before delivery. [Local Dual LLM Harness](https://github.com/OlegVAkulov/local-dual-llm-harness/tree/release/local-dual-llm-v0.1)
