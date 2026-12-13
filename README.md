<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Harish Haridas — Founder · Solution Architect. Co-Founder & CTO @ DgVerse, building HelixID and DgVerse. Prove it solo. Then scale it." />
</p>

<p align="center">
  <a href="mailto:harishharidas93@gmail.com"><img src="./assets/links/email.svg" height="34" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/harish-haridas-39929a155/"><img src="./assets/links/linkedin.svg" height="34" alt="LinkedIn" /></a>
  <br />
  <a href="https://github.com/helixid"><img src="./assets/links/helixid-source.svg" height="34" alt="HelixID source" /></a>
  <a href="https://docs.helixid.dev"><img src="./assets/links/helixid-docs.svg" height="34" alt="HelixID docs" /></a>
  <a href="https://app.helixid.dev/"><img src="./assets/links/helixid-app.svg" height="34" alt="HelixID app" /></a>
  <a href="https://www.dgverse.in/"><img src="./assets/links/dgverse-app.svg" height="34" alt="DgVerse app" /></a>
</p>

```jsonc
// this profile, as a verifiable credential
{
  "type": ["VerifiableCredential", "EngineerProfile"],
  "issuer": "did:web:github.com:harishharidas93",
  "credentialSubject": {
    "name":     "Harish Haridas",
    "building": "HelixID: identity and authorization for AI agents",
    "day_job":  "Solution Architect, 10+ years, solo POCs → enterprise platforms",
    "thesis":   "An agent should prove who it is and what it may do, not just hold a secret.",
    "ships":    ["distributed platforms", "document AI", "agent identity"]
  },
  "proof": "see below ↓"
}
```

## What I'm building

<table>
<tr>
<td width="50%" valign="top">

### 🧬 [HelixID](https://github.com/helixid)

Identity and authorization for AI agents, built on **W3C Verifiable Credentials** and **DIDs**. Sits alongside OAuth 2.1 / OIDC and SPIFFE rather than replacing them.

- `did:key` / `did:web` by default
- TypeScript and Python SDKs · Apache 2.0
- Plugs into MCP, LangChain, CrewAI, AutoGen, Vertex, n8n

**My part:** Co-Founder, CTO and engineering lead. [Docs →](https://docs.helixid.dev)

</td>
<td width="50%" valign="top">

### 🌐 [DgVerse](https://dgverse.in)

The company behind HelixID: a trust layer for digital credentials and AI agents.

- Started with verifiable-credential SaaS on **Hedera**
- Selective disclosure, so holders reveal only what's asked
- Soulbound-token path for credentials that shouldn't transfer

**My part:** Co-Founder, CTO and engineering lead.

</td>
</tr>
</table>

<details>
<summary><b>Why not just an API key?</b></summary>
<br />

| | API key | HelixID |
|---|---|---|
| **Who is calling?** | Whoever holds the string | An agent with its own DID |
| **What may it do?** | Whatever the key can | Only what its credential scopes |
| **Can anyone verify it?** | Only the issuer | Anyone, against open W3C standards |

</details>

**Also open source:** Mint Bridge, a blueprint for minting NFTs across chains, with a working Hedera integration as the reference.

## Proof of work

<p align="center">
  <img src="./assets/proof-of-work.svg" width="100%" alt="5,000+ certificates issued as NFT credentials at DgVerse. Partner onboarding 3 months → 1 month (−67%). Document turnaround 1+ month → 2 days (−93%). 2.5× productivity org-wide. $200K/month cloud cost saved." />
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

## Stack

Top to bottom, the way a request travels.

<p>
  <img src="./assets/stack/interface.svg" height="48" alt="Interface:" />
  <img src="https://skillicons.dev/icons?i=react,nextjs,ts,tailwind,graphql,apollo" height="48" alt="react, nextjs, ts, tailwind, graphql, apollo" />
  <br />
  <img src="./assets/stack/services.svg" height="48" alt="Services:" />
  <img src="https://skillicons.dev/icons?i=nodejs,express,java,spring,py" height="48" alt="nodejs, express, java, spring, py" />
  <br />
  <img src="./assets/stack/ai.svg" height="48" alt="AI and agents: LangChain, Agentic workflows, RAG, Tesseract OCR, NLP models, MCP" />
  <br />
  <img src="./assets/stack/data.svg" height="48" alt="Data and events:" />
  <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,prisma,kafka,rabbitmq" height="48" alt="postgres, mysql, mongodb, prisma, kafka, rabbitmq" />
  <br />
  <img src="./assets/stack/infra.svg" height="48" alt="Infra:" />
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,aws,azure,github,bitbucket" height="48" alt="docker, kubernetes, aws, azure, github, bitbucket" />
  <br />
  <img src="./assets/stack/trust.svg" height="48" alt="Trust: Hedera · HCS, W3C VCs, DIDs, Soulbound Tokens, OAuth 2.1 / OIDC, SPIFFE" />
</p>

<sub>Daily drivers: Claude Code · GitHub Copilot · Cursor</sub>

## How I work

- **Prove it small.** A working prototype with real numbers wins the argument a slide deck can't.
- **Build the seam, not the patch.** Factory patterns and config over one-off fixes, so the next format or partner is a plug-in.
- **Count it.** If I can't state the change in days, dollars or throughput, it isn't done.

<p align="center"><sub>India · IST · open to conversations on agent identity and platform architecture</sub></p>
