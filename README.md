![Aswan Alhamdani · Ecommerce development, storefronts and ERP integration](banner.png)

Original project by Aswan Alhamdani — [AswanAlhamdani.com](https://aswanalhamdani.com/)

[![ORCID iD 0009-0004-0637-9135](https://img.shields.io/badge/ORCID-0009--0004--0637--9135-476B00)](https://orcid.org/0009-0004-0637-9135)

[Portfolio](https://aswanalhamdani.com/) · [LinkedIn](https://www.linkedin.com/in/aswan-alhamdani/) · [Demo walkthroughs](WALKTHROUGHS.md) · [Engineering decisions](ENGINEERING.md)

I’ve worked in ecommerce since 2010. I led four Magento migrations and connected three storefronts to Epicor through Celigo, automating orders, inventory, pricing and shipments. I’ve also managed the ecommerce budget and directed external specialists across development projects.

In automotive ecommerce, I work on a question that follows the customer all the way to checkout. **If the shopper changes trucks, which parts still fit, and what happens to the deposits?**

[**Watch the 1:59 fitment demo on YouTube**](https://www.youtube.com/watch?v=6yCmwO3tVbM) · I switch a 2026 Ram 2500 from the Cummins to the HEMI with a sample turbo in the cart, then remove its catalog record to test how the store handles missing data.

## Start with CatalogIQ

[**Open the live audit**](https://aswanalhamdani.github.io/catalogiq-shopify-toolkit/) · [Source](https://github.com/aswanalhamdani/catalogiq-shopify-toolkit) · [Fictional sample files](https://github.com/aswanalhamdani/catalogiq-shopify-toolkit/raw/main/catalogiq-samples.zip)

Shopify shows 12 units. The ERP says 16. Before anyone changes stock, check the location, the age of each count and the item identity. [See what changed after a simulated recount](https://github.com/aswanalhamdani/catalogiq-shopify-toolkit/blob/main/comparison.json).

The [10,000-variant benchmark](https://github.com/aswanalhamdani/catalogiq-shopify-toolkit/blob/main/benchmark-recheck.json) caught all 100 planted inventory differences. The demos use fictional data. Test results describe the examples only.

## Open-source contributions

A merchant uploads a CSV to update stock. What happens if a cell is blank, a column is missing or a row has an extra comma?

I submitted two pull requests to WooCommerce. Follow the links for the current review status.

- **[Zero, blank or omitted? · #72863](https://github.com/woocommerce/woocommerce/pull/72863)** — I submitted regression tests for a product starting with five units. A zero keeps tracking on and sets the count to zero. A blank turns tracking off. Leaving out the stock column preserves the original five units.
- **[Catch a mismatched row before import · #72885](https://github.com/woocommerce/woocommerce/pull/72885)** — I proposed checking column counts before the merchant maps the file. The preview reports the first mismatch and both counts. It reads the full file but keeps just one sample row in memory.

## Explore the other projects

| Business question | Try it | Review the implementation |
| --- | --- | --- |
| What if a part fits the first truck but not the next? | [Shift Parts](https://aswanalhamdani.com/lab/) | [Fitment and core deposits](https://github.com/aswanalhamdani/shift-parts) |
| A deposit cleared but the calendar timed out. Who needs to act? | [ReserveFlow](https://aswanalhamdani.github.io/reserveflow-commerce-orchestration/) | [Order and booking states](https://github.com/aswanalhamdani/reserveflow-commerce-orchestration) |
| When should a failed job stop retrying? | [Commerce Lab](https://github.com/aswanalhamdani/commerce-lab) | [Five JavaScript experiments](https://github.com/aswanalhamdani/commerce-lab/blob/main/engine.js) |

## Tools for store owners

- [Ecommerce Growth Diagnostic](https://github.com/aswanalhamdani/ecommerce-growth-diagnostic-tool) · Would 24 more orders cover the cost of free shipping? Change the shipping fee and compare the break-even volume.
- [Agent-Ready Commerce Validator](https://github.com/aswanalhamdani/agent-ready-commerce-validator) · Should a shopping assistant order a $4,114 turbo? Test the engine match, stock and core deposit against six fictional orders.

## Engineering notes

- [Recheck fitment when a buyer changes trucks](https://aswanalhamdani.com/notes/fitment)
- [Recover an order after a lost acknowledgment](https://aswanalhamdani.com/notes/integration)
- [Walk through ERP recovery](https://aswanalhamdani.com/operations/)

## Current engineering checks

[![CatalogIQ checks](https://github.com/aswanalhamdani/catalogiq-shopify-toolkit/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/aswanalhamdani/catalogiq-shopify-toolkit/actions/workflows/verify.yml) [![Shift Parts checks](https://github.com/aswanalhamdani/shift-parts/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/aswanalhamdani/shift-parts/actions/workflows/verify.yml) [![Commerce Lab checks](https://github.com/aswanalhamdani/commerce-lab/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/aswanalhamdani/commerce-lab/actions/workflows/verify.yml)

[CatalogIQ activity](https://github.com/aswanalhamdani/catalogiq-shopify-toolkit/commits/main/) · [ReserveFlow checks](https://github.com/aswanalhamdani/reserveflow-commerce-orchestration/actions) · [Public contributions](https://github.com/aswanalhamdani#js-contribution-activity)

**Platforms and tools** · Shopify, Magento, NetSuite, Epicor, Celigo, PHP and JavaScript

## License

Original documentation is covered by the [Aswan Alhamdani Visible Attribution License 1.0](LICENSE). Keep the linked credit visible. Images, personal identity, third-party assets and linked projects are excluded.
