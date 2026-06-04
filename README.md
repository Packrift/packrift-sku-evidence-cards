# Packrift SKU Evidence Cards Public Source Package

This repository is the public source-of-record package for the already-live Packrift SKU Evidence Cards resource:

`https://packrift-sku-evidence-cards.vercel.app/`

The package contains the static public corpus and machine-readable sidecars for the May 30, 2026 SKU Evidence Cards publication. It is intended for public audit, source citation, and archive preservation.

## Contents

- 1,200 public SKU evidence card records.
- 1,200 SKU evidence pages.
- Public family, status, price-band, methodology, and data pages.
- Public `robots.txt`, `sitemap.xml`, `llms.txt`, OpenAPI, AI plugin, Agent Manifest, DataPackage, DataCite, DCAT, CFF, checksum, JSON, JSONL, CSV, schema, and field-dictionary sidecars.

The source corpus is a static snapshot. Snapshot price, inventory, dimension, weight, family, and product URL fields are public evidence-card metadata from the already-live resource. They are not live price, live inventory, checkout, availability, shipping-rate, freight, delivery-promise, endorsement, search-ranking, or AI-placement claims.

## Boundary

Included:

- Already-public HTML pages.
- Already-public public data and metadata sidecars.
- Public sitemap, robots, discovery descriptors, and citation metadata.

Excluded:

- Vercel project state and deployment metadata.
- Build scripts, verifier scripts, local QA receipts, screenshots, probe receipts, original status files, and post-publish IndexNow artifacts.
- Local source paths, credentials, tokens, secrets, supplier costs, private margins, customer records, order records, cart records, payment records, private freight data, private feed operations, and third-party endorsement claims.

## Verification

Local validation receipt:

`package-validation-2026-06-04-0641-UTC.json`

The validator checks package inventory, sitemap coverage, parsed public data counts, excluded artifact names, strict private/secret markers, and live byte parity for selected public sidecars.

## Count Treatment

Count this GitHub repository as one verified third-party source surface only after public GitHub readback passes.

Count the Software Heritage archive as one verified non-GitHub archive/source surface only after Save Code Now returns `succeeded/full` with a non-null snapshot and archive readback verifies the archived revision.

Do not count raw file views, API views, README views, browser duplicate views, already-counted live SKU Evidence Cards routes, the SKU Evidence Cards Gateway source package, sitemap URLs, live sidecars, IndexNow receipts, Wayback captures, Packrift.com product pages, or the local package folder separately.
