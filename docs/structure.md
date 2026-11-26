# Structure

## Folders

```txt
src/
  app/
    [locale]/
      layout.tsx
      page.tsx
      catalog/page.tsx
      category/[slug]/page.tsx
      product/[slug]/page.tsx
      search/page.tsx
      cart/page.tsx
      checkout/page.tsx
      wishlist/page.tsx
      compare/page.tsx
      profile/page.tsx
      orders/page.tsx
      delivery/page.tsx
      payment/page.tsx
      returns/page.tsx
      warranty/page.tsx
      size-guide/page.tsx
      about/page.tsx
      contacts/page.tsx
      not-found.tsx

  components/
    common/
    layout/
    home/
    catalog/
    product/
    cart/
    wishlist/
    compare/
    checkout/
    auth/
    forms/
    ui/

  features/
    catalog/
    product/
    cart/
    wishlist/
    compare/
    checkout/
    auth/

  stores/
    cart.store.ts
    wishlist.store.ts
    compare.store.ts
    ui.store.ts
    recently-viewed.store.ts

  lib/
    firebase/
      client.ts
      server.ts
      firestore.ts
      storage.ts
      auth.ts
    validations/
    utils/
    constants/

  types/
    product.types.ts
    category.types.ts
    brand.types.ts
    filter.types.ts
    cart.types.ts
    user.types.ts

  i18n/
    request.ts
    routing.ts

  messages/
    uk.json
    en.json

  theme/
    index.ts
    palette.ts
    typography.ts
    components.ts
```

## MVP Pages

1. Home
2. Catalog / Products
3. Category page
4. Product details page
5. Search results
6. Cart
7. Mock Checkout
8. Wishlist
9. Compare
10. Login / Register
11. Profile
12. Mock Orders
13. Delivery
14. Payment
15. Returns
16. Warranty
17. Size Guide
18. About
19. Contacts
20. 404

## Later Pages

1. Blog / Journal
2. Blog article
3. Brands
4. Brand page
5. Outlet
6. New collection
7. Gift certificates
8. Stores / Where to buy
9. FAQ
10. Privacy Policy
11. Terms of Use

## Milestones

1. Project setup: Next.js App Router, TypeScript, MUI, theme, next-intl, ESLint, Prettier, folders.
2. Firebase setup: client, Firestore helpers, Storage helpers, base types, mock seed data.
3. Layout: header, nav, mobile menu, footer, responsive containers, language switcher.
4. Home: hero carousel, categories, featured products, brand/story, benefits, promo/blog section.
5. Catalog: grid, filters, sorting, pagination, nuqs URL state, empty state, mobile filters drawer.
6. Product page: gallery, info, variants, add to cart, wishlist, compare, specs, related products.
7. Client state: cart, wishlist, compare, UI store, persist middleware, cart drawer/page.
8. Auth/profile: Firebase Auth, login/register forms, profile, mock orders.
9. Mock checkout: contact info, delivery method, payment method, summary, success state.
10. Admin: FireCMS products, categories, brands, filters, banners.
11. Polish: SEO, accessibility, loading/error states, responsive QA, performance cleanup.
