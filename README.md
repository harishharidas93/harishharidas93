<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Harish Haridas — Founder · Solution Architect. Co-Founder & CTO @ DgVerse, building HelixID and DgVerse. Prove it solo. Then scale it." />
</p>

I build the first version alone, measure it, and only then ask for a team.
That's how a regex-and-OCR prototype became an enterprise document-AI platform, and how I'm now building **[HelixID](https://github.com/helixid)** — identity for AI agents.

<p>
  <a href="https://www.linkedin.com/in/harish-haridas-39929a155/"><img src="https://img.shields.io/badge/LinkedIn-0b1220?style=flat-square&logo=linkedin&logoColor=3ddc97" alt="LinkedIn" /></a>
  <a href="mailto:harishharidas93@gmail.com"><img src="https://img.shields.io/badge/Email-0b1220?style=flat-square&logo=gmail&logoColor=3ddc97" alt="Email" /></a>
  <a href="https://github.com/helixid"><img src="https://img.shields.io/badge/HelixID-0b1220?style=flat-square&logo=github&logoColor=3ddc97" alt="HelixID" /></a>
  <a href="https://dgverse.in"><img src="https://img.shields.io/badge/DgVerse-0b1220?style=flat-square&logoColor=3ddc97" alt="DgVerse" /></a>
</p>

## Receipts

<p align="center">
  <img src="./assets/impact.svg" width="100%" alt="Partner onboarding 3 months → 1 month (−67%). API tutorial rollout 2 months → under a week (−90%). Document turnaround 1+ month → 2 days (−93%). Records per operator 80 → 200+ (2.5×). $200K/month cloud cost saved." />
</p>

## The log

```console
$ git log --graph --oneline --all

| * c7e93d1 (dgverse/helixid)  2025 →     Co-Founder & CTO @ DgVerse: building HelixID and DgVerse
* | a10f2c5 (HEAD -> main)     2021 →     Solution Architect, IBS Software: Expedia partner platforms
|/
* 5b2e016                      2016–2021  Sr. Engineer, Software Incubator: IDEAS, solo POC → enterprise
* 1f0a9b3                      2011–2015  B.Tech CSE, Govt. Model Engineering College, Kochi
```

<details>
<summary><b>a10f2c5</b> · Expedia partner platforms — what changed</summary>
<br />

Hotel chains (Marriott among them) certify their integrations before going live on Expedia. That ran on a manual test-property workflow handled by 100+ integration specialists worldwide.

- **Sandbox certification platform** replaced the manual workflow
- **Verification service** moved from GraphQL-only to a factory pattern, so JSON and future formats plug in without touching core logic
- **API tutorials** became configuration, not bespoke JavaScript
- **Isolated mock servers** let 100+ partner integrations validate without waiting on external dependencies

</details>

<details>
<summary><b>5b2e016</b> · IDEAS — from one laptop to the whole org</summary>
<br />

Deeds and mortgages were processed by hand, with turnaround measured in months.

- Started alone: document-to-text, regex, context parsing. That POC alone lifted throughput 50%
- Added a trained NLP pipeline to classify deed / mortgage / junk and extract fields
- Built a distributed OCR network (Tesseract, Docker, Kubernetes) on machines the company already owned
- Then led the team that scaled it

</details>

## Building now: HelixID

Agents are starting to act on our behalf, and most of them still authenticate with an API key in an env var.

| | API key | HelixID |
|---|---|---|
| **Who is calling?** | Whoever holds the string | An agent with its own DID |
| **What may it do?** | Whatever the key can | Only what its credential scopes |
| **Can anyone verify it?** | Only the issuer | Anyone, against open W3C standards |

I lead engineering: Verifiable Credentials + DIDs, with integrations for MCP, LangChain, CrewAI, AutoGen, Vertex and n8n.

## Toolbox, by honest depth

| | |
|---|---|
| **Could teach it** | `React` `Node.js` `Java / Spring Boot` `OCR pipelines` `NLP document classification` |
| **Comfortable owning** | `TypeScript` `Next.js` `Python` `GraphQL` `Microservices` `Kafka` `RabbitMQ` `Docker` `Kubernetes` `PostgreSQL` `MongoDB` `LangChain` `RAG` `Agentic workflows` `Hedera` `DIDs` `W3C VCs` |
| **Sharpening now** | `AWS architecture` `Platform / DevOps depth` `Spec-driven development` `MCP server patterns` |

## How I work

- **Prove it small.** A working prototype with real numbers wins the argument a slide deck can't.
- **Build the seam, not the patch.** Factory patterns and config over one-off fixes, so the next format or partner is a plug-in.
- **Count it.** If I can't state the change in days, dollars or throughput, it isn't done.

<p align="center"><sub>India · IST · open to conversations on agent identity and platform architecture</sub></p>
