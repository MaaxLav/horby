# Website Specification

## 1. Purpose and Audience

| Item | Specification |
| --- | --- |
| Site purpose | Help customers choose and order outdoor gear, clothing, and footwear for hiking, camping, and other outdoor activities. |
| Target customers | Beginners preparing for their first hikes and experienced hikers choosing or upgrading gear for a specific route, season, or activity. |
| Market | Ukraine. |
| Site languages | Ukrainian and English for the interface, product catalog, and informational pages. |
| Primary visitor action | Find a suitable product, check its specifications and availability, and place an order through guest checkout. |

## 2. Sitemap and Navigation

### Sitemap

These proposed route templates omit the locale prefix. The Figma importer uses example paths such as `/catalog/gear/backpacks`, `/products/panda-35`, and `/checklists/first-overnight` for dynamic pages.

| Page | Proposed route | Purpose |
| --- | --- | --- |
| Home | `/` | Introduce Horby and guide shoppers to the main product categories. |
| Catalog | `/catalog` | Browse the full assortment. |
| Category selection | `/catalog/categories` | Open Gear, Clothing, or Footwear and choose a product category or a quick filter. |
| Category | `/catalog/[...category]` | Show products and filters for a category or subcategory. |
| Search results | `/search?q=…` | Find products by name, brand, or product type. |
| Product details | `/products/[slug]` | Review a product, select an available variant, and add it to the cart. |
| Cart | `/cart` | Review selections, change quantities, and proceed to checkout. |
| Checkout | `/checkout` | Enter contact details, select delivery and payment, and place an order. |
| Order confirmation | `/checkout/confirmation` | Show the order number and actions for tracking, support, and returning to the catalog. |
| Account | `/account` | Manage profile details and addresses. Find orders, favourites, certificates, and checklists. |
| Favourites | `/favourites` | Revisit saved products. The account also offers a Favourites view. |
| Comparison | `/compare` | Compare product characteristics and add or remove products. |
| FAQ | `/faq` | Find customer help, look up an order, or contact support. |
| Checklists directory | `/checklists` | Browse ready-made trip checklists and access personal lists. |
| Ready-made checklist | `/checklists/[slug]` | Adjust trip conditions, choose gear, and add the selected kit to the cart. |
| Personal checklists | `/checklists/mine` | Access personal lists after signing in. |
| Blog | `/blog` | Browse articles about hiking, camping, and other outdoor activities. |
| Blog article | `/blog/[slug]` | Read an individual article. |
| Projects | `/projects` | Explore initiatives that Horby runs, supports, or takes part in. |
| Project details | `/projects/[slug]` | Learn what Horby does and how to participate where applicable. |
| Customer information | `/delivery-and-payment`, `/returns`, `/contacts`, `/privacy` | Find delivery and payment information, return instructions, support contacts, and the privacy policy. |
| Page not found | System 404 screen | Help visitors recover from an unknown URL with links to Home, the catalog, and Blog. The importer labels this screen `/404`. |

The logo concept at the importer's `/concepts/brand` path is a design review screen showing the full logo on five products. See the [design system](design_system.md) for the shared wordmark, footer emblem, and layout guidance.

### Navigation

- At 640 px and wider, the header utility row links to delivery and payment, returns, contacts, and FAQ. Below 640 px, shoppers find those links in the footer. The mobile utility row contains only the language and appearance controls, in that order and aligned to the right. The language options are Ukrainian and English, and the appearance options are Light, Dark, and System at every width.
- The main header row links the Horby wordmark to Home and provides search and quick actions for account, checklists, favourites, comparison, and cart. Show the cart item count and the number of saved comparison products.
- The main navigation links to the full catalog, Gear, Clothing, Footwear, Blog, and Projects. Preserve the category hierarchy and reachability of search, cart, and other quick actions on phones. Allow the main navigation to wrap on narrow layouts.
- Breadcrumbs show the path from Home through the catalog hierarchy on category and product pages and link checkout back to the cart, including on the first step.
- The footer groups brand and contact details, customer care links, catalog shortcuts, community links, and the email newsletter. Customer care includes FAQ, delivery and payment, returns, contacts, and privacy. Community links include Blog, Projects, and first-hike advice. The footer base includes copyright and privacy.

## 3. Key Customer Journeys

| Journey | Expected outcome |
| --- | --- |
| Browse the catalog | Open a category group from the header or the homepage, choose a quick filter or the full category, and refine the listing. |
| Search for a product | Search by name, brand, or product type. Open a match, revise the query if it has no matches, or return to the catalog. |
| Choose a product | Review photos, specifications, price, availability, reviews, and questions. Choose an available variant and add it to the cart, or request an availability alert for an unavailable variant. |
| Save or compare products | Save products to Favourites or Comparison from a product card or the cart, then review them on their respective pages. |
| Place a guest order | Review the cart, enter contact details, choose delivery and payment, and place the order. Use the order number on confirmation to track delivery or get help. |
| Manage account details and orders | Sign in to edit profile details, manage addresses, review orders, and find favourites and gift certificates. |
| Find help with an order | Find delivery, payment, or return information, look up an order using its number and checkout email, or contact support. |
| Prepare a kit | Open a public checklist, adjust the trip conditions, choose products, and add the kit to the cart. Sign in to create and save personal lists with tasks, notes, and products. |

