# Cumbuca

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Cumbuca is a Banco Central do Brasil-licensed Payment Institution that provides regulated "proxy" access to Brazil's Pix and Open Finance networks. Acting as a thin, transparent layer with a 1:1 mapping to the official Open Finance Brasil and Central Bank API specifications, it forwards cryptographically signed requests between client infrastructure and the regulated ecosystem so fintechs can build directly on the rails without holding their own license (zero lock-in via certificate swap when they obtain one). Capabilities span Pix payment initiation, Open Finance account and credit-data access, recurring payments, and SCR credit-information queries, with a 0ms median latency overhead and a 99.99% availability SLA. Founded in 2021 in Sao Paulo and backed by Lightspeed Venture Partners and Y Combinator, Cumbuca also ships an Open Finance Data MCP server, the Regulus regulatory AI assistant, public status pages, and the open-source Open Finance Playground developer guide built with Juspay.

**Areas:** Company · Fintech · Open Finance · Pix · Payments · Banking · Brazil · Open Banking · Financial Data · MCP

## Cumbuca on APIs.io

Everything profiled for Cumbuca is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/cumbuca/](https://apis.io/providers/cumbuca/)** — or go straight to one of the APIs or properties below.

### APIs (2)

- [Cumbuca API](https://apis.io/apis/cumbuca/cumbuca-api-2/) — Cumbuca provides regulated payment institution APIs for Pix and Open Finance in Brazil, documented on their developer portal.
- [Cumbuca API](https://apis.io/apis/cumbuca/cumbuca-api/) — Cumbuca API as documented publicly. Contract generated from the documentation by API Evangelist (2026-12-09); not the provider's own document.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [cumbuca-openfinance](https://apis.io/servers/cumbuca/cumbuca-openfinance/)

#### JSON Schema (6)

The data models the API reads and writes.

- [GetCardbinsCardbinsResponse](https://apis.io/schemas/cumbuca/cumbuca-get-cardbins-cardbins-response/)
- [PostCardAddRequest](https://apis.io/schemas/cumbuca/cumbuca-post-card-add-request/)
- [PostCardsBinrangeinfoResponse](https://apis.io/schemas/cumbuca/cumbuca-post-cards-binrangeinfo-response/)
- [PostOrdersRequest](https://apis.io/schemas/cumbuca/cumbuca-post-orders-request/)
- [PostRefundsResponse](https://apis.io/schemas/cumbuca/cumbuca-post-refunds-response/)
- [PostV1OffersListRequest](https://apis.io/schemas/cumbuca/cumbuca-post-v1-offers-list-request/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Cumbuca Context](https://apis.io/jsonld/cumbuca/cumbuca-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Cumbuca API Rules](https://apis.io/rules/cumbuca/cumbuca-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Cumbuca Authentication](https://apis.io/security/cumbuca/cumbuca-authentication/)
- [Cumbuca Domain Security](https://apis.io/security/cumbuca/cumbuca-domain-security/)
- [Cumbuca Vulnerability Disclosure](https://apis.io/security/cumbuca/cumbuca-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Cumbuca Scopes](https://apis.io/scopes/cumbuca/cumbuca-scopes/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://cumbuca.com/)
- [Documentation](https://juspay-2.gitbook.io/open-finance/pt)
- [Getting started](https://juspay.io/open-finance)
- [Support](https://cumbuca.com/contact/)
- [Blog](https://www.cumbuca.com/en/newsroom/)
- [Security](https://cumbuca.com/.well-known/security.txt)
- [Compliance](https://cumbuca.com/politica-de-seguranca-cibernetica/)
- [Terms of service](https://www.cumbuca.com/en/terms)
- [Privacy policy](https://cumbuca.com/privacy/)
- [Status](https://via.cumbuca.com/)

## API Evangelist rating

**Kin Score 27.4** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 58.3 |
| Contract quality | 0.0 |
| Contract governance | 18.2 |
| Operational transparency | 23.8 |
| Developer ergonomics | 40.5 |
| Access clarity | 19.1 |

**Agent readiness 27.8** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | — |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | served (partial credit) |

**Regulatory alignment 49.6** — Banking & Open Finance

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/cumbuca/](https://apis.io/providers/cumbuca/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Cumbuca: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/cumbuca/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
