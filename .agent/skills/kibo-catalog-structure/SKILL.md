---
name: kibo-catalog-structure
description: Use when designing or reasoning about Kibo Commerce catalog structure — deciding what belongs in the Master Catalog vs. a site/storefront-specific Catalog, planning multi-channel product assortment, or working with the Admin Catalog API. Invoke when asked to set up a new storefront's catalog, decide which products a given site/kiosk/channel should carry, or explain why a product isn't showing up on a particular storefront.
metadata:
  domain: ecommerce
  triggers: Kibo Commerce, Master Catalog, catalog structure, storefront catalog, Admin Catalog API, product assortment
  role: specialist
  scope: design-and-implementation
  output-format: explanation-and-config
  source: https://docs.kibocommerce.com/pages/catalog-structure
---

# Kibo Commerce Catalog Structure

Kibo's catalog model is a **one master → many children** design: a single tenant-wide Master Catalog holds every product, and each storefront/channel gets its own Catalog that references only the subset of master-catalog products it should sell.

## Core Concepts

**Master Catalog** — tenant-scoped, singular source of truth. Contains every product and its metadata (name, price, product code, images). Not sold against directly; it exists so products are entered/maintained once and reused everywhere.

**Catalog** — site- or storefront-specific. A filtered view into the Master Catalog: only the products assigned to that catalog are available for that channel. A retailer typically has one Catalog per sales channel (web storefront, physical store, kiosk, marketplace, etc.).

**Relationship rule:** every Catalog's products must exist in the Master Catalog first — you cannot sell a product on a channel without it being in the master. Adding a product to a child Catalog is an *assignment*, not a duplication; edits to shared product data (price, name, images) happen once at the master level and propagate to every catalog that includes that product, unless the catalog explicitly overrides it.

## Mental Model

```
                     ┌─────────────────────────┐
                     │   Master Apparel Catalog │  ← all products live here
                     │ shirts, pants, skirts,   │
                     │ sunglasses, bags         │
                     └────────────┬─────────────┘
              ┌───────────────────┼───────────────────┐
              ▼                   ▼                   ▼
   ┌─────────────────┐  ┌──────────────────┐  ┌─────────────────┐
   │ Austin Store     │  │ San Antonio Kiosk │  │ Website Catalog │
   │ shirts, pants,   │  │ sunglasses only   │  │ shirts, pants,  │
   │ skirts, bags     │  │                   │  │ skirts, bags    │
   └─────────────────┘  └──────────────────┘  └─────────────────┘
```

Same master, three different assortments — each child catalog is a curated subset chosen per business need (a kiosk selling only sunglasses; a full-line store; a web store matching the full-line store).

## Design Workflow

When asked to plan or troubleshoot a catalog structure:

1. **Identify the channels/sites first**, not the products. Each distinct storefront, physical location, or sales channel that needs its own assortment gets its own Catalog.
2. **Put every sellable product in the Master Catalog once**, regardless of how many channels carry it. Never model "the same product" as separate entries per channel — that's what the master-catalog/catalog split exists to prevent.
3. **Assign products to child catalogs based on channel-specific business rules** (inventory location, regional availability, exclusivity deals, physical shelf space) — this is a many-to-many relationship between products and catalogs, not a copy.
4. **If a product isn't appearing on a storefront**, the first thing to check is whether it's assigned to that storefront's Catalog — not whether it exists (it may well exist correctly in the Master Catalog but simply not be assigned to that particular child catalog).
5. **If pricing/name/image differs per channel**, look for catalog-level overrides rather than creating a second master-catalog product — duplicating master-catalog entries defeats the single-source-of-truth design.

## Admin Catalog API

Kibo exposes catalog management programmatically via the **Admin Catalog API** for cases where catalog/product-assignment changes need to be automated (bulk assortment updates, syncing from an external PIM, etc.) rather than done through the admin UI. Consult the Admin Catalog API reference directly for endpoint/schema specifics before implementing — this skill covers the structural model, not the wire format.

## Known Gaps

The source documentation page this skill is based on (`pages/catalog-structure`) covers only the Master Catalog / Catalog relationship. It explicitly does **not** cover, and this skill should not be assumed to answer:

- **Categories and category paths** (how products are organized/browsable within a catalog)
- **Product types / product admin categories vs. storefront categories**
- **Exact Admin Catalog API endpoints, auth, and payload schemas**

If a task requires any of the above, fetch the relevant Kibo docs pages directly rather than inferring from this skill — don't guess at category/product-type mechanics from the master/catalog model alone, they are documented separately.
