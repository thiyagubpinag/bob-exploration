# Bob Exploration & Research

A centralized technical repository containing architectural blueprints, regional deployment models, data flow specifications, Bob for Z mainframe integration architecture, and Bob Shell CLI & headless CI/CD automation guides.

---

## Table of Contents
1. [Repository Structure](#repository-structure)
2. [Bob Enterprise Regional Deployments](#bob-enterprise-regional-deployments)
   - [Regional Topologies Comparison](#regional-topologies-comparison)
   - [End-to-End Request Data Flow Lifecycle](#end-to-end-request-data-flow-lifecycle)
   - [Core Infrastructure Components](#core-infrastructure-components)
3. [IBM Bob Premium Package for Z (PPZ) Architecture](#ibm-bob-premium-package-for-z-ppz-architecture)
   - [SaaS vs. On-Premises Mainframe Topologies](#saas-vs-on-premises-mainframe-topologies)
   - [Core Z Components & Roles](#core-z-components--roles)
4. [Bob Shell vs. Bob IDE Comparison](#bob-shell-vs-bob-ide-comparison)
   - [Architecture & Execution Model Matrix](#architecture--execution-model-matrix)
   - [Ideal Workflows & Personas](#ideal-workflows--personas)
5. [Headless CI/CD & Security Automation](#headless-cicd--security-automation)
   - [The Authoring vs. Runtime Paradigm](#the-authoring-vs-runtime-paradigm)
   - [Sample CI/CD Pipeline Implementation](#sample-cicd-pipeline-implementation)
6. [Security & Product FAQs](#security--product-faqs)
7. [Interactive Visualizers](#interactive-visualizers)

---

## Repository Structure

```
.
├── .gitignore
├── README.md
├── bob-deployments/
│   ├── us.html                            # United States Regional Deployment Data Flow
│   ├── europe.html                        # Europe Regional Deployment Data Flow
│   ├── japan.html                         # Japan Regional Deployment Data Flow
│   └── IBM Bob Data Flows.PDF             # Comprehensive Regional Data Flow Spec
├── bob-ppz-deployments/
│   ├── bob-for-z.html                     # Bob for Z Architecture (SaaS & On-Premises)
│   └── Bob for Z Architecture Data Flow.PDF
├── bob-shell/
│   ├── bob-shell-guide.html               # Bob Shell CLI Setup & Usage Guide
│   ├── bob-shell-vs-ide-comparison.html   # Detailed Matrix: Bob Shell vs. Bob IDE
│   └── bob-headless-cicd-example.html     # Headless CI/CD & Automated Security Auditor
└── faq/
    ├── bob-real-world-use-cases.html             # Real-World Enterprise Use Cases & Solutions
    ├── bob-pr-policy-governance.html             # PR Policy Enforcement & Enterprise Fleet Governance
    ├── bob-security-faq-search.html              # Interactive Offline Security FAQ Search Engine
    ├── bob-security-faq-explained.html           # Plain-English Security FAQ Explanations & Examples
    ├── ibm-bob-faq-search.html                   # Interactive Offline Search for the IBM Bob Internal FAQ
    ├── ibm-bob-faq-explained.html                # Visual, Plain-English Walkthrough of the IBM Bob Internal FAQ
    ├── Bob Security FAQ for Sales-Approved.XLSX  # Sales-Approved Security & Compliance FAQ (Source)
    └── IBM Bob FAQ.PDF                           # Comprehensive Product & Architecture FAQ
```

---

## Bob Enterprise Regional Deployments

The `bob-deployments/` module documents the multi-cloud SaaS architecture across IBM Cloud and Amazon Web Services (AWS) regions, highlighting strict data residency, latency optimization, and distributed database replication.

### Regional Topologies Comparison

| Dimension | United States (`us.html`) | Europe (`europe.html`) | Japan (`japan.html`) |
| :--- | :--- | :--- | :--- |
| **Backend Services** | IBM Cloud `us-east` | IBM Cloud `eu-de` (Frankfurt) | IBM Cloud `jp-tok` (Tokyo) |
| **LLM Inference (AWS Bedrock)** | AWS `us-east-1`, `us-west-1` | Regional Endpoint routing across 6 EU regions (`eu-central-1`, `eu-north-1`, `eu-south-1`, `eu-south-2`, `eu-west-1`, `eu-west-3`) | AWS `ap-northeast-1` (Tokyo), `ap-northeast-3` (Osaka) |
| **Admin Database** | Single Master (`us-east`) | Master in `us-east`, Read Replica in `eu-gb` (London) | Master in `us-east`, Read Replica in `jp-tok` (Tokyo) |
| **Replication Model** | None required | Bi-directional sync between Master (`us-east`) and Read Replica (`eu-gb`) | Bi-directional sync between Master (`us-east`) and Read Replica (`jp-tok`) |
| **Data Boundary Benefit** | Lowest intra-cloud latency | Strict EU GDPR compliance with multi-region failover | Low-latency local authorization without trans-Pacific network hops |

### End-to-End Request Data Flow Lifecycle

When a developer submits a prompt in Bob IDE or Bob Shell, the request traverses the following 7-step sequence:

```
[Developer Client] (Bob IDE / Bob Shell)
       │
       ▼ (Step 1: Sign in)
   [ AuthN ] ─────────────────────────► [ AuthZ ] (Step 2: Check Permissions)
                                             │
                                             ▼
                                  [ Admin DB / Read Replica ]
                                             │
       ┌─────────────────────────────────────┘
       ▼ (Step 3: Send Prompt with Token)
[ Bob Model Gateway ]
       │
       ├─► [ Admin DB / Read Replica ] (Step 4: Check Policy)
       ├─► [ Redis Cache ]             (Step 4: Rate limits & fast state)
       │
       ├─► [ Bob Inference ] (IBM Cloud)  ──┐
       │                                   ├─► (Step 5: Call LLM & Stream Response)
       └─► [ Amazon Bedrock ] (AWS)       ──┘
       │
       ▼ (Step 6: Record Usage)
   [ Metering ] ──► [ Redis Counters ] & [ IBM Cloud Object Storage (COS) ]
       │
       ▼ (Step 7: Background DB Sync)
[ Admin DB Master (us-east) ] ◄──────► [ Read Replica (Local Region) ]
```

### Core Infrastructure Components

- **Bob IDE & Bob Shell**: Client interfaces utilizing identical backend API protocols and authentication paths.
- **AuthN / AuthZ**: Decoupled authentication (token verification) and authorization (tier policies, organization access control, model allowances).
- **Admin DB**: Source of truth for enterprise configuration, plans, model access lists, and seat allocation.
- **Bob Model Gateway**: Intelligent load-balancing proxy routing inference traffic between IBM Inference and Amazon Bedrock based on latency, model availability, and organization policy.
- **Redis Cache**: Sub-millisecond store for dynamic rate limiting, token throttling, and active session telemetry.
- **Metering & IBM COS**: Usage aggregation pipeline persisting durable transaction logs to Cloud Object Storage for auditability and chargeback.

---

## IBM Bob Premium Package for Z (PPZ) Architecture

The `bob-ppz-deployments/` module details mainframe modernization and developer productivity tooling for z/OS applications (COBOL, PL/I, HLASM, JCL, Rexx, DB2 for z/OS).

### SaaS vs. On-Premises Mainframe Topologies

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                             SaaS Deployment Model                                │
│                                                                                  │
│   [ Developer Workstation ]                                                      │
│     • Bob IDE / Bob Shell                                                        │
│     • IBM Wazi / Z Open Editor                                                   │
│     • Z Bridge Local Daemon                                                      │
│              │                                                                   │
│              ├──────────────────────► [ IBM Cloud / SaaS Model Gateway ]        │
│              │                          • Foundation Models (watsonx / Bedrock)  │
│              │                                                                   │
│              ▼ (Secure SSH / TLS Tunnel)                                         │
│   [ Customer Mainframe (z/OS) ]                                                 │
│     • z/OS Management Facility (z/OSMF)                                          │
│     • Remote Systems Explorer (RSE API)                                          │
│     • DBB / Git User Builds                                                      │
└──────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────────┐
│                          On-Premises / Air-Gapped Model                          │
│                                                                                  │
│   [ Developer Workstation ] ──► [ Internal Gateway / Z Bridge Hub ]              │
│                                       │                                          │
│                                       ├─► [ On-Premises watsonx / Granite LLM ]  │
│                                       │                                          │
│                                       └─► [ Dedicated z/OS LPARs ]               │
└──────────────────────────────────────────────────────────────────────────────────┘
```

### Core Z Components & Roles

1. **Z Open Editor / Wazi Language Server**: Parses COBOL/PL/I copybooks, identifies data divisions, constructs symbol graphs, and delivers semantic LSP telemetry to the AI engine.
2. **Z Bridge**: Mediates bi-directional communication between Bob's agentic tools and mainframe interfaces (z/OSMF, RSE API, Zowe CLI).
3. **Z Code Scan & Optimize**: Analyzes cyclomatic complexity, Halstead metrics, unreferenced paragraphs, and Dead Store anomalies directly from the IDE.
4. **Mainframe User Builds**: Triggers dependency-based compilation (IBM Dependency Based Build - DBB) on z/OS and parses SYSOUT/spool diagnostics back into the Bob chat context.

---

## Bob Shell vs. Bob IDE Comparison

The `bob-shell/` module explores the differences between the graphical interactive development workbench (Bob IDE) and the headless command-line execution engine (Bob Shell).

### Architecture & Execution Model Matrix

| Feature / Dimension | Bob IDE (GUI) | Bob Shell (`bob run` / CLI) |
| :--- | :--- | :--- |
| **Execution Environment** | Desktop workstation with X11/Wayland/macOS window server | Any terminal, headless server, Docker container, or CI/CD runner |
| **User Interaction** | Chat panels, visual diff viewers, interactive prompts | Streamed CLI logs, STDIN/STDOUT piping, non-interactive batch flags |
| **Resource Footprint** | Heavy (V8/Chromium UI, GUI rendering engine, memory ~1-2 GB) | Minimal (~100-250 MB RAM, fast startup, zero graphical dependencies) |
| **Skill & Mode Authoring** | **Primary Authoring Environment**: Write prompts, test skills, verify DOM/diffs visually | **Execution Engine**: Consumes `.bob/skills/`, `.bob/custom_modes.yaml` without modification |
| **CI/CD Compatibility** | Not designed for automated pipelines (requires display) | Native CI/CD integration (`--non-interactive`, structured JSON output) |
| **Extensibility** | Visual extension marketplace, webview panels, rich UI widgets | Unix composability (`grep`, `jq`, shell scripts, GitHub Actions) |

### Ideal Workflows & Personas

- **Use Bob IDE for**:
  - Interactive exploration, refactoring, and multi-file code authoring.
  - Designing and testing custom skills (`SKILL.md`) with visual inspection.
  - Pair-programming with real-time feedback loops.
- **Use Bob Shell for**:
  - Automated PR security audits, linting, and compliance gates.
  - Headless batch migrations (e.g., mass Java upgrade recipes, OpenRewrite execution).
  - Terminal-centric developers using Neovim, Emacs, or SSH remote sessions.

---

## Headless CI/CD & Security Automation

### The Authoring vs. Runtime Paradigm

A common pattern is:
1. **Author & Test**: Developers write and refine custom skills (e.g., `security-audit`, `compliance-check`) inside **Bob IDE**.
2. **Commit**: The `.bob/skills/` directory is committed directly into source control.
3. **Execute**: The CI/CD runner uses **Bob Shell (`bob run`)** to execute the skill automatically on every Pull Request.

```
┌──────────────────┐       git push       ┌──────────────────┐       Pull Request       ┌──────────────────┐
│  Author in       │ ───────────────────► │  Git Repository  │ ───────────────────────► │  Bob Shell in    │
│  Bob IDE (GUI)   │                      │  (.bob/skills/)  │                          │  CI/CD Runner    │
└──────────────────┘                      └──────────────────┘                          └──────────────────┘
```

### Sample CI/CD Pipeline Implementation

Below is a production-ready GitHub Actions workflow utilizing Bob Shell in headless mode:

```yaml
name: Bob Headless Security & Quality Gate

on:
  pull_request:
    branches: [ main, release/* ]

jobs:
  bob-security-audit:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Setup Node.js & Bob CLI
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install Bob Shell CLI
        run: npm install -g @ibm/bob-cli

      - name: Execute Headless Security Audit
        env:
          BOB_API_KEY: ${{ secrets.BOB_API_KEY }}
          BOB_REGION: us-east
        run: |
          bob run \
            --mode agent \
            --skill vulnerabilities-remediation \
            --prompt "Analyze git diff against origin/main for hardcoded credentials, injection vulnerabilities, and dependency CVEs. Output results as JSON." \
            --output-format json \
            --non-interactive > audit-results.json

      - name: Parse & Gate on Critical Findings
        run: |
          CRITICAL_COUNT=$(jq '.findings[] | select(.severity=="CRITICAL") | length' audit-results.json)
          if [ "$CRITICAL_COUNT" -gt 0 ]; then
            echo "::error::Bob Security Gate failed: $CRITICAL_COUNT Critical findings detected."
            exit 1
          fi
          echo "Bob Security Gate passed successfully."
```

---

## Security & Product FAQs

The `faq/` directory contains verified documentation, interactive offline tools, and sales-approved responses regarding security, compliance, data handling, and product capabilities:
- **[`faq/bob-real-world-use-cases.html`](faq/bob-real-world-use-cases.html)**: Comprehensive breakdown of modern enterprise challenges (legacy modernization, air-gapped data sovereignty, CI/CD automated validation) and real-world banking/healthcare solutions.
- **[`faq/bob-pr-policy-governance.html`](faq/bob-pr-policy-governance.html)**: Deep-dive into automated PR summaries, central MDM/GPO enterprise policies (`policy.json`), non-overridable security meta-rules, and immutable `EnforcedHooks`.
- **[`faq/bob-security-faq-search.html`](faq/bob-security-faq-search.html)**: Fast, fully offline, searchable knowledge base covering all 236 sales-approved IBM Bob security, privacy, and compliance FAQs.
- **[`faq/bob-security-faq-explained.html`](faq/bob-security-faq-explained.html)**: Plain-English explanations and real-world analogies for all approved security Q&As.
- **[`faq/ibm-bob-faq-search.html`](faq/ibm-bob-faq-search.html)**: Offline searchable version of `IBM Bob FAQ.PDF` (on-prem, Desktop, Premium Packages, positioning), each answer with a plain-English summary and example.
- **[`faq/ibm-bob-faq-explained.html`](faq/ibm-bob-faq-explained.html)**: Visual overview of `IBM Bob FAQ.PDF` with key dates, deployment comparison, package comparison and click-to-open explanations.
- **`Bob Security FAQ for Sales-Approved.XLSX`**: Master spreadsheet of enterprise security questions covering telemetry, model training boundaries, zero data retention (ZDR), encryption standards, and SOC2/ISO certifications.
- **`IBM Bob FAQ.PDF`**: Comprehensive guide covering deployment models, platform requirements, LLM integrations, and developer workflows.

---

## Interactive Visualizers

To view the interactive diagrams, state machine flows, and comparison matrices:
1. Clone this repository:
   ```bash
   git clone https://github.com/thiyagubpinag/bob-exploration.git
   cd bob-exploration
   ```
2. Open any visualization in your preferred browser:
   - **Regional Deployments**: [`bob-deployments/us.html`](bob-deployments/us.html), [`bob-deployments/europe.html`](bob-deployments/europe.html), [`bob-deployments/japan.html`](bob-deployments/japan.html)
   - **Bob for Z Architecture**: [`bob-ppz-deployments/bob-for-z.html`](bob-ppz-deployments/bob-for-z.html)
   - **Bob Shell Guides**: [`bob-shell/bob-shell-guide.html`](bob-shell/bob-shell-guide.html), [`bob-shell/bob-shell-vs-ide-comparison.html`](bob-shell/bob-shell-vs-ide-comparison.html), [`bob-shell/bob-headless-cicd-example.html`](bob-shell/bob-headless-cicd-example.html)
   - **Governance & FAQ Visualizers**: [`faq/bob-real-world-use-cases.html`](faq/bob-real-world-use-cases.html), [`faq/bob-pr-policy-governance.html`](faq/bob-pr-policy-governance.html), [`faq/bob-security-faq-search.html`](faq/bob-security-faq-search.html), [`faq/bob-security-faq-explained.html`](faq/bob-security-faq-explained.html), [`faq/ibm-bob-faq-search.html`](faq/ibm-bob-faq-search.html), [`faq/ibm-bob-faq-explained.html`](faq/ibm-bob-faq-explained.html)
