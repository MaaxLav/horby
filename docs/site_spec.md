# Website Specification

## 1. Purpose and Audience

| Item | Specification |
| --- | --- |
| Site purpose | Help customers choose and request outdoor gear, clothing, and footwear for hiking, camping, and other outdoor activities. |
| Target customers | Beginners preparing for their first hikes and experienced hikers choosing or upgrading gear for a specific route, season, or activity. |
| Market | Ukraine. |
| Site languages | Ukrainian and English for the interface, product catalog, and informational pages. |
| Primary visitor action | Find a suitable product, check its specifications and availability, and submit an order request by email. |

## 2. Sitemap and Navigation

### Sitemap

| Page | Proposed route | Purpose |
| --- | --- | --- |
| Home | `/` | Introduce Horby and guide shoppers to the main product categories. |
| Catalog | `/catalog` | Let shoppers browse the full assortment. |
| Category | `/catalog/[...category]` | Show products and filters for a category or subcategory. |
| Search results | `/search?q=…` | Help shoppers find products by name, brand, or product type. |
| Product details | `/products/[slug]` | Show specifications, price, and availability. Let shoppers select a variant and add it to the cart. |
| Cart | `/cart` | Let shoppers review items, change quantities, and proceed to the request form. |
| Order request form | `/checkout` | Collect the email address and submit the selected items as a request. |
| Request confirmation | `/checkout/confirmation` | Confirm successful email submission. |
| Blog | `/blog` | Browse articles about hiking, camping, and other outdoor activities. |
| Blog article | `/blog/[slug]` | Read an individual article. |
| Projects | `/projects` | Explore initiatives that Horby runs, supports, or takes part in. |
| Project details | `/projects/[slug]` | Learn what the project does, how Horby is involved, and how to participate where applicable. |
| Customer information | `/delivery-and-payment`, `/returns`, `/contacts`, `/privacy` | Provide delivery and payment information, return instructions, support contacts, and the privacy policy. |

### Navigation

- **Header** — Link to Home via the Horby logo. Provide the catalog menu, Blog, Projects, search, and cart.
- **Catalog menu** — Start with Gear, Clothing, and Footwear. Group gear into subcategories such as Backpacks, Tents, and Sleeping Gear.
- **Breadcrumbs** — Show the path from Home through the catalog hierarchy on category and product pages.
- **Mobile navigation** — Provide the same category hierarchy in a collapsible menu. Include Blog and Projects in the main menu and keep search and cart easy to reach.
- **Footer** — Link to delivery and payment, returns, contacts, and privacy.

## 3. Key Customer Journeys

| Journey | Expected outcome |
| --- | --- |
| Browse the catalog | The shopper opens a category, narrows the list with filters, and finds a suitable product. |
| Search for a product | The shopper searches by name, brand, or product type and opens a matching result. If there are no matches, they can revise the query or return to the catalog. |
| Choose a product | The shopper reviews photos, specifications, price, and availability, then selects an available variant where applicable and adds it to the cart. |
| Submit an order request | The shopper reviews the cart, provides an email address, and receives a request summary by email. |
| Find help with an order | The shopper finds delivery, payment, or return information, or contacts support. |

