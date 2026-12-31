# Margin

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

Margin (trymargin.io) is an independent release gate for AI changes. It checks a model, prompt, tool or host change against a team's own eval cases and returns a signed verdict: holds up, got worse, or too close to call (not enough evidence). Margin sells no model, router or eval platform; it reads the eval tool a team already uses and can be called from coding agents via a remote MCP server, from CI via the open-source margin-referee CLI on PyPI, or from connected repositories as a pull-request check. It also offers migration checks for model retirements.

**Areas:** Company · AI · LLM Evaluation · Release Management · MCP · Model Migration · CI/CD · Developer Tools

## Margin on APIs.io

Everything profiled for Margin is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/trymargin-io/](https://apis.io/providers/trymargin-io/)** — or go straight to one of the APIs or properties below.

### APIs (3)

- [Margin MCP Server](https://apis.io/apis/trymargin-io/margin-mcp-server/) — Remote MCP server (JSON-RPC 2.0 over HTTP, POST /api/mcp) through which coding agents read Margin projects and ask for release verdicts on model, prompt,…
- [Margin OTLP Trace Ingest](https://apis.io/apis/trymargin-io/margin-otlp-ingest/) — OpenTelemetry (OTLP/HTTP) trace endpoint that receives model-call telemetry, for example from OpenRouter Broadcast, authenticated with a Bearer ingest key…
- [Margin API](https://apis.io/apis/trymargin-io/trymargin-io-api/) — Margin API as documented publicly. Contract generated from the documentation by API Evangelist (2026-12-31); not the provider's own document.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### JSON Schema (4)

The data models the API reads and writes.

- [GetApiMcpResponse](https://apis.io/schemas/trymargin-io/trymargin-io-get-api-mcp-response/)
- [PostApiIngestToolCostsRequest](https://apis.io/schemas/trymargin-io/trymargin-io-post-api-ingest-tool-costs-request/)
- [PostApiMcpRequest](https://apis.io/schemas/trymargin-io/trymargin-io-post-api-mcp-request/)
- [PostApiMcpResponse](https://apis.io/schemas/trymargin-io/trymargin-io-post-api-mcp-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Trymargin Io Context](https://apis.io/jsonld/trymargin-io/trymargin-io-context/)

#### Examples (1)

Example requests and responses.

- [Margin Mcp Descriptor](https://apis.io/examples/trymargin-io/trymargin-io-mcp-descriptor/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Margin API Rules](https://apis.io/rules/trymargin-io/trymargin-io-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Margin Authentication](https://apis.io/security/trymargin-io/trymargin-io-authentication/)
- [Margin Domain Security](https://apis.io/security/trymargin-io/trymargin-io-domain-security/)
- [Margin Trust Center](https://apis.io/security/trymargin-io/trymargin-io-trust-center/)
- [Margin Vulnerability Disclosure](https://apis.io/security/trymargin-io/trymargin-io-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Margin Scopes](https://apis.io/scopes/trymargin-io/trymargin-io-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Margin Plans Pricing](https://apis.io/plans/trymargin-io/trymargin-io-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Margin Rate Limits](https://apis.io/rate-limits/trymargin-io/trymargin-io-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://trymargin.io/)
- [Documentation](https://trymargin.io/docs)
- [Getting started](https://trymargin.io/start)
- [Pricing](https://trymargin.io/pricing)
- [Sign up](https://trymargin.io/start)
- [Changelog](https://trymargin.io/releases)
- [Blog](https://trymargin.io/essays)
- [Security](https://trymargin.io/security)
- [Terms of service](https://trymargin.io/terms)
- [Privacy policy](https://trymargin.io/privacy)
- [GitHub](https://github.com/trymargin)
- [Status](https://trymargin.io/status)

## API Evangelist rating

**Kin Score 68.2** — exemplar · rubric 0.42.1 · scored 2026-12-31

| Facet | Score |
|---|---|
| Discoverability | 78.3 |
| Contract quality | 51.3 |
| Contract governance | 79.1 |
| Operational transparency | 60.0 |
| Developer ergonomics | 64.4 |
| Access clarity | 65.5 |

**Agent readiness 42.2** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | full |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |

**Regulatory alignment 43.8** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/trymargin-io/](https://apis.io/providers/trymargin-io/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Margin: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/trymargin-io/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
