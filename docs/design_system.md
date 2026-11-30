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
