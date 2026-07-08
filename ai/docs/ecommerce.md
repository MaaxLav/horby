# Ecommerce Logic

## Data Fetching

MVP data sources:

- Next.js Server Components;
- Next.js caching / revalidation;
- Firestore SDK;
- URL search params;
- Zustand for local client state.

Later client-side server state candidates:

- user profile data;
- orders;
- wishlist sync with Firestore;
- admin dashboard mutations;
- optimistic updates;
- complex client-side server state.

## Catalog

Capabilities:

- category filtering;
- price filtering;
- attribute filtering;
- brand filtering;
- sorting;
- pagination;
- search query;
- reset filters;
- empty state;
- loading state;
- responsive filter drawer on mobile.

URL state example:

```txt
/catalog?category=tents&brand=turbat&priceFrom=1000&priceTo=8000&sort=price-asc&page=2
```

## Product Page

Required sections:

- breadcrumbs;
- product title;
- SKU;
- image gallery;
- price / old price;
- stock status;
- selected variant;
- size/color selection;
- quantity selector;
- add to cart;
- wishlist button;
- compare button;
- short description;
- technical specifications;
- delivery/payment/returns info;
- size guide;
- related products;
- recently viewed products;
- SEO metadata.

## State Slices

Cart:

- product ID;
- optional variant ID;
- quantity.

Wishlist:

- product IDs;
- add/remove/toggle/has/clear behavior.

Compare:

- product IDs;
- add/remove/toggle/clear behavior;
- small fixed-size list.

UI:

- mobile menu state;
- cart drawer state;
- filters drawer state.
