# Architecture

## Overview

The production application runs as a React SPA on Cloudflare Pages with Pages Functions as the API layer. D1 stores catalog, enquiries, consultations, gallery items, and settings. R2 stores uploaded product and reference images.

## Main Areas

- Public storefront: homepage, collections, category pages, product details, checkout, consultation
- Admin: dashboard, products, gallery, orders, consultations, settings
- API: products, categories, gallery, settings, orders, consultations, uploads
- Data: D1 migrations and seed data for boutique catalog workflows
- Storage: R2 image uploads for products, gallery, and customer references

## Key Decisions

- Guest order requests fit couture sales better than instant payment.
- Cloudflare free-tier services keep hosting cost low for a boutique business.
- R2 stores media outside git and supports a scalable upload path.
- Admin settings allow content changes without code changes.

