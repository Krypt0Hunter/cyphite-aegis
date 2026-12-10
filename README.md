<h1 align="center">CYPHITE AEGIS</h1>

<p align="center">
  <strong>Application security, third-party risk and exposure management, in one platform.</strong><br>
  Intelligent cyber defence: AI agents do the groundwork, your analysts make the call.
</p>

<p align="center">
  <a href="https://products.cyphite.com/aegis#demo"><img alt="Request a demo" src="https://img.shields.io/badge/demo-request%20a%20walkthrough-2850f8"></a>
  <img alt="Source: proprietary" src="https://img.shields.io/badge/source-proprietary-555">
  <img alt="Deployment: self-hosted" src="https://img.shields.io/badge/deployment-self--hosted-0ca30c">
</p>

> **This repository is a product showcase.** It explains what AEGIS does and shows it running.
> It contains **no source code**: AEGIS is proprietary software by [CYPHITE](https://cyphite.com),
> available to organisations under a commercial licence. See [LICENSE](LICENSE).

![AEGIS security overview](docs/screenshots/overview.png)

## What AEGIS is

AEGIS brings code and mobile scanning, threat modelling, vendor risk, policy gap analysis, attack
surface monitoring and safe attack simulation into one workspace. Every finding lands in **one
de-duplicated queue with an owner and a fix deadline**, tracked against your SLA.

**Built for** security teams that run several point tools and spend their week reconciling them.

| Instead of… | With AEGIS |
| --- | --- |
| Twelve consoles and a spreadsheet to merge them | One queue: findings from every module, de-duplicated, each with a severity, an owner and a deadline |
| Questionnaires, gap analyses and threat models written from scratch | Drafted by the platform's AI agents, reviewed and approved by your analysts |
| A platform that dictates your stack | Connectors to the tools you run, and the AI provider you choose, including a model on your own servers |

## Modules

| Area | Module | What it does |
| --- | --- | --- |
| **Overview** | Agent hub | Home screen with the findings that need attention and the modules each person can open |
| | Unified dashboard | Findings from every module, de-duplicated and tracked against SLA, with build-over-build comparison |
| | Security assistant | Answers questions grounded in your own policies and documents |
| **Governance and risk** | Vendor risk | Questionnaire review, external reconnaissance, evidence checks, a report and stakeholder sign-off |
| | Policy generator | Gap analysis against ISO 27001, SOC 2, NIST CSF and RBI/SEBI requirements, then a drafted fix |
| | Vulnerability management | Imports any scanner export, re-scores each finding by exploitability, explains regulatory impact and writes the fix |
| **Application security** | Code scanner | SAST, dependencies (SCA), SBOM, secrets and cryptography inventory across many repositories, with exploit chains and fix pull requests |
| | Mobile SAST | Static analysis of Android (APK, AAB) and iOS (IPA) builds by several engines, with AI false-positive triage |
| | Mobile DAST | Dynamic testing of mobile apps on real devices |
| | Threat modelling | STRIDE threats with DREAD scores from design documents, diagrams, API specs or builds |
| **Exposure management** | Attack surface | Discovers and validates internet-facing assets, rates their exposure and watches for digital risk |
| | Attack simulation | Read-only checks of internet-facing controls, mapped to MITRE ATT&CK and OWASP, **against authorised targets only** |

## How it works

```mermaid
flowchart LR
    subgraph In["What you give it"]
        direction TB
        I1["Repositories &<br/>mobile builds"]
        I2["Design docs &<br/>API specs"]
        I3["Vendor questionnaires<br/>& policies"]
        I4["Scanner exports"]
        I5["Your internet-facing<br/>domains (authorised)"]
    end
    subgraph AE["CYPHITE AEGIS (self-hosted)"]
        direction TB
        M["Modules +<br/>scanning engines"]
        AI["AI agents<br/>(your chosen provider)"]
        H["Analyst review<br/>& approval"]
        Q[("One de-duplicated<br/>findings queue<br/>owner · severity · SLA")]
    end
    subgraph Out["What you get"]
        direction TB
        O1["Fix pull requests"]
        O2["Reports & sign-offs"]
        O3["Notifications"]
        O4["Posture over time"]
    end
    I1 & I2 & I3 & I4 & I5 --> M
    M <--> AI
    M --> H --> Q
    Q --> O1 & O2 & O3 & O4
```

- **AI drafts, people decide.** Agents tier vendors, draft policies, triage findings and propose
  fixes; analysts review and approve the decisions that matter.
- **Safe by design.** Attack simulation is read-only and runs only against targets you have proved
  you own; every run is recorded with its authorisation.
- **Your data stays with you.** Self-hosted with Docker on your servers or your cloud account.
  Connector secrets are write-only: the platform reports whether a key is set, never its value.
- **Licensed per module and role.** Enable only the modules you need and grant each one to the
  roles that use it.

## Screens

| | |
| --- | --- |
| ![Unified dashboard](docs/screenshots/unified-dashboard.png) **Unified dashboard**: risk score, open and closed findings, SLA breaches, posture trend and time to fix by severity. | ![Vendor risk](docs/screenshots/vendor-risk.png) **Vendor risk**: each assessment moves from AI risk tiering through questionnaire, scoring and external verification to sign-off. |
| ![Attack surface](docs/screenshots/attack-surface.png) **Attack surface**: collection health, validators, schedules and provider status for continuous external exposure management. | ![Vulnerability management](docs/screenshots/vulnerability-management.png) **Vulnerability management**: drop in any scanner export; AEGIS maps the columns, re-scores, adds regulatory context and writes the fix. |
| ![Sign-in](docs/screenshots/sign-in.png) **Sign-in**: role-based access across eight roles. | |

*Every screenshot comes from a fictional company created for demonstrations. No customer data
appears anywhere in this repository.*

## Integrations

| Category | Tools |
| --- | --- |
| AI provider (one active at a time) | Anthropic, OpenAI-compatible APIs, Google Vertex AI, Ollama (self-hosted models) |
| Source control | GitHub, GitHub Enterprise Server |
| Mobile testing | MobSF, Ostorlab |
| Vulnerability management | Tenable |
| Notifications | Slack, webhooks |
| Threat intelligence | Shodan, Censys, VirusTotal, GreyNoise, AbuseIPDB, Netlas, VulnCheck, urlscan.io, AlienVault OTX, Have I Been Pwned, Tavily |

## Roles

Admin · CISO · GRC · Developer · SRE · Security assurance · SOC · Viewer. Each module is granted to
the roles that use it.

## Frameworks

ISO 27001 · SOC 2 · NIST CSF · RBI · SEBI · MITRE ATT&CK · OWASP · STRIDE / DREAD

## Roadmap

- GitLab and Bitbucket
- Jira and ServiceNow ticketing
- Splunk and Microsoft Sentinel
- Microsoft Teams notifications
- SAML and OIDC single sign-on
- Installable compliance packs per regulator

## See it running

- **Request a demo:** [products.cyphite.com/aegis](https://products.cyphite.com/aegis#demo)
- **Email:** [contact@cyphite.com](mailto:contact@cyphite.com)
- **Also from CYPHITE:** [OneView](https://github.com/Krypt0Hunter/cyphite-oneview), the command
  centre that measures and reports the whole security programme.

## Licence

© 2026 CYPHITE. All rights reserved. This repository contains documentation and screenshots only;
no licence is granted to copy, reproduce or build on AEGIS. See [LICENSE](LICENSE).
