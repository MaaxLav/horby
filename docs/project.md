# Project

## Overview

**Name:** Horby / Горби  
**Type:** ecommerce frontend pet project  
**Domain:** туристичне спорядження / outdoor gear  
**Goal:** сильна frontend-архітектура для ecommerce на Next.js App Router.

Horby is intended to demonstrate a production-minded frontend architecture for a catalog-driven ecommerce app: product discovery, category browsing, filters, sorting, search, product pages, cart, wishlist, compare, mock checkout, localization, SEO, and an admin-managed catalog.

## Technical Direction

- Server Components for SEO-critical catalog, category, product, and static pages.
- Client Components only for interactive UI such as cart actions, wishlist, compare, drawers, forms, and galleries.
- Firestore as the catalog source of truth.
- Zustand for local persisted client state.
- URL search params for catalog filters, sorting, pagination, and search.
- next-intl for locale-based routes.
- MUI with a custom ecommerce theme.

## MVP Scope

- catalog;
- categories;
- filters;
- sorting;
- search;
- product page;
- cart;
- wishlist;
- product compare;
- mock checkout;
- responsive UI;
- SEO-friendly pages;
- FireCMS admin.

## References

- https://www.gorgany.com/
- https://www.turbat.ua/

## Stack

- Next.js App Router
- TypeScript
- MUI + custom theme
- next-intl
- Embla Carousel
- Firebase Firestore
- Firebase Auth
- Firebase Storage
- FireCMS
- Zustand + persist
- React Hook Form
- Zod
- @hookform/resolvers
- nuqs
- Fuse.js
- ESLint
- Prettier
- npm
- Vercel

## MVP Acceptance

- home page is responsive;
- catalog works with URL filters, sorting, pagination;
- product page has realistic ecommerce structure;
- cart persists after reload;
- wishlist persists after reload;
- compare persists after reload;
- mock checkout flow works;
- Firebase data can be read;
- FireCMS manages catalog data;
- Ukrainian locale works;
- English locale structure exists;
- pages have basic SEO metadata;
- UI is responsive and not default-looking MUI.
