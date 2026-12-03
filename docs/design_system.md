# Design System

## 1. Visual Direction

Horby should feel practical, calm, and approachable. Shoppers should be able to find gear quickly, compare products, and see what to do next.

| Area | Direction |
| --- | --- |
| Catalog | Give categories and search prominent placement. Keep names, prices, and availability in consistent positions on product cards. |
| Photography | Use neutral backgrounds and consistent crops in the catalog. Show gear in use outdoors on the homepage, blog, and project pages. |
| Visual identity | Pair warm off-white surfaces with a forest-green accent, clear Ukrainian and English typography, and simple icons. |
| Primary actions | Give the strongest accent to **Add to cart** on product pages and **Send request** on the request form. |

[Gorgany](https://www.gorgany.com/) is a reference for combining gear discovery with outdoor editorial content.

## 2. Design Tokens

Use semantic shadcn/ui CSS variables in `app/globals.css`. The palette defines the light theme. Dark mode remains an open decision. [shadcn/ui Theming](https://ui.shadcn.com/docs/theming)

### Color palette

| Use | Token | Value |
| --- | --- | --- |
| Page background and text | `background` / `foreground` | `#FAF8F3` / `#202720` |
| Cards and popovers | `card`, `popover` / corresponding foregrounds | `#FFFFFF` / `#202720` |
| Primary actions | `primary` / `primary-foreground` | `#214C3A` / `#FFFFFF` |
| Secondary actions and hover surfaces | `secondary`, `accent` / corresponding foregrounds | `#ECE8DF` / `#202720` |
| Muted surfaces and supporting text | `muted` / `muted-foreground` | `#ECE8DF` / `#4E5A50` |
| Destructive actions | `destructive` / text on filled controls | `#A0332B` / `#FFFFFF` |
| Decorative borders | `border` | `#D7D2C8` |
| Form field outlines | `input` | `#69766A` |
| Keyboard focus | `ring` | `#32664E` with a 2 px offset |

The listed text and background pairs meet WCAG AA contrast for normal text. Verify contrast for individual component states when defining them. [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

### Typography

| Role | Typeface | Use |
| --- | --- | --- |
| Accent | Manrope, 700–800 | Page and section headings. [Google Fonts](https://fonts.google.com/specimen/Manrope) |
| Body | Inter, 400–600 | Product descriptions, prices, navigation, buttons, and forms. [Google Fonts](https://fonts.google.com/specimen/Inter) |

Both typefaces support Ukrainian Cyrillic and Latin and are available for commercial use at no cost under the SIL Open Font License. [Manrope license](https://github.com/google/fonts/blob/main/ofl/manrope/OFL.txt) · [Inter license](https://github.com/google/fonts/blob/main/ofl/inter/OFL.txt)

Values are font size / line height.

| Style | Mobile | Desktop |
| --- | --- | --- |
| H1 | 32 / 40 px | 48 / 56 px |
| H2 | 24 / 32 px | 32 / 40 px |
| Body | 16 / 24 px | 16 / 24 px |
| Small text | 14 / 20 px | 14 / 20 px |

### Spacing and shape

| Foundation | Value |
| --- | --- |
| Spacing | 4, 8, 12, 16, 24, 32, 48, 64 px |
| Corner radius | 8 px for controls, 12 px for cards, fully rounded for badges. |
| Elevation | Use borders for resting cards and subtle shadows for overlays. |

## 3. Layout and Responsive Design

Apply these layout and responsive rules to every storefront route in both languages, including the homepage, informational pages, confirmation pages, and loading, empty, and error states. Use shadcn/ui components and composition patterns wherever they cover the required interface, and apply the same design tokens and responsive behavior to custom components. Use Tailwind CSS 4 for mobile-first containers, grids, and breakpoints. [Tailwind responsive design](https://tailwindcss.com/docs/responsive-design)

### Container and breakpoints

Use a centered content container with a maximum width of 80 rem. Full-width backgrounds can extend to the viewport edges while their content follows the shared container.

| Viewport | Horizontal padding | Product grid |
| --- | --- | --- |
| Below 40 rem | 16 px | 1 column |
| From 40 rem (sm) | 24 px | 2 columns |
| From 64 rem (lg) | 32 px | 3 columns |
| From 80 rem (xl) | 32 px | 4 columns |

### Storefront layouts

| Area | Responsive behavior |
| --- | --- |
| Header | Keep search and cart accessible at every width. Below lg, open the main navigation in a shadcn/ui Sheet. From lg, show the main navigation inline and use Navigation Menu for categories. |
| Catalog and search | Below lg, open filters in a Sheet and retain selections when it closes. From lg, place filters in a sidebar next to the grid. Use Accordion for filter groups where needed. |
| Product page | Stack the gallery above the product details below lg. From lg, place them side by side. |
| Cart and request form | Stack the cart or form above its summary below lg. From lg, show the summary alongside the main content. |
| Blog and projects | Use a single-column list on narrow screens and a grid on wider screens. Keep article and project detail text in a reading column up to 65 ch wide. |

Check every distinct storefront page layout at 320, 640, 1024, and 1280 CSS px in Ukrainian and English. Verify that the layout has no unintended horizontal scrolling and that keyboard focus returns to the trigger when a Sheet closes. [shadcn/ui Sheet](https://ui.shadcn.com/docs/components/sheet) · [shadcn/ui Navigation Menu](https://ui.shadcn.com/docs/components/navigation-menu)

## 4. Icons

Use Lucide icons through `lucide-react` for shadcn/ui and custom storefront components. Use the same icon for the same action across the storefront. Give icon-only controls an accessible label in the active language. [Lucide](https://lucide.dev/) · [License](https://lucide.dev/license)

## 5. Accessibility and Localization

Follow the accessibility target in the [website specification](site_spec.md).

| Area | Design rules |
| --- | --- |
| Keyboard and focus | Keep menus, filters, cart controls, and the request form usable with a keyboard. Show a visible focus indicator. Return focus to the trigger when a dialog or Sheet closes. |
| Contrast and feedback | Use the approved color tokens and verify contrast in each component state. Communicate availability, errors, and success with text alongside color. |
| Labels and forms | Give fields visible labels and icon-only controls accessible names in the active language. Place errors next to the relevant fields and preserve entered values when submission fails. |
| Language switching | Label the options **Українська** and **English**. Keep shoppers on the equivalent page when they switch languages. Set the document language to match the active locale. |
| Localized layouts | Allow labels, buttons, and navigation text to wrap where needed. Check both languages at narrow and wide widths. Keep prices in UAH and format numbers and dates for the active locale. |

Verify these rules in both languages on the catalog, product page, cart, and request form. Combine automated accessibility checks with manual keyboard and screen-reader testing. [WCAG 2.2](https://www.w3.org/TR/WCAG22/) · [Next.js Internationalization](https://nextjs.org/docs/app/guides/internationalization)

## 6. Imagery

*To be documented in a future update.*

## 7. Components and States

*To be documented in a future update.*

## 8. Storefront Patterns

*To be documented in a future update.*

## 9. Review gallery refinements

The local Horby mockup gallery (`.mockups/horby-mockups.html`) previews the three-tier header, icon-based category grid, brand strip, carousel controls, grouped footer links, and account, favourites, and comparison states. Use the Horby wordmark by itself in the header. In the green footer, place the light hills emblem beside the same wordmark. On short routes, the shared layout keeps the footer at the viewport bottom. On the homepage, the brand strip scrolls horizontally below the category grid at widths under 600 px and vertically beside it at wider widths.

The account, comparison, favourites, newsletter and category taxonomy are prototype proposals pending review. The gallery uses Gorgany product photography as reference material, with illustrative prices and stock. The overnight-hike article uses original copy and links to Gorgany PRO for further reading.

### Approved review iteration

The gallery presents guest checkout in three steps and a separate customer account with profile, delivery addresses, orders, favourites, and certificates. It also previews category banners, configurable filter controls, catalogue view modes, product swatches and service accordion, and carousel pagination. The review uses in-memory data. Carrier, payment, email, authentication, and CMS integrations are represented by mockup controls.

### Storefront components

Use shadcn/ui as the shared component foundation for the storefront and customer account. Apply the Horby tokens to Button, Card, Field, Input, Checkbox, Radio Group, Slider, Dropdown Menu, Dialog, Accordion, Badge, Breadcrumb, Table, and Carousel. Use Lucide for interface icons. The standalone review gallery represents these components with shared HTML controls and design tokens. The Next.js implementation will use the shadcn/ui React components.

Product cards use a shared layout with rating, favourites, comparison, cart, and details. The checkout and order history use separate accordions. The header and footer use a subtle outdoor icon pattern.

### Interaction and alignment refinements

The review gallery shares shadcn/ui patterns and Horby tokens across the storefront. Product cards use a link across the card surface with independent button actions. On wide screens the main action sits at the end of its row. Compact comparison uses a product column per item and full-width feature labels. Mobile account navigation remains a single row with scroll controls. Completed checkout steps use a white Lucide Check on the primary colour.

### Reviews, stock, and help

Use shadcn/ui Tabs, Card, Dialog, Field, and Radio Group patterns for product reviews and questions. Place the rating summary and filter beside the review feed at desktop widths and stack them on smaller screens. Use a horizontally scrollable strip for review photos and a dialog for a larger view. Use Horby typography and colours with Lucide icons throughout.

Show unavailable stock with a neutral Badge, a Lucide Package X icon, and text visible without interaction. Place the badge at the upper left when the card has room and in the card body on compact cards and list layouts. Keep the product link and save actions enabled. Place the stock alert below the purchase actions on product details, using a text link to a short email dialog. Use the Accordion pattern for the FAQ and a contextual Dialog for tracking or contacting support from an order.

The footer keeps its icon pattern visible behind the content and uses a light divider. Footer links use smaller type than their column headings. Below 600 px the footer groups links into two columns and gives the newsletter form its own full-width row. Product card details use the File Text icon with an accessible tooltip, and the cart action fills the remaining row width.

Use a light hover tint for review controls while preserving visible focus and selected states. Give the photo picker room to wrap on compact screens. Reuse the existing Card and Carousel patterns for complementary products. Use a muted active account navigation state, a 2 px secondary border for available certificates, and a neutral card with a visible status for redeemed certificates.

### Logo and checklist concepts

The local logo preview (`.mockups/horby-mockups.html#brand-concept`) pairs a two-hill mark and a winding trail with the wordmark “Horby”. The shared wordmark uses Manrope 800 with tight letter spacing. Hovering over the footer logo underlines the wordmark and leaves a gap where the “y” descends. The preview shows the full mark on light and dark surfaces and on a hiking mug, backpack, notebook, waist pack, and phone case. The emblem was made with built-in ImageGen as a single-color mark with a trail cut out between low rolling hills. The product photography was generated from a brief for blank surfaces, warm neutral and gray-green backdrops, and soft directional light.

The standalone [logo exports](../public/logo/) include the wordmark (`horby-wordmark`), the hills above the wordmark (`horby-logo`), and the hills emblem (`horby-icon`). Each comes in forest green and in white for dark backgrounds. White filenames end in `-for-black` before the extension. Both colours are available as outlined SVG, transparent PNG, and transparent WebP.

Use Card patterns for links in the checklist directory and radio-style choices for trip conditions. Lay out the detail accordions in independent vertical columns so opening a group does not create a gap in the other column. Use a Checkbox to include a product in the kit and a Sheet to choose a model. Keep the list and order total in separate columns on large viewports and stack them on narrow screens. The local notes are in `.mockups/gear-checklist-concepts.md`.

Use a labelled Dropdown Menu for the Light, Dark, and System choices. Apply the selected appearance via semantic tokens across the gallery. Open `.mockups/horby-mockups.html#home/dark` for the local homepage preview. Keep the top edge of the main navigation open without a divider. Modal dialogs and sheets lock background scroll while allowing their own content to scroll.

Use category cards with a heading link and three quick-filter links. Show the selected quick filter as a removable pill on the product listing. Use Lucide List Checks in the header immediately after the profile, and List Plus before Favourite on shared product cards for signed-in shoppers. The product dialog uses two labelled Select fields for the personal checklist and its category. Align the create action to the right of the directory title. In the creation dialog, use collapsible categories with labelled Input and Select fields for repeatable items. Stack the item input above the type selector and remove action on narrow screens. Render informational checklist notes without a checkbox.

Cart rows place comparison and favourite actions beside removal. These controls share the product card selection state and use the same Lucide icons and pressed styles.

Each article contents link uses a single flex row. The Hash icon aligns with the top of the label with an 8 px gap, and all labels start at the same left edge.
