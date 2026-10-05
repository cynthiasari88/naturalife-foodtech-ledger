# Naturalife Bali Storefront

This directory contains the first production-oriented Naturalife Bali storefront implementation.

## Stack
- Static HTML/CSS/JavaScript
- Supabase public catalog + order-request tables
- Vercel-compatible static deployment
- No build step required

## Vercel
The existing repository contains the Foodtech Ledger at the root. The storefront is isolated under `/website`.

A root `vercel.json` route exposes the storefront at:
- `/shop`

For a dedicated Naturalife domain/project, set Vercel Root Directory to `website`.

## Supabase
Public-safe catalog data lives in `public.store_catalog`; the sensitive internal `public.products.foodtech` column is not exposed to the public storefront.

Checkout creates a pending request in:
- `public.store_orders`
- `public.store_order_items`

RLS is enabled. Public users can read active catalog rows and create pending order requests, but cannot read or update orders.

## Product photography
The current storefront uses the Naturalife photos supplied in the design conversation through Canva-hosted media URLs. Before final production launch, move the original product photos to permanent first-party storage (for example Supabase Storage) and replace the temporary media URLs in `store_catalog.image_url`.
