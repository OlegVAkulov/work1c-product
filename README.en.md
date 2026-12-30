# Work1C — AI-assisted engineering platform for 1C development

[Русская документация](README.md)

Work1C is my own engineering platform for AI-assisted development on 1C:Enterprise. I, Oleg Akulov, built it independently and use it for real corporate tasks, from requirements and architecture to code, testing and delivery. It connects Bitrix24 tasks, project rules, AI agents, GitLab and verification of the actual extension file. This repository contains public product documentation and anonymized case studies, not the private platform source code or corporate data. [Oleg Akulov](https://akumail.ru/experience/) · [Project website](https://akumail.ru/work1c/)

I lead a 1C implementation and development team and work directly on problems raised by accounting, treasury and other departments. When I bring an AI agent into a task, I choose an example the user and I can use to check the result. In my query walkthrough, I show how I check an agent’s draft when a document has no matching record. [Business case studies (Russian)](https://akumail.ru/cases/) · [Worked query example (Russian)](https://akumail.ru/1c/kak-pisat-zaprosy-1c-s-ii/) · [Contact Oleg](https://akumail.ru/#contacts)

The process uses a designated 1C test database for changes. MCP diagnostics in production are read-only for permitted profiles. A developer reviews the evidence and decides whether to install the release. [Implementation approach](implementation.md) · [Architecture](docs/architecture.md) · [Real case: overtime tracking](https://akumail.ru/work1c/case-overtime/)

## From Bitrix24 to a controlled release

Work1C now obtains task details directly from Bitrix24: task cards, comments and technical requirements. An agent analyzes the input, identifies questions to clarify and prepares the task for implementation in the selected 1C project. Developers approve requirements and review verification evidence before release.

**Bitrix24 → requirements analysis and clarification → GitLab and 1C context → implementation → LOCAL verification → controlled release → permitted read-only PROD verification.**

## Real business case: overtime tracking in 1C:Payroll and HR (ZUP)

Replacing manual Excel tracking, the solution records overtime, monitors the 240-hour annual limit specified by the business, and reports the remaining balance. Version 1.0.21 passed 17/17 functional test scenarios; 26/26 report rows matched the register in LOCAL under a restricted role. On 24 December 2026, read-only production diagnostics confirmed that version 1.0.37 was installed. This does not establish functional production acceptance of that release.

[Full anonymized case (Russian)](cases.md#overtime-zup)

[My LinkedIn post about introducing Work1C (in Russian)](https://www.linkedin.com/feed/update/urn:li:activity:7532364766569467904/)

## Verified status as of 24 December 2026

Direct Bitrix24 task analysis, requirements clarification, and the ZUP extension delivery were demonstrated on a real business task. The first version passed 17 functional scenarios in a test database; 26 report rows matched the register under a restricted role. Installation of version 1.0.37 in production was confirmed by permitted read-only diagnostics on 24 December. Functional production acceptance remains a separate check.

Earlier checks covered personal workstation access, permitted MCP reads and recovery after network interruptions. The next step is to repeat the complete release cycle at an external customer's environment. [Cases](cases.md) · [Roadmap](ROADMAP.md)

## What customers receive

A one-time delivery and implementation of Work1C, including configuration of Bitrix24, GitLab and 1C, engineering rules, test environments and handover training. Customers select and pay for their own AI client, model and infrastructure. There is no mandatory subscription; adaptations, updates and support are optional. Scope and pricing are determined from pilot requirements.

## Other business cases

A colleague connected to the Zernotreyd project from their own workstation and used Work1C to fix a bug that prevented a user from posting a new transfer order without first saving a draft. I compared the versions on two isolated copies of the database. After the fix, the new order posted successfully, and 1C still rejected a quantity change on an already posted order. Manual work under comparable conditions was not timed. [How we checked the fix (in Russian)](https://akumail.ru/1c/zernotreyd-raschet-hraneniya-work1c/#work1c)

## Work1C modules

[Review tracking](docs/review-watch.md) · [1C latency diagnostics](docs/onec-diagnostics.md) (in Russian)
