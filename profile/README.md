<p align="center">
  <img src="./fpsot-logo.svg" alt="FPSOT emblem" width="160">
</p>

# FPSOT — Foundation for Public Sector Open Technology

> **Governments share common responsibilities. They shouldn't have to solve the same problems independently.**

**FPSOT develops open specifications and reusable public-sector capabilities so public institutions can build better digital services together.**

Across jurisdictions, public institutions repeatedly manage applications, registries, permits, decisions, fees, records, and compliance. Their legal requirements may differ, but many of the underlying data models, processes, and technical needs are shared.

FPSOT is an early-stage, open initiative working to make those common building blocks available for independent adoption, improvement, and implementation.

**[Website & specifications](https://fpsot.org/)** · **[En français](https://fpsot.org/fr/)** · **[GitHub repositories](https://github.com/orgs/fpsot-org/repositories)**

## What we build

| Area | Purpose |
| --- | --- |
| **Open specifications** | Clear, versioned requirements for data, APIs, security, interoperability, accessibility, and public-sector operations. |
| **Public Sector Capabilities (PSCs)** | Reusable models for functions shared by public institutions, such as registries, applications, decisions, and fees. |
| **Reference implementations** | Open components and examples that show how specifications can be implemented, without prescribing a single vendor or technology stack. |
| **Conformance and guidance** | Testing approaches, implementation guidance, and evidence that can make interoperability and procurement requirements independently verifiable. |

Our goal is **not** to make every government operate the same system. It is to share what can be shared, preserve what must remain jurisdiction-specific, and allow independent implementations.

## How the pieces fit together

```mermaid
flowchart TD
    A["Common public-sector needs"]
    B["Open specifications and shared domain models"]
    C["Processes, decision rules, and API contracts"]
    D["Public Sector Capabilities (PSCs)"]

    E["Reference implementations and examples"]
    F["Conformance tests and implementation guidance"]
    G["Jurisdiction-specific profiles and integrations"]

    H["Independent public-sector implementations"]

    A --> B
    B --> C
    C --> D

    D --> E
    D --> F
    D --> G

    E --> H
    F --> H
    G --> H

    classDef primary fill:#164e63,color:#ffffff,stroke:#0891b2,stroke-width:2px
    classDef supporting fill:#f0f9ff,color:#164e63,stroke:#7dd3fc
    classDef outcome fill:#166534,color:#ffffff,stroke:#22c55e,stroke-width:2px

    class A,B,C,D primary
    class E,F,G supporting
    class H outcome
```

Specifications should be implementable without dependence on FPSOT software. Reference implementations demonstrate one way to meet the contracts; jurisdiction profiles capture legal and administrative differences without unnecessarily duplicating common mechanics.

## Explore the work

| Starting point | What it covers |
| --- | --- |
| [**Registry**](https://fpsot.org/registry/) · [Source](https://github.com/fpsot-org/fpsot-spec-registry) | Filings, historical state, ownership, entitlements, visibility, and jurisdiction profiles. |
| [**Decisions**](https://fpsot.org/decisions/) · [Source](https://github.com/fpsot-org/fpsot-spec-decisions) | Decision records, rule versions, reasons, human review, and engine-independent contracts. |
| [**Applications**](https://fpsot.org/applications/) · [Source](https://github.com/fpsot-org/fpsot-spec-applications) | Forms, submissions, receipts, requests for information, and applicant status. |
| [**Fees**](https://fpsot.org/fees/) · [Source](https://github.com/fpsot-org/fpsot-spec-fees) | Fee schedules, quotes, payment boundaries, receipts, refunds, and reconciliation. |
| [**Appointments**](https://fpsot.org/appointments/) | Bookings, schedules, queues, and virtual waiting rooms. |
| [**Case**](https://fpsot.org/case/) | Case ownership, evidence, deadlines, hearings, and reviews. |
| [**All published specifications**](https://fpsot.org/) | The broader technical and operational foundation (25 specifications as of December 8, 2026). |

**Status note:** Published specifications are not, by themselves, evidence of production deployments or certification. Check each repository and published version for its current scope and maturity.

## Principles

- **Open and independently implementable.** Specifications and interfaces should be reusable by different public organizations, vendors, and open-source communities.
- **Interoperable by design.** Favor established standards, explicit contracts, portable data, and verifiable behavior.
- **Shared where possible, local where necessary.** Keep common mechanics separate from legal, jurisdictional, and institutional requirements.
- **Vendor-neutral.** Conformance should depend on evidence, not on purchasing software from a particular provider.
- **Secure, accessible, and multilingual.** These are design concerns from the beginning, not optional enhancements.
- **Governed in the open.** Make proposals, decisions, versions, and contributions inspectable wherever practical.

## Get involved

You don't have to write code to contribute. Public servants, domain specialists, legal and procurement experts, designers, accessibility specialists, security reviewers, and developers all have useful expertise to offer.

1. **Explore** the [specification catalog](https://fpsot.org/) and the [repositories](https://github.com/orgs/fpsot-org/repositories).
2. **Discuss** a gap, use case, or proposed change in the relevant repository's issues, or [start a general conversation](https://github.com/fpsot-org/.github/issues).
3. **Contribute** corrections, examples, requirements, implementation feedback, or code through a pull request.
4. **Collaborate** on realistic public-sector use cases, jurisdiction profiles, and independent conformance approaches.

FPSOT is developing in the open. Its governance, organizational arrangements, and adoption evidence should be evaluated from the public material available at the time of use.

---

**Build on what we share. Adapt what makes your institution unique.**

[**fpsot.org**](https://fpsot.org/) · [**Version française**](https://fpsot.org/fr/) · [**GitHub organization**](https://github.com/fpsot-org)
