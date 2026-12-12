# OpenPrescribing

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

OpenPrescribing.net is an open-data service built and operated by the Bennett Institute for Applied Data Science at the University of Oxford. It turns the English Prescribing Dataset published monthly by the NHS Business Services Authority into public dashboards, prescribing-safety measures, and a free RESTful API covering primary-care GP prescribing across England. The API exposes spending, quantity and item counts by BNF code and by NHS organisation (practice, PCN, Sub-ICB Location, ICB, Regional Team), standardised prescribing measures, drug-tariff and price-per-unit data, and organisation reference/boundary lookups, all returned as JSON, CSV or GeoJSON. Home market is the United Kingdom (England prescribing data). It is an independent academic analytics platform layered on NHS open data, not an NHS FHIR clinical system; there is no OAuth, no SMART-on-FHIR, and currently no registration or API key is required.

**Areas:** Healthcare · United Kingdom · NHS · Prescribing · Pharmacy · Open Data · Primary Care · Public Health · Analytics

## OpenPrescribing on APIs.io

Everything profiled for OpenPrescribing is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/openprescribing/](https://apis.io/providers/openprescribing/)** — or go straight to one of the APIs or properties below.

### APIs (5)

- [OpenPrescribing Information API](https://apis.io/apis/openprescribing/openprescribing-information-api/) — Reference-data lookups for the prescribing dataset — search BNF sections, chemicals and presentations by name or code; look up NHS organisations (Sub-ICB…
- [OpenPrescribing Measures API](https://apis.io/apis/openprescribing/openprescribing-measures-api/) — Standardised NHS prescribing-quality and safety measures (numerators, denominators and calculated values) at national, Regional Team, ICB, Sub-ICB Location,…
- [OpenPrescribing Reference API](https://apis.io/apis/openprescribing/openprescribing-reference-api/) — BNF code, organisation code and organisation-location reference lookups.
- [OpenPrescribing Spending API](https://apis.io/apis/openprescribing/openprescribing-spending-api/) — Retrieve total prescribing spending, quantity and items across the last five years of the English Prescribing Dataset — by BNF code (section, chemical or…
- [OpenPrescribing Tariff API](https://apis.io/apis/openprescribing/openprescribing-tariff-api/) — Drug-tariff prices and price-per-unit / ghost-generic savings data.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [openprescribing](https://apis.io/servers/openprescribing/openprescribing/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [OpenPrescribing Agentic Access](https://apis.io/agentic-access/openprescribing/openprescribing-agentic-access/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Openprescribing Context](https://apis.io/jsonld/openprescribing/openprescribing-context/)

#### Collections (1)

Postman and Open Collection request collections.

- [OpenPrescribing API](https://apis.io/collections/openprescribing/open-openprescribing/)

#### Overlays (5)

OpenAPI overlays, including conversational phrasing for each operation.

- [OpenPrescribing Measures Api Certification Overlay](https://apis.io/overlays/openprescribing/openprescribing-measures-api-certification-overlay/)
- [OpenPrescribing Openapi Overlay](https://apis.io/overlays/openprescribing/openprescribing-openapi-overlay/)
- [OpenPrescribing Reference Api Certification Overlay](https://apis.io/overlays/openprescribing/openprescribing-reference-api-certification-overlay/)
- [OpenPrescribing Spending Api Certification Overlay](https://apis.io/overlays/openprescribing/openprescribing-spending-api-certification-overlay/)
- [OpenPrescribing Tariff Api Certification Overlay](https://apis.io/overlays/openprescribing/openprescribing-tariff-api-certification-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [OpenPrescribing API Rules](https://apis.io/rules/openprescribing/openprescribing-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [OpenPrescribing Authentication](https://apis.io/security/openprescribing/openprescribing-authentication/)
- [OpenPrescribing Domain Security](https://apis.io/security/openprescribing/openprescribing-domain-security/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://openprescribing.net/)
- [Documentation](https://openprescribing.net/api/)
- [Getting started](https://openprescribing.net/api/)
- [API reference](https://openprescribing.net/api/)
- [Support](https://openprescribing.net/faq/)
- [Blog](https://www.bennett.ox.ac.uk/openprescribing/blog/)
- [GitHub](https://github.com/bennettoxford)

## API Evangelist rating

**Kin Score 33.3** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 51.7 |
| Contract governance | 18.2 |
| Operational transparency | 4.8 |
| Developer ergonomics | 58.9 |
| Access clarity | 0.0 |

**Agent readiness 28.8** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 8.6** — Health

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/openprescribing/](https://apis.io/providers/openprescribing/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for OpenPrescribing: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/openprescribing/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