Gorgany references — [Backpack catalog](https://www.gorgany.com/sporiadzhennia/ryukzaky) · [Product page](https://www.gorgany.com/ryukzak-travel-extreme-panda-35.html) · [Customer FAQ](https://www.gorgany.com/faq)

## 4. Functional Requirements

### Catalog and search

- Gear, Clothing, and Footwear open the category selection screen on their respective groups. Homepage category tiles open the corresponding group and prioritize the selected card. Each category card offers three quick product filters and a link to the full category.
- Apply category-specific filters. Offer an All seasons option and combine a selected season with any active shortcut and other listing filters. Show active selections and let shoppers clear them. At the 320 and 640 px reference widths, filters expand inline. At 1024 and 1280 px, use a sidebar.
- Show the result count, sorting controls for recommended products and price from low to high, and controls for list, three-column, and four-column views where the available width supports them. “Show more” adds six products in three-column view and eight in four-column or list view. Hide the control when the results are exhausted.
- Show loading, empty, and error states. Let shoppers change the search query or clear filters after an empty result, return to the catalog, and retry a failed load.
- Clicking the product card opens the product details. Cart, favourites, and comparison actions update in place. If a product has no available variant, show persistent out-of-stock text and a neutral Package X icon and disable the cart action. Keep the product details accessible.

Gorgany reference — [Category filters](https://www.gorgany.com/sporiadzhennia/ryukzaky/ryukzaky-dlia-pohodiv)

### Product details, recommendations, reviews, and availability

- Show product photos, price, specifications, and availability. Let shoppers select a variant where applicable and add the chosen variant to the cart.
- When the selected variant is unavailable, disable purchasing and offer an email stock alert in a message below the purchase actions. Let shoppers cancel the dialog or dismiss it by clicking outside it. Confirm the subscription for the selected product or variant and retain the confirmation during the session.
- Include a “You might also like” link in the section navigation and a “Frequently bought together” carousel before Reviews and Questions. Show relevant product pairings, such as a sleeping bag, sleeping pad, and headlamp for a tent. Let shoppers open each recommended product or add it to the cart.
- Place Reviews and Questions at the end of the product page and link to it from the section navigation. Show the rating distribution, filtering by star rating, customer photo previews, and eight reviews at a time.
- The review form collects rating, comment, name, email, and a reply notification preference, with optional advantages, drawbacks, photos, and a YouTube link. Provide a separate form for questions.

### Cart, favourites, and comparison

- Show each cart item's name, brand, selected variant where applicable, quantity, and price. Display the chosen options, such as size and color, so shoppers can distinguish variants of the same product. Provide removal, favourites, comparison, and a signed-in Add to checklist action. Recalculate line prices and the subtotal when quantities change or items are removed. Provide a path to checkout and a catalog link when the cart is empty.
- Keep Favourites and Comparison as separate pages. In the populated comparison, show product characteristics side by side, let shoppers hide identical characteristics or remove products, and link to the catalog to add more products.

### Guest checkout and confirmation

Shoppers can complete checkout without signing in.

1. **Contact details.** Require first name, last name, phone, and email. Keep Continue disabled until the active form is valid. If the contact data is invalid, identify what needs correcting, including an invalid email format.
2. **Delivery.** Let shoppers choose how to receive their order. The pickup example requires a city and pickup location. Keep Continue disabled until the required selections are valid.
3. **Payment.** Let shoppers choose a payment method and place the order. The design shows online card payment and payment on delivery.

Show the steps as an accordion and let shoppers return to earlier steps to edit their entries. Keep the order summary available throughout checkout with item names, quantities, line prices, and subtotal. If submission fails, show a retry action and retain the cart and form entries. After successful submission, show the order number, identify the email used at checkout, and offer delivery tracking, order support, and a return to the catalog. See the implementation requirements for server validation and confirmation email behavior. [Checkout in Figma](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby?node-id=16-134828) · [Confirmation in Figma](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby?node-id=16-118574)

Gorgany references — [Payment](https://www.gorgany.com/oplata) · [Delivery](https://www.gorgany.com/dostavka)

### Customer account and help

- Open the signed-in account on Profile. Let shoppers manage their profile details, add delivery addresses, and choose a default address. Provide views for favourites and gift certificates, including available and redeemed certificates.
- Show order history with item photos, totals, and independent delivery and payment statuses. Offer order tracking and a support form with the order number filled in from order history and order confirmation.
- Cover delivery, payment, returns, and order help in the FAQ. Let guests look up delivery status using their order number and checkout email. Provide separate customer information pages for delivery and payment, returns, contacts, and privacy.

### Checklists

- Make the directory and ready-made checklists public. Use one checklist layout for presets with different trip and season defaults. Let shoppers adjust the conditions, check items, choose products for those items, review individual prices and the “Your kit” total, and add the selected products to the cart together.
- Let signed-in shoppers reach the directory from the account and create and reopen personal lists. In the creation dialog, let shoppers add or rename categories and enter items before saving. Support both tasks with checkboxes and plain notes, and let shoppers add items to a saved list.
- Provide Add to checklist on product cards for signed-in shoppers. Use one dialog to choose the personal list and category. Associate saved lists with their owner.

### Blog and projects

Provide index and detail pages for outdoor articles and Horby projects. Explain Horby's role in each project and how to participate where applicable.

## 5. Non-Functional Requirements

| Area | Requirement | Verification |
| --- | --- | --- |
| Accessibility | Meet WCAG 2.2 Level AA across the storefront, including the complete checkout flow. | Combine automated checks with manual keyboard and screen-reader testing. [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) |
| Performance | Target LCP ≤ 2.5 s, INP ≤ 200 ms, and CLS ≤ 0.1 at the 75th percentile, measured separately on mobile and desktop. | Test home, catalog, and product pages in the lab before launch. Verify the targets with real-user data once enough is available. [Core Web Vitals](https://web.dev/articles/vitals) |
| Responsive design and browser support | Make browsing, search, cart, and checkout usable on phone, tablet, and desktop layouts. Support current stable Chrome, Safari, Firefox, and Edge. | Complete the main shopping flows on iOS Safari, Android Chrome, and the supported desktop browsers. |
| Search visibility | Make public category, product, blog, and project pages crawlable. Provide canonical URLs and an XML sitemap, add product structured data, and exclude cart and checkout pages from indexing. | Inspect representative URLs, sitemap entries, and indexing directives. Validate product markup. [Google Search Central](https://developers.google.com/search/docs/specialty/ecommerce/) |
| Security and privacy | Use HTTPS, validate requests on the server, and keep shopper email addresses and request contents out of application logs. | Verify HTTPS and inspect logs using test requests. |
| Localization | Offer Ukrainian and English throughout the storefront, including navigation, catalog, informational pages, blog, projects, forms, error messages, and order confirmation. Display prices in UAH and format dates and numbers according to the selected language. | Complete the shopping flow and review representative content pages in both languages. |

## 6. Implementation Requirements

The [architecture](architecture.md) currently defines an email-only order request submitted through a Next.js Server Action. It defers order storage, payment processing, and order management. The three-step guest journey requires further technical decisions for server-side checkout, order records and numbers, payment and carrier integrations, tracking, and customer support.

- Validate contact details, selected items and variants, quantities, and delivery and payment selections on the server. Keep the cart and form entries available when submission fails, and support retry.
- Send an order summary to the shopper's checkout email. The email submission flow may report success only after the provider accepts the message. Preserve the cart and form entries if the provider fails. Verify delivery to a test inbox and simulate a provider failure. The choice of email provider and how email delivery fits into the full order lifecycle need technical agreement.
- Define CMS content for category-specific filters, season options, and ready-made checklists. Decide where curated product pairings are maintained during implementation.
- Define authentication and durable storage for customer profiles, addresses, orders, favourites, certificates, and personal checklists.
- Implement submission and moderation for reviews and questions, subscription storage and notification delivery for stock alerts and the newsletter, and live tracking and message handling for order support.

<a id="7-approved-mockup-scope"></a>

## 7. Design References and Coverage

The [Horby Figma file](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby) shows the storefront layout, screen structure, and selected flows. Its Ukrainian base frames cover 320, 640, 1024, 1280, and 1920 px in both themes. Every 1280 px state has a matching 1920 px frame. The expanded category filter examples use 320 and 640 px. On wide screens, center the shared container within 1440 px and align main content with the same left inset as the header and footer. Extend the header and footer backgrounds to the viewport edges. The storefront requires both Ukrainian and English.

Use this specification for shopper behavior and the [design system](design_system.md#sources-and-coverage) for visual and interaction details. The table maps approved requirements with partial Figma coverage to the sections that describe how to build them.

| Approved requirement | Figma coverage | Implementation reference |
| --- | --- | --- |
| Populated comparison | [Empty comparison frame](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby?node-id=16-83493) | [Comparison behavior](#cart-favourites-and-comparison) and [table layout](design_system.md#cart-checkout-and-comparison) |
| Signed-in personal checklist | [Personal checklist sign-in frame](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby?node-id=16-92025). The directory also shows the creation dialog. | [List creation and editing](#checklists) and [form and dialog layouts](design_system.md#checklists) |
| Selected variant in the cart | The cart frame establishes the row layout. Coverage for the selected variant is pending. | [Cart item details](#cart-favourites-and-comparison) |
