# Work1C. Adopting AI agents in 1C development

[Русская документация](README.md)

Work1C is an AI-native engineering platform for 1C:Enterprise development teams. I, Oleg Akulov, created it as my own project for real business tasks and am scaling its use in my team. It connects GitLab revisions and task context to test evidence and the delivered extension file. This repository contains public product documentation and anonymized case studies, not the private platform source code or corporate data. [Oleg Akulov](https://akumail.ru/experience/) · [Project website](https://akumail.ru/work1c/)

I lead a 1C implementation and development team and work directly on problems raised by accounting, treasury and other departments. When I bring an AI agent into a task, I choose an example the user and I can use to check the result. In my query walkthrough, I show how I check an agent’s draft when a document has no matching record. [Business case studies (Russian)](https://akumail.ru/cases/) · [Worked query example (Russian)](https://akumail.ru/1c/kak-pisat-zaprosy-1c-s-ii/) · [Contact Oleg](https://akumail.ru/#contacts)

The process uses a designated 1C test database for changes. MCP diagnostics in production are read-only for permitted profiles. A developer reviews the evidence and decides whether to install the release. The public demo uses synthetic data to show saved report calculations and extension file verification. [Approach](implementation.md) · [Architecture](docs/architecture.md) · [Demo with transcript](https://akumail.ru/work1c/demo/otchety-po-zadolzhennosti/)

## From Bitrix24 to a controlled release

Work1C now obtains task details directly from Bitrix24: task cards, comments and technical requirements. An agent analyzes the input, identifies questions to clarify and prepares the task for implementation in the selected 1C project. Developers approve requirements and review verification evidence before release.

**Bitrix24 → requirements analysis and clarification → GitLab and 1C context → implementation → LOCAL verification → controlled release → permitted read-only PROD verification.**

## Real business case: overtime tracking in 1C:Payroll and HR (ZUP)

Replacing manual Excel tracking, the solution records overtime, monitors the 240-hour annual limit specified by the business, and reports the remaining balance. Version 1.0.21 passed 17/17 functional test scenarios; 26/26 report rows matched the register in LOCAL under a restricted role. On 24 December 2026, read-only production diagnostics confirmed that version 1.0.37 was installed. This does not establish functional production acceptance of that release.

[Full anonymized case (Russian)](cases.md#overtime-zup)

[My LinkedIn post about introducing Work1C (in Russian)](https://www.linkedin.com/feed/update/urn:li:activity:7532364766569467904/)

By 28 November 2026, the published evidence covered an extension delivery, onboarding checks on one workstation, MCP read access for verified profiles, and recovery scenarios on a test bench. An end-to-end run on a colleague's workstation was still ahead. [Cases](cases.md) · [Roadmap](ROADMAP.md)

A colleague connected to the Zernotreyd project from their own workstation and used Work1C to fix a bug that prevented a user from posting a new transfer order without first saving a draft. I compared the versions on two isolated copies of the database. After the fix, the new order posted successfully, and 1C still rejected a quantity change on an already posted order. I estimate that doing this task by hand would have taken five to six times as long as my colleague spent using Work1C. [How we checked the fix (in Russian)](https://akumail.ru/1c/zernotreyd-raschet-hraneniya-work1c/#work1c)

In a separate research project, I study how two local models divide work, review each other's decisions, and verify results with tools. Both projects tie verification to a specific revision. In Work1C, for example, an extension is checked in a designated test database before delivery. [Local Dual LLM Harness](https://github.com/OlegVAkulov/local-dual-llm-harness/tree/release/local-dual-llm-v0.1)
