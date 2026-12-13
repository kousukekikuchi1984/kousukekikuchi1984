<h1 align="center">Kosuke Kikuchi (菊地 弘祐)</h1>

<p align="center">
Backend / Full-stack Engineer specializing in <b>software design</b>,
<b>mission-critical data integrity</b>,
<b>architecture</b>, and <b>Software Factory development</b>.
</p>

<p align="center">
Currently: NTT-ME Corporation / AI Property Resilience Business
</p>

<p align="center">
▏ Résumé (EN): <a href="./en/resume.md">Markdown</a> / <a href="./en/resume.pdf">PDF</a>
▏ 職務経歴書 (JA): <a href="./ja/resume.md">Markdown</a> / <a href="./ja/resume.pdf">PDF</a>
▏ <a href="https://www.linkedin.com/in/kousuke-kikuchi-37191433">LinkedIn</a>
▏ <a href="mailto:kousukekikuchi1984@gmail.com">Mail</a>
</p>

---

## Software Factory projects

[Delegist](https://github.com/kousukekikuchi1984/Delegist) hands a task to a coding agent and leaves a bounded receipt for the host to verify. [Contextist](https://github.com/kousukekikuchi1984/Contextist) keeps objectives, constraints, decisions, and evidence with the work so a replacement agent can pick up where it left off. [Allocist](https://github.com/kousukekikuchi1984/Allocist) is the design for choosing compute under explicit policies for capability, quotas, cost, and security. Each addresses a separate part of the same workflow.

## Focus Areas

- Mission-critical backend design: correctness, idempotency, re-execution, and auditability
- System takeover and operational discovery: architecture, data flow, external-service, and risk mapping
- Data and workflow operations: validation, finalization rules, recovery, and DLQ replay design
- Serverless analytics foundations: DynamoDB export, event-driven pipelines, data validation, and BI adoption
- AWS FinOps and architecture: assess fixed capacity, workload needs, and operational impact
- Technical requirements and quality gates: turn ambiguous requests into scoped, executable work
- Software Factory: role-based Agents, specification-driven development, integration tests, isolated test lanes, and dependency-update automation

## Current Work

At NTT-ME, I work as an individual contributor on the post-transfer operation and
improvement of an AI Property Resilience service. My specialization is backend development
and software design; I work across frontend, data, infrastructure, and operations as needed.
Delivery includes a validated serverless DWH, Terraform reconciliation, integration tests,
an isolated release-test lane, and dependency-update testing with Agent-assisted repair.

I reviewed AWS capacity and cost against actual workload needs, consolidated part of the
Lambda estate, and proposed on-demand ML execution. The engineering team agreed on the ML
migration direction. Implementation and billing validation are pending.

I designed and piloted an issue-driven Software Factory for security fixes and defects.
Agents handle triage and individual verification. Engineers own design decisions, integrated
verification, and release approval. Approval CI uses severity, blast radius, and test evidence.
The team took pilot changes through a production release.

I also contributed to team production security delivery and partial containment-path verification,
and retained the managed runtime after evaluating an alternative against reachability and
operating costs. Full real-event E2E remains incomplete. Broader browser/local verification
and release-strategy changes remain proposals, with human ownership of design decisions.

I used a Lean / Veil proof of concept to find a concurrency counterexample and revise
the design for preventing duplicate processing. The proposed change is still unmerged.
I also introduced a handoff ledger to track requests between agents and detect delays.

Both résumé editions and their PDFs were updated on December 10, 2026.

## Document Balance

- English résumé: concise international version focused on role, strengths, and selected accomplishments.
- Japanese 職務経歴書: detailed source of career history, projects, publications, and portfolio work.

## Selected Writing

- From a Bug Fix to a Software Factory
  https://zenn.dev/kou2kkkt/articles/10b13eef3b0046
- Building Software Factories Beyond Code: Execution, Verification, and Learning Loops
  https://zenn.dev/kou2kkkt/articles/d52dca7e2a1872
- Designing the Rules, Choosing the Results: From Iannis Xenakis to Engineering in the Age of AI
  https://zenn.dev/kou2kkkt/articles/fc92cd9d6599fb
- Cache locality and performance trade-offs  
  https://qiita.com/kikuchi-yzrh/items/56b2368e4473e19ec1d9
- SQLAlchemy IdentityMap boundary conditions  
  https://qiita.com/kikuchi-yzrh/items/9680fd85f0dcb474ef18
- MySQL full-text search (n-gram) commit pitfalls  
  https://qiita.com/kikuchi-yzrh/items/baaab16cc1258e81e476
- Digdag retry pitfalls and idempotent recovery design  
  https://tech.gunosy.io/entry/escape-from-pitfall

[![Generated with ChatGPT](https://img.shields.io/badge/Generated%20with-ChatGPT-14A06F?style=flat-square&logo=openai&logoColor=white)](https://openai.com)
