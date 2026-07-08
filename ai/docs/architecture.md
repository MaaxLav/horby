# Architecture

## Render Boundaries

Server-rendered areas:

- home page;
- catalog pages;
- category pages;
- product details pages;
- static pages;
- blog pages;
- SEO metadata generation.

Interactive client areas:

- add to cart;
- wishlist button;
- compare button;
- mobile menu;
- filters drawer;
- product gallery carousel;
- selected size/color;
- cart drawer;
- auth forms.

## Data Ownership Model

```txt
If data must exist independently of the current browser session, it belongs to Firestore/server-state.
If data exists only for current UI interaction, it belongs to client local-state.
```

## State Ownership

| Data / State | Owner |
|---|---|
| products | Firestore + Server Components |
| categories | Firestore + Server Components |
| brands | Firestore + Server Components |
| filters config | Firestore |
| banners | Firestore |
| product images | Firebase Storage |
| cart | Zustand + persist |
| wishlist | Zustand + persist |
| compare | Zustand + persist |
| recently viewed | Zustand + persist |
| selected size/color | local `useState` on product page |
| mobile menu state | Zustand or local `useState` |
| cart drawer state | Zustand |
| filters drawer state | Zustand |
| catalog filters | URL search params via nuqs |
| sorting | URL search params via nuqs |
| pagination | URL search params via nuqs |
| search query | URL search params via nuqs |
| auth user | Firebase Auth / Auth Provider |
| theme | MUI ThemeProvider |
| locale | next-intl |