Gorgany references — [Backpack catalog](https://www.gorgany.com/sporiadzhennia/ryukzaky) · [Product page](https://www.gorgany.com/ryukzak-travel-extreme-panda-35.html) · [Customer FAQ](https://www.gorgany.com/faq)

## 4. Functional Requirements

| Area | Requirements |
| --- | --- |
| Catalog and search | Display products by category and subcategory. Support category-specific filters and search by product name, brand, or type. Show an empty state when there are no matches and let shoppers clear filters. |
| Product details | Show photos, price, specifications, and availability. Allow shoppers to select available variants where applicable and add the selected item to the cart. |
| Cart | Show selected items, variants, quantities, prices, and subtotal. Recalculate the subtotal when shoppers change quantities or remove items. |
| Request submission and confirmation | Validate the email and selected items on the server. Send the shopper a summary by email and show success after the provider accepts it. Preserve form entries on failure. |
| Blog and projects | Provide listing and detail pages for outdoor articles and Horby projects. Explain Horby’s role in each project and how to participate where applicable. |
| Customer information | Link to delivery and payment, returns, contacts, and privacy from the footer. |

Gorgany references — [Category filters](https://www.gorgany.com/sporiadzhennia/ryukzaky/ryukzaky-dlia-pohodiv) · [Payment](https://www.gorgany.com/oplata) · [Delivery](https://www.gorgany.com/dostavka)

## 5. Non-Functional Requirements

| Area | Requirement | Verification |
| --- | --- | --- |
| Accessibility | Meet WCAG 2.2 Level AA across the storefront, including the complete checkout flow. | Combine automated checks with manual keyboard and screen-reader testing. [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) |
| Performance | Target LCP ≤ 2.5 s, INP ≤ 200 ms, and CLS ≤ 0.1 at the 75th percentile, measured separately on mobile and desktop. | Test home, catalog, and product pages in the lab before launch. Verify the targets with real-user data once enough is available. [Core Web Vitals](https://web.dev/articles/vitals) |
| Responsive design and browser support | Make browsing, search, cart, and checkout usable on phone, tablet, and desktop layouts. Support current stable Chrome, Safari, Firefox, and Edge. | Complete the main shopping flows on iOS Safari, Android Chrome, and the supported desktop browsers. |
| Search visibility | Make public category, product, blog, and project pages crawlable. Provide canonical URLs and an XML sitemap, add product structured data, and exclude cart and checkout pages from indexing. | Inspect representative URLs, sitemap entries, and indexing directives. Validate product markup. [Google Search Central](https://developers.google.com/search/docs/specialty/ecommerce/) |
| Security and privacy | Use HTTPS, validate requests on the server, and keep shopper email addresses and request contents out of application logs. | Verify HTTPS and inspect logs using test requests. |
| Email submission reliability | Show success after the provider accepts the message and preserve cart and form entries on failure. | Test successful delivery to a test inbox and simulate a provider failure. |
| Localization | Offer Ukrainian and English throughout the storefront, including navigation, catalog, informational pages, blog, projects, forms, error messages, and request confirmation. Display prices in UAH and format dates and numbers according to the selected language. | Complete the shopping flow and review representative content pages in both languages. |

## 6. Architecture, Stack, and Integrations

See [Architecture, Stack, and Integrations](architecture.md) for technical decisions.

## 7. Approved mockup scope

The local review gallery (`.mockups/horby-mockups.html`) includes a guest checkout and a separate customer account. Guest checkout collects first name, last name, phone, and email before delivery and payment selection. The account contains profile details, delivery address cards with a default address, signed-in order history, favourites, and certificates. This design supersedes the earlier email-only request flow for the mockups. Production order storage, payment, carrier, email, CMS filter configuration, and sign-in remain separate implementation work.

### Catalogue and account refinements

Gear, Clothing, and Footwear open category selection screens. The homepage category tiles open the corresponding group and prioritize the chosen card. Each category card offers three quick product filters and a link to the full category. The catalogue includes an All seasons option and a season filter that combines with the active shortcut and other listing filters. Listings show six more products in the three-column view and eight in the four-column or list view, until the results are exhausted.

Favourites and comparison are separate pages. The comparison icon shows the number of saved products. The account defaults to Profile, supports address creation and default selection, and shows item photos, totals, and independent delivery and payment statuses in order history. Guest checkout displays three accordion steps and enables progression after the active form is valid.

The comparison page supports hiding identical characteristics and adding more products through the catalogue. Clicking the product card surface opens the product page. Card actions update the cart, favourites, or comparison in place. On the first checkout step, the cart remains accessible through the breadcrumb.

### Reviews, availability, and help

- The product page ends with Reviews and Questions and links to it from the section navigation. The review tab shows the rating distribution, a star filter, customer photo previews, and eight reviews at a time. Shoppers can open a demo review form with rating, comment, optional advantages, drawbacks, photos and a YouTube link, name, email, and a reply notification preference. The Questions tab has a separate submission form.
- Catalogue cards with no available variant show a neutral Package X icon alongside persistent out-of-stock text and a disabled cart button. Product details remain accessible. Selecting an unavailable variant on the product page disables purchasing and opens the option to subscribe from a message below the purchase actions. The email dialog supports cancellation and closes on outside click. The preview remembers confirmation for the selected item or variant during the session.
- The help mockup at `/faq` covers delivery, payment, returns, and order help. Guests can check an example order with its number and checkout email. Order history and checkout confirmation provide contextual tracking and a support form with the order number filled in.
- The gallery uses illustrative content and in-memory interactions for design review before Figma. Actual reviews, moderation, delivery tracking, subscriptions, and messages depend on future implementation. The local design audit is in `.mockups/storefront-audit.md`.

### Gear recommendations and concept previews

- Product details show a “Frequently bought together” carousel before Reviews and Questions. The demo uses curated combinations by product type, including a sleeping bag, sleeping pad, and headlamp for a tent. Shoppers can open the recommended item or add it to the demo cart. The section links above the gallery include “You might also like”.
- The customer account shows both available and redeemed gift certificates so their statuses can be compared.
- A checklist icon next to the profile opens the checklists directory. Its preset cards open the same checklist layout with different trip and season defaults. A shopper can change those conditions, check items with selectable products, review prices in “Your kit”, and add the selected products to the demo cart together. Directory records and packing lists use example data for a future CMS. The local notes are in `.mockups/gear-checklist-concepts.md`.
- Signed-in shoppers can reach the directory from account navigation and create personal checklists. The creation dialog lets them add or rename categories and enter items in each category before saving. Each item can be a task with a checkbox or a plain note. Shoppers can also add items to a saved checklist. Product cards expose an Add to checklist icon for signed-in shoppers. One dialog selects the list and category. Personal lists are associated with the demo profile and saved in the preview browser.
- The shared header uses the Horby wordmark. The shared footer pairs the same wordmark with the hills and trail emblem and underlines the wordmark on hover. The logo review screen shows the full logo on five products.
- The shared header offers Light, Dark, and System appearance preferences across the gallery. The main navigation has no divider above it. Modal dialogs and sheets lock the background scroll while open.
