# Design System

Horby is a bilingual outdoor gear storefront. Use warm off-white surfaces and forest-green accents in the light theme, with coordinated dark surfaces in the dark theme. Give search and categories prominent placement, keep product information consistently positioned, and give the strongest emphasis to **Add to cart** on product pages and **Place order** at the final checkout step. Gorgany is a reference for combining gear discovery with outdoor editorial content. [Gorgany](https://www.gorgany.com/)

- [Sources and coverage](#sources-and-coverage)
- [Design tokens](#design-tokens)
- [Layout and responsive design](#layout-and-responsive-design)
- [Accessibility and localization](#accessibility-and-localization)
- [Imagery and identity](#imagery-and-identity)
- [Components and states](#components-and-states)
- [Page templates](#page-templates)

## Sources and coverage

Use the Horby Figma file for visual layout, shared components, and the states represented by frames. The Ukrainian base frames cover 320, 640, 1024, 1280, and 1920 CSS px in both themes. Product and support dialogs, account detail states, and checklist dialogs sampled at 1280 px also have a 1920 px frame. Expanded category filters are sampled at 320 and 640 px. Implement and verify the storefront in Ukrainian and English. [Horby in Figma](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby) · [Figma design system](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby?node-id=14-2)

Use this document for design rules and the website specification for shopper behavior, including states with partial frame coverage. The local gallery under `.mockups/` is an optional prototype with illustrative data. Its local importer index lists only 320, 640, 1024, and 1280 px. Use the Figma file and the layout rules below for the 1920 px reference. [Website specification](site_spec.md#7-design-references-and-coverage)

## Design tokens

### Color and appearance

Apply semantic shadcn/ui CSS variables in `app/globals.css`. Use a labelled Dropdown Menu in the header for **Світла** (Light), **Темна** (Dark), and **Системна** (System). Show the current choice and remember it between visits. System follows the device preference and is the default before a shopper chooses a theme. Apply the resolved palette to the entire interface, including overlays and feedback. The gallery's dark homepage preview is at `.mockups/horby-mockups.html#home/dark`. [shadcn/ui Theming](https://ui.shadcn.com/docs/theming)

| Token | Use | Light | Dark |
| --- | --- | --- | --- |
| `background` | Page surface | `#FAF8F3` | `#121C16` |
| `foreground` | Page text | `#202720` | `#F1F1E7` |
| `card` | Card surface | `#FFFFFF` | `#1D2A22` |
| `card-foreground` | Card text | `#202720` | `#F1F1E7` |
| `popover` | Popover surface | `#FFFFFF` | `#213128` |
| `popover-foreground` | Popover text | `#202720` | `#F1F1E7` |
| `primary` | Primary action | `#214C3A` | `#B7DBB9` |
| `primary-foreground` | Text and icons on primary | `#FFFFFF` | `#13241A` |
| `primary-hover` | Hover surface for primary actions | `#193C2C` | `#D2EAD0` |
| `secondary` | Secondary action surface | `#ECE8DF` | `#27382E` |
| `secondary-foreground` | Text and icons on secondary | `#202720` | `#F1F1E7` |
| `accent` | Highlight and hover surface | `#ECE8DF` | `#324A3B` |
| `accent-foreground` | Text and icons on accent | `#202720` | `#F1F1E7` |
| `muted` | Subdued surface | `#F5F3EE` | `#2B3B32` |
| `muted-foreground` | Supporting text | `#4E5A50` | `#BFCBBF` |
| `border` | Decorative border | `#D7D2C8` | `#43574A` |
| `input` | Form control outline | `#69766A` | `#769080` |
| `ring` | Keyboard focus outline | `#32664E` | `#BDE4A8` |
| `destructive` | Destructive action and error text | `#A0332B` | `#FFC2B7` |
| `destructive-background` | Error message surface | `#FFF5F2` | `#3D2B27` |
| `destructive-border` | Error outline | `#A0332B` | `#B87569` |

### Typography

Use Manrope for headings and Inter for descriptions, prices, navigation, buttons, and forms. The scale gives font size, line height, and letter spacing in px. Use the base text styles below with component-specific exceptions such as the homepage hero and category banners. The inspected desktop H1 shows a line height of 54.2 px in Figma, which rounds the 54.24 px style definition. [Desktop H1 in Figma](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby?node-id=16-92032)

| Style | Typeface and weight | Size / line height | Letter spacing |
| --- | --- | --- | --- |
| H1, mobile | Manrope ExtraBold (800) | 32 / 36.16 | −1.44 |
| H1, desktop | Manrope ExtraBold (800) | 48 / 54.24 | −2.16 |
| H2, mobile | Manrope ExtraBold (800) | 24 / 27.12 | −0.72 |
| H2, desktop | Manrope ExtraBold (800) | 32 / 36.16 | −0.96 |
| Body | Inter Regular (400) | 16 / 24 | 0 |
| Small text | Inter Regular (400) | 14 / 21 | 0 |

Both families support Ukrainian Cyrillic and Latin and are available under the SIL Open Font License. [Manrope license](https://github.com/google/fonts/blob/main/ofl/manrope/OFL.txt) · [Inter license](https://github.com/google/fonts/blob/main/ofl/inter/OFL.txt)

### Spacing and shape

| Foundation | Value |
| --- | --- |
| Spacing | 4, 8, 12, 16, 24, 32, 48, and 64 px |
| Corner radius | 8 px for controls, 12 px for cards, and 99 px for pill-shaped badges |
| Elevation | Borders on resting cards and subtle shadows on overlays |

## Layout and responsive design

Use a centered container with a maximum width of 1440 px for the main content and the inner content of the header and footer. At 1920 px, a container at its maximum width has 240 px of outer space on each side. On wider viewports, the outer space grows evenly. Header and footer backgrounds extend to both viewport edges. The foundation is mobile-first and uses Tailwind CSS 4. [Tailwind responsive design](https://tailwindcss.com/docs/responsive-design)

| Viewport | Padding inside the container on each side |
| --- | --- |
| Below 40 rem | 16 px |
| From 40 rem (sm) | 24 px |
| From 64 rem (lg) | 32 px |

At the 320, 640, 1024, and 1280 px reference widths, the main region spans the viewport. At every reference width, including 1920 px, align main content with the shared left inset of the header and footer. Let banners, product grids, and wide panels use the space between the shared insets. Keep long text and compact forms at a readable width on the same left alignment.

Catalog, category, and search listings offer list, three-column, and four-column controls. List mode uses one column with the product image beside the details. The 640 px backpack frame shows three columns and a collapsed filter disclosure. The three-column mode uses one column below 640 px. The four-column mode uses two below 640 px, three from 640 to 1023 px, and four at wider widths. Reflow card actions within each card as its width narrows. Homepage, related-product, and editorial carousels use their own horizontally scrollable rails with previous and next controls and pagination. [Backpack catalog in Figma](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby?node-id=16-134824)

At 320 and 640 px, keep main navigation links inline and allow them to wrap. Keep search and cart accessible, letting search take a separate row where needed. In catalog, category, and search listings, expand filters in the page flow at narrow widths and retain selections when the disclosure closes. On desktop, show filters in a sidebar beside the results. Use Accordion for individual filter groups.

Stack the product gallery above the purchase details below lg and place them side by side from lg. Stack the cart or checkout form above the order summary at narrow widths and place the summary alongside at wide widths. Apply the shared container to informational and confirmation pages and to loading, empty, and error states.

<a id="5-accessibility-and-localization"></a>

## Accessibility and localization

Follow the accessibility target in the [website specification](site_spec.md).

| Area | Design rules |
| --- | --- |
| Keyboard and focus | Keep navigation, filters, carousels, cart controls, and checkout keyboard-operable. Use a visible `ring` with a 2 px offset. Return focus to the trigger when a dialog or Sheet closes. |
| Contrast and feedback | Verify text, controls, and focus indicators against their actual surfaces in both themes. Convey availability, errors, and success with text alongside color. |
| Labels and forms | Give fields visible labels and icon-only controls accessible names in the active language. Place errors next to the relevant fields and preserve entered values when submission fails. |
| Language switching | Label the options **Українська** and **English**. Keep shoppers on the equivalent page and set the document language to match. |
| Localized layouts | Allow labels, buttons, and navigation to wrap. Keep prices in UAH and format numbers and dates for the active locale. |

Check each distinct page layout at 320, 640, 1024, 1280, and 1920 CSS px in both languages and both themes. Verify that any horizontal scrolling is contained in its intended component. Combine automated accessibility checks with manual keyboard and screen-reader testing, including on catalog, product, cart, and checkout flows. [WCAG 2.2](https://www.w3.org/TR/WCAG22/) · [Next.js Internationalization](https://nextjs.org/docs/app/guides/internationalization)

## Imagery and identity

Use neutral backgrounds and consistent product crops. Fit gear inside the catalog image area so that its shape remains visible. Use outdoor scenes that show gear in use for the homepage, category banners, blog, and projects. Use consistent image proportions within each listing, a 16:9 image with a caption for article figures where appropriate, and a scrim over banner photography where needed for readable overlay text. Give meaningful images localized alternative text and use empty alternative text for decorative images. The gallery uses Gorgany product photographs as references and illustrates prices and stock with demo data.

Use the Horby wordmark alone in the header. In the green footer, place the light hills emblem beside the same wordmark. The wordmark uses Manrope 800 with tight letter spacing. On hover, underline the footer wordmark with a gap at the descender of the “y.” The logo concept shows the two-hill emblem with a winding trail on light and dark backgrounds and on a hiking mug, backpack, notebook, waist pack, and phone case. See `.mockups/horby-mockups.html#brand-concept`.

The [logo exports](../public/logo/) include the wordmark (`horby-wordmark`), the hills above the wordmark (`horby-logo`), and the hills emblem (`horby-icon`). Each is available in forest green and in white for dark backgrounds. White filenames add `-for-black` before the extension. Both colors are available as outlined SVG, transparent PNG, and transparent WebP.

## Components and states

The Figma design system contains three shared component sets. Header and Footer each have a variant for the five base widths in both themes. Product Card has a shared master in each theme, with layout adaptations shown through page instances. Use shadcn/ui React components and composition patterns for the corresponding controls and apply the same tokens to custom UI. Use Lucide icons through `lucide-react`, with consistent icons and localized accessible names for the same action. [Figma design system](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby?node-id=14-2) · [Lucide](https://lucide.dev/) · [Lucide license](https://lucide.dev/license)

| Shared set | Composition |
| --- | --- |
| Header | Use three full-width tiers. Place the subtle outdoor icon pattern only behind the middle tier with the wordmark and search. At 640 px and wider, the utility row has links for delivery and payment, returns, contacts, and FAQ. Below 640 px, the row contains only the language and appearance Dropdown Menus, in that order and aligned to the right. The middle tier contains the wordmark, search Field and Input, and quick actions for account, checklists, favourites, comparison, and cart. Place Lucide List Checks immediately after the account control. The main navigation tier has no top divider and marks the current section. Use Breadcrumb below the header where the route needs it. |
| Footer | Extend the background and subtle outdoor icon pattern to both viewport edges. Center the footer content within the shared container. Group customer care, catalog, and community links beside the brand, contact and social information, and newsletter. Set links smaller than group headings and use a light divider above the copyright and privacy row. Use a labelled email Field and Input with a Button and submission status. Keep an 8 px gap between the email input and the button at every width, including 1920 px and wider. Below 600 px, use two link columns and a full-width newsletter row. On short pages, keep the footer at the viewport bottom. |
| Product Card | Compose Card, Badge, Button, and Tooltip around a photo, name, brand, rating, availability, and price. Extend the product link across the card surface and keep other controls outside the link. Use the File Text icon with an accessible tooltip on the details link. On wider cards, let the cart action fill the rest of the row. Stack the actions on compact cards when space is limited. Use Heart and Scale for favourites and comparison with a visible pressed state. Show List Plus before Favourite for signed-in shoppers. |

| State | Treatment |
| --- | --- |
| Focus, hover, and selection | Keep visible keyboard focus distinct from hover and selection. Use a subtle hover tint for review controls, and communicate selection with the appropriate current, checked, or pressed state. |
| Errors and retry | Use destructive tokens and localized text. Associate field errors with their inputs and offer retry where a failed operation can be repeated. Keep entered values available. |
| Unavailable stock | Use a neutral Badge with Lucide Package X and visible text. Put it at the upper left when the card has room and in the card body on compact cards and list layouts. Keep product details, favourites, and comparison available. |
| Disabled action | Keep the label legible and distinguish the disabled appearance. Disable unavailable purchase actions and prevent continuation until the required checkout inputs are valid for the step. |
| Loading and empty content | Keep the page structure, announce loading, and explain empty results or saved lists. Offer a relevant next action, such as clearing filters, changing the search, or returning to the catalog. |
| Dialogs and sheets | Use Dialog for focused forms and confirmations and Sheet for model selection. Give each overlay a title and a reachable close action, trap focus, and lock background scrolling. Fit within the mobile viewport, let the body scroll independently, and keep controls reachable when labels wrap or the keyboard is open. |

## Page templates

### Home, category selection, and listings

Use an outdoor hero, an icon-based category grid, a brand strip, and separate product and editorial carousels on the homepage. Below 600 px, place the brand strip below the grid and let it scroll horizontally. At wider widths, place it beside the grid and scroll vertically. Respect reduced-motion preferences in the brand strip and carousels.

On the category hub, give each card a heading link and three quick-filter links. In the resulting listing, show the chosen quick filter as a removable pill. Use category banners, Checkbox groups, searchable brand options, a Slider with price inputs, and Select for sorting. Show the result count and view controls together, with **Show more** and the number shown below the cards.

### Product details

Pair the main image and thumbnails with price, availability, and labelled variant controls such as color swatches and sizes. Use an Accordion for service information. Give unavailable products a stock alert link below the purchase actions and open a short email Dialog. Use the shared Card and Carousel patterns for **Frequently bought together**.

Use Tabs for reviews and questions. Place the rating summary and filters beside the review feed at desktop widths and stack them on smaller screens. Use Cards for entries, Radio Group for review ratings, and labelled Fields in the review and question dialogs. Put review photos in a horizontal strip, open individual photos in a Dialog, and let photo-picker controls wrap on compact screens.

### Cart, checkout, and comparison

Cart rows show the product thumbnail, title, quantity controls, and line total. Place comparison and favourite controls beside removal, sharing the product card icons and pressed states. Display the selected variant in the row. The dark 1280 px cart frame establishes the row and summary layout, and the variant display is an agreed requirement with incomplete frame coverage.

Use a three-step checkout Accordion for contacts, delivery, and payment, with a separate order summary. Completed steps use a Lucide Check on a primary marker, with the paired foreground color supplying contrast in both themes. On wide layouts, align the primary action at the end of the row. Keep invalid fields and retry feedback within the form. Give successful checkout a dedicated confirmation layout with the order number and next actions. [Checkout in Figma](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby?node-id=16-134828) · [Confirmation in Figma](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby?node-id=16-118574)

For a populated comparison, use a Table with one column per product and group the values by characteristic. Use full-width feature labels in the compact layout and keep horizontal scrolling within the table region. The website specification defines the controls for the table. Use the shared product cards for favourites and a contextual action for an empty saved list. [Comparison requirements](site_spec.md#cart-favourites-and-comparison) · [Empty comparison in Figma](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby?node-id=16-83493)

### Blog, projects, account, and help

Use one column on narrow blog and project listings and a grid on wider screens. Keep article and project detail text in a reading column up to 65 ch wide. Use a flex row for each article contents link, align the Lucide Hash icon with the top of the label, and leave an 8 px gap so wrapped labels share a left edge. The gallery's overnight hike article uses original copy and links to Gorgany PRO for further reading.

Use account navigation for profile, delivery addresses, orders, favourites, and certificates. On mobile, keep the navigation in a single horizontal row with scroll controls and use a muted active state. Use a separate Accordion for order history. Give available certificates a 2 px secondary border and give redeemed certificates a neutral card with visible status. Use an Accordion for the FAQ and contextual Dialogs for order tracking and support contact.

### Checklists

Use Cards in the public directory and radio-style options for trip conditions. Lay out trip detail accordions in independent columns on wide screens so opening one group leaves the other column in place. Use a Checkbox to include a product in the kit and a Sheet to choose a model. Put the list and priced kit summary with its add-to-cart action side by side on wide screens and stack them on narrow screens.

For signed-in shoppers, align the create action at the end of the directory title row. Use collapsible categories and labelled Input and Select controls for repeatable items in the creation Dialog. On narrow screens, stack the item input above the type selector and remove action. Render informational notes as text and tasks with checkboxes, including when shoppers reopen a saved checklist and add items. From a product card, open a Dialog with separate labelled Select fields for the shopper's checklist and its category. [Checklist requirements](site_spec.md#checklists) · [Personal checklist sign-in frame in Figma](https://www.figma.com/design/kFd9vVgOyR0iWNPrE0OYHj/Horby?node-id=16-92025)
