# Bob Exploration & Research

A centralized repository containing architectural blueprints, regional deployment models, data flow specifications, and Bob Shell guides.

---

## Repository Structure

```
.
├── bob-deployments/
│   ├── europe.html                        # Europe Regional Deployment Data Flow
│   ├── japan.html                         # Japan Regional Deployment Data Flow
│   ├── us.html                            # US Regional Deployment Data Flow
│   └── IBM Bob Data Flows.PDF             # Comprehensive Regional Data Flow Spec
├── bob-ppz-deployments/
│   ├── bob-for-z.html                     # Bob for Z Architecture (SaaS & On-Premises)
│   └── Bob for Z Architecture Data Flow.PDF
└── bob-shell/
    ├── bob-headless-cicd-example.html     # Headless CI/CD & Automation Guide
    ├── bob-shell-guide.html               # Bob Shell CLI Setup & Usage Guide
    └── bob-shell-vs-ide-comparison.html   # Feature Comparison: Bob Shell vs Bob IDE
```

---

## Modules Overview

### 1. Bob Deployments (`bob-deployments/`)
Interactive architecture diagrams and detailed data flows for regional deployments across:
- **US Region** (`us.html`): High-availability deployment architecture and telemetry boundaries.
- **Europe Region** (`europe.html`): EU Cloud / GDPR-aligned deployment topology.
- **Japan Region** (`japan.html`): AP/Japan regional data residency and inference pathways.
- **Data Flow PDF** (`IBM Bob Data Flows.PDF`): Complete data lifecycle and network boundary documentation.

### 2. Bob for Z Deployments (`bob-ppz-deployments/`)
Architecture and data flow specifications for mainframe modernization and development with Bob:
- **SaaS & On-Premises Topologies** (`bob-for-z.html`): Detailed component breakdown covering Z Bridge, Wazi/Z Open Editor integration, secure tunneling, and on-premises inference options.
- **Data Flow Blueprint** (`Bob for Z Architecture Data Flow.PDF`): Visual flow for mainframe operations, security controls, and credential management.

### 3. Bob Shell (`bob-shell/`)
Resources for working with Bob in terminal, headless, and automated environments:
- **Bob Shell Guide** (`bob-shell-guide.html`): CLI commands, interactive session features, mode switching, and tool capabilities.
- **Bob Shell vs. IDE** (`bob-shell-vs-ide-comparison.html`): Side-by-side comparison matrix covering capabilities, workflows, and resource footprint.
- **CI/CD & Headless Automation** (`bob-headless-cicd-example.html`): Pipeline integration examples (GitHub Actions, GitLab CI, Jenkins) using Bob in headless non-interactive mode.

---

## Viewing the Interactive HTML Guides
All `.html` files in this repository are self-contained interactive visualizers. Open any file directly in a modern web browser to view the diagrams and documentation.
