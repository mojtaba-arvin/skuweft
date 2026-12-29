# SkuWeft — Project Positioning and Repository Metadata

This document defines the evidence-based product position and public discovery metadata for SkuWeft. Keep it aligned with the [README](../README.md) and [product-readiness decision](PRODUCT-READINESS.md).

## One-sentence description

SkuWeft is a proposed package-first shared capability for reusable commerce-catalog enrichment primitives, including SKU/entity identity, multimodal attributes, taxonomy mapping, listing-quality signals, and visual product retrieval.

**Maturity:** candidate capability; implementation and release are deferred. The repository is an engineering foundation, not a functioning catalog-enrichment product.

## The problem space

Commerce platforms and seller tools often need to reconcile product identity and attributes across inconsistent catalogs and multiple media sources. Similar-looking products may have different SKUs; one product may appear with incomplete or conflicting descriptions; taxonomy and attribute conventions differ across merchants, locales, and verticals. Images, video, voice, and text can provide useful signals, but their provenance, rights, and uncertainty must remain visible.

A shared library may reduce repeated implementation of low-level identity and enrichment primitives. It should not centralize the domain policies that make each commerce product distinct.

## Proposed capability

Subject to consumer evidence and explicit contracts, SkuWeft may provide reusable components for:

- SKU and product-entity identity matching, including ambiguity and confidence representation.
- Structured and multimodal attribute schemas with source provenance.
- Taxonomy-mapping primitives that preserve consumer-owned taxonomies.
- Listing-quality signals and evidence records.
- Visual product retrieval over authorized seller-provided media and text.

These are proposed areas, not shipped features. No accuracy, coverage, throughput, or quality claim is currently supported by a production benchmark.

## Distribution and ownership

### PACKAGE/EXTEND first

The default distribution should be versioned packages, SDKs, adapters, and stable contracts embedded in consumer-owned workflows. Do not create a standalone hosted service or duplicate a consumer's domain policy unless confirmed requirements justify separate deployment and versioning.

### Consumer-owned decisions

Each consumer retains control of its taxonomy, ranking, search and recommendation policy, inventory, availability, pricing, transactions, listing publication, tenant behavior, and customer-facing workflows. SkuWeft's possible role is limited to reusable primitives and traceable evidence.

Potential repository mappings and planning references are not confirmed consumers. Integration requires an accountable maintainer, a versioned contract, permissions and data rights, and verified operational status.

## Intended audience

The candidate audience includes engineering teams building commerce platforms, merchant and seller tooling, product-information/catalog systems, and vertical marketplaces that have a demonstrated need for shared product-identity or enrichment primitives.

This is a problem-space description, not evidence of customer demand or adoption.

## What SkuWeft is not

- Not a currently implemented catalog extraction or enrichment engine.
- Not a source of authoritative taxonomy, ranking, inventory, pricing, or transaction decisions.
- Not a hosted product or production service.
- Not a confirmed integration or dependency for any mapped repository.
- Not a benchmarked SKU matcher or visual retrieval system.
- Not a substitute for data rights, provenance, privacy, retention, or tenant controls.

## Readiness gates

Implementation or release requires all of the following:

1. A named canonical maintainer and support commitment.
2. At least two confirmed consumers with maintainer-backed use cases and requirements.
3. Versioned contracts/schemas, supported runtimes, dependency policy, compatibility, and deprecation strategy.
4. Consumer-facing conformance fixtures and acceptance tests.
5. Explicit semantics for identity ambiguity, conflicting/missing attributes, duplicates, locale/taxonomy variation, and multimodal uncertainty.
6. Documented rights and permissions for images, video, and voice; privacy, retention, tenant boundaries, and source provenance.
7. Evidence that package/SDK/adapter distribution is sufficient. A standalone service requires separate deployment/versioning evidence.

Until those gates are met, keep implementation and release deferred and avoid creating artificial milestones or consumer commitments.

## Recommended GitHub About metadata

### Description

Proposed description:

> Package-first commerce catalog enrichment primitives for SKU identity, multimodal attributes, taxonomy mapping, and product retrieval.

Use this only as a description of the proposed capability; it must not imply that these components are implemented.

### Website

Do not set a separate website until a dedicated, maintained SkuWeft documentation site or demo exists.

### Topics

Suggested focused topics:

- `product-catalog`
- `sku-matching`
- `catalog-enrichment`
- `product-data`
- `product-taxonomy`
- `multimodal`
- `ecommerce`
- `sdk`

Revisit topics when the verified public capability changes. Do not add topics that imply a hosted service, production adoption, or implemented AI features.

## Public messaging

**Short:** Proposed package-first building blocks for commerce catalog identity and enrichment.

**Medium:** SkuWeft explores reusable SKU/entity identity, multimodal attribute, taxonomy-mapping, listing-quality, and visual retrieval primitives that consumers can embed in their own commerce workflows while retaining their domain policies.

**Technical differentiator to validate:** Shared primitives and evidence contracts may reduce repeated catalog-integration work without imposing a central service or taking ownership of consumer taxonomy, ranking, inventory, pricing, or transactions. This remains a hypothesis until confirmed consumers and conformance evidence exist.

## Evidence required for stronger claims

Do not claim broad adoption, measurable productivity gains, extraction or matching accuracy, production-grade compatibility, or operational readiness without publishing corresponding evidence. Unit tests can establish deterministic behavior for covered cases; consumer adoption requires explicit maintainer confirmation, versioned contracts, authorized data, and successful consumer-side acceptance.
