# SkuWeft

**Status: candidate shared capability. Product implementation and release readiness are deferred.**

SkuWeft is a proposed home for reusable commerce-catalog enrichment components: SKU and product-entity identity, multimodal product attributes, taxonomy-mapping primitives, listing-quality signals, and visual product retrieval from seller-provided media.

**Distribution principle: PACKAGE/EXTEND first.** Prefer versioned libraries, SDKs, adapters, and stable contracts embedded in consumer-owned workflows. A standalone hosted service is out of scope unless real consumers demonstrate a separate deployment or versioning requirement.

This repository is currently a prepared engineering foundation. It does not implement catalog extraction, SKU matching, taxonomy mapping, ranking, inventory decisions, listing publication, or visual retrieval. No confirmed consumer adoption, production dataset, benchmark, or external catalog integration is connected.

## Proposed capability boundary

Potential reusable capabilities include:

- Product and SKU identity-matching primitives with explicit ambiguity and confidence handling.
- Structured and multimodal attribute representations with source provenance.
- Taxonomy-mapping primitives that allow each consumer to retain its own taxonomy.
- Listing-quality signals and evidence records, without taking over publication decisions.
- Visual product retrieval primitives for authorized seller-provided images, video, voice, or text.

These are candidate capabilities, not implemented features or performance claims.

## Ownership and consumer boundaries

Consumers retain ownership of their domain-specific:

- Taxonomy and category hierarchy.
- Ranking, recommendations, and search policy.
- Inventory, availability, pricing, and transaction decisions.
- Listing approval, publication, and seller workflows.
- Tenant policy, retention, and customer-facing product behavior.

SkuWeft may provide reusable identity/enrichment primitives and traceable evidence. It must not silently become the decision-maker for a consumer's commerce domain. Planning mappings to other repositories are not confirmed integrations or adoption.

## Readiness gates

Implementation and release remain deferred until the following evidence exists:

1. A named canonical maintainer and explicit support commitment.
2. At least two confirmed consumers with maintainer-backed requirements; planning references do not count.
3. Stable, versioned APIs and schemas, supported runtimes, dependency policy, compatibility guarantees, and deprecation strategy.
4. Consumer-facing conformance fixtures and acceptance tests.
5. Explicit handling for ambiguous SKU identity, conflicting or missing attributes, duplicate products, locale/taxonomy variation, and multimodal uncertainty.
6. Documented data rights and permissions for images, video, and voice, plus privacy, retention, tenant boundaries, and source provenance.
7. Evidence that a package, SDK, or adapter is the smallest suitable distribution form. A hosted service requires independent deployment/versioning evidence.

See [product readiness](docs/PRODUCT-READINESS.md) and [project positioning](docs/project-positioning.md) for the current decision and evidence requirements.

## Explicit non-claims

SkuWeft does not currently claim:

- An implemented catalog-enrichment or SKU-resolution engine.
- SKU matching quality, extraction accuracy, visual retrieval performance, or benchmark results.
- Confirmed consumer adoption, production integrations, or operational service availability.
- Ownership of consumer taxonomy, ranking, inventory, pricing, or transaction policy.
- A hosted service, production dataset, or release-ready package.

## Repository and engineering foundation

The repository includes a shared engineering baseline and agent guidance inherited from the GitHub Repository Bootstrap template. Those files provide repository governance and development scaffolding; they are not SkuWeft product capabilities. Product-specific documentation and decisions remain repository-owned.

For contribution and repository workflow requirements, start with [AGENTS.md](AGENTS.md). Do not interpret the presence of engineering scaffolding, templates, or Skills as evidence that the proposed product has been implemented.
