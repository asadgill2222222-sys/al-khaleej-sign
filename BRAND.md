# Al Khaleej Sign

## Brand idea

The workshop in Madhab, Fujairah brings shop signs, acrylic work and lettering together. A reed pen stroke, a clear plaque standing away from plaster and a diamond-shaped nuqta give the pages their recurring forms. Pale surfaces and a dark ink colour keep attention on the lettering. Jade and brushed gold mark small details.

## Chalk Acrylic, Sand Gesso, Mist Jade, Khol & Jade

| Token | Hex | Use |
|---|---|---|
| chalk acrylic | #F7F6F3 | main page background |
| sand gesso | #EDE6DA | services and included sections, closing divider |
| mist jade | #E1EBE5 | materials sections and footer |
| khol | #15161A | headings, body text, menu, closing band, step diamonds and floating WhatsApp button |
| jade acrylic | #1F8A6E | decorative nuqta and current menu marker |
| brushed gold | #B89B5E | dividers, standoff dots and step outlines |
| jade deep | #0F5C49 | captions, process line and decorative footer wordmark |
| soft ink | #4B4D52 | secondary text, descriptions |

### Contrast (WCAG, calculated)
| Text colour | chalk acrylic #F7F6F3 | sand gesso #EDE6DA | mist jade #E1EBE5 |
|---|---:|---:|---:|
| khol ink #15161A | 16.73 | 14.58 | 14.82 |
| jade deep #0F5C49 | 7.34 | 6.40 | 6.50 |
| soft ink #4B4D52 | 7.83 | 6.82 | 6.93 |

Chalk text on khol has a contrast ratio of 16.73:1. Deep jade on sand gesso is the lowest text pairing at 6.40:1. The palette check in `qa/contrast.py` reads the tokens in `site.css`.

## Typography

- **Cinzel** sets the wordmark, display headings, navigation and step numbers.
- **Lato** sets the main text and controls. The minimum text size on phones is 16px.
- **Changa** renders the existing Arabic name «خطاط الخليج» in the header, menu and footer. Keep the joined lettering, `lang="ar"` and `dir="rtl"` on each span.

All three WOFF2 files and their licences are in `fonts/`.

## Layout

- **Section edges** use a single tapered qalam stroke with a jade nuqta at its tip. The stroke spans 40% of the section width.
- **Image frames** have square corners, a translucent panel offset by 8px and four small brushed-gold standoffs.
- **Step numbers** sit upright inside khol diamonds with a fine gold line.
- **Photo heroes** fill 100svh on Home and 77svh on inner pages on phones, with a 520px minimum. The heading and short line sit directly over the photo. Home adds “Our story”. The top fade ends at 80px and the bottom scrim follows the text. The centre of each photo retains its brightness. Check the actual images with `qa/hero-contrast.mjs` and `qa/hero-brightness.mjs`.
- **Navigation** pairs the two-line wordmark with Menu. The header becomes solid after the hero. The full-screen menu centres the links on khol, with gold dividers and a jade diamond beside the current page. The faint Arabic name behind the links is decorative. The dialog keeps focus inside, supports Escape and returns focus to Menu.
- **Services** on Home and Services use three linked plaques on sand gesso. Each link contains a photograph, a title and a line of text. The row stacks on phones.
- **Process** sections follow a tapered vertical stroke. Each step has a 4:5 photograph, a number and a description. Photographs alternate sides on desktop and precede the text on phones.
- **Contact** closes each page with a chalk WhatsApp button, phone link, location, map and the “Read our reviews on Google” link on a khol background.
- **Footer** follows the 21st.dev Footer with Big Wordmark component. The name and workshop description share a mist jade band with three groups of links. The groups collapse into disclosure rows on phones. The address and phone sit above the decorative “Al Khaleej” wordmark.
- **Missing pages** use the same navigation, contact section and footer. A short text hero on chalk provides links to Home, Services and Contact.

## Name and contact

Use **Al Khaleej Sign** for the business name. The short form **Al Khaleej** appears in the decorative footer wordmark.

The Contact page gives the full address as Mohammed Bin Matar Street, Madhab, Fujairah. Elsewhere the site uses Madhab, Fujairah. The phone number is [055 816 4020](tel:+971558164020). The owner still needs to confirm that number for [WhatsApp](https://wa.me/971558164020). The [Google Maps listing](https://www.google.com/maps/search/?api=1&query=Al%20Khaleej%20Sign%20-%20%D8%AE%D8%B7%D8%A7%D8%B7%20%D8%A7%D9%84%D8%AE%D9%84%D9%8A%D8%AC&query_place_id=ChIJMS52-9n59D4RXMbce6HX-JY) is also the destination for the reviews link. The Google rating was not read live, so the site shows no rating.

## Pages

Home, Services, Shop signs, Acrylic work, Arabic & English lettering, How a sign is made, Choosing your lettering, Workshop notes, About, FAQ & booking and Contact.

## Services

| # | Page label | File | Image slot | Source |
|---|---|---|---|---|
| 1 | Shop signs | services/shop-signs.html | svc-signs | category sign shop |
| 2 | Acrylic work | services/acrylic-work.html | svc-acrylic | category acrylic store |
| 3 | Arabic & English lettering | services/lettering.html | svc-lettering | name خطاط (calligrapher) |

The 32 image sets in `images/` are “Style inspiration”. They illustrate the materials and processes without claiming the client made the pictured signs.

## Awwwards references

The original design notes drew on the Awwwards descriptions for these references.

| Reference | URL | Design reference |
|---|---|---|
| Vizio - The Sign Company | https://www.awwwards.com/sites/vizio-the-sign-company | The clear service structure and the generous large images of finished signs. |
| Resistenza - Branding, Lettering, Calligraphy and Types | https://www.awwwards.com/sites/resistenza-branding-lettering-calligraphy-and-types | The reverence for letterforms, the calm typographic layout and the single-stroke ornament. |
| Nova Sign Group | https://www.awwwards.com/sites/nova-sign-group | The step-by-step making story for the reed-line process and the direct closing. |

## 21st.dev components

| Section | Awwwards reference | 21st.dev component | URL | Code fetched |
|---|---|---|---|---|
| Header + gallery-wall menu | Resistenza - Branding, Lettering, Calligraphy and Types | @deepaksslibra fluid-menu (Fluid Menu, redrawn as a full-screen centred list) | https://21st.dev/@deepaksslibra/components/fluid-menu | No, design followed, coded fresh |
| Home hero (full-bleed photo, no box) | Vizio - The Sign Company | @ravikatiyar162 hero-section-9 (Hero Section 9, full-bleed photo, text directly on it, NO box or buttons) | https://21st.dev/@ravikatiyar162/components/hero-section-9 | No, design followed, coded fresh |
| Section edges (qalam stroke) | Resistenza - Branding, Lettering, Calligraphy and Types | @balick wave-lines (Wave Lines, as one static tapered SVG stroke, no canvas) | https://21st.dev/@balick/components/wave-lines | No, design followed, coded fresh |
| Brand story / About | Resistenza - Branding, Lettering, Calligraphy and Types | @kedhareswer pigment-experience-ledger (Experience Timeline Section, as a story without dates or years) | https://21st.dev/@kedhareswer/components/pigment-experience-ledger | No, design followed, coded fresh |
| Plaque-row services (home + index) | Vizio - The Sign Company | @felipemenezes098 content-07 (Content Grid With Media and CTA, as three equal plaque cards) | https://21st.dev/@felipemenezes098/components/content-07 | No, design followed, coded fresh |
| How a sign is made / service steps (reed line) | Nova Sign Group | @sean0205 c-stepper-13 (Vertical Descriptive Stepper, as a static reed line with nuqta numerals) | https://21st.dev/@sean0205/components/c-stepper-13 | No, design followed, coded fresh |
| What's included | Vizio - The Sign Company | @shadcnblockscom feature-73 (Feature 73, no icons) | https://21st.dev/@shadcnblockscom/components/feature-73 | No, design followed, coded fresh |
| Finish-details row | Nova Sign Group | @shadcnui-blocks carousel-03 (Carousel 03, as a plain horizontal CSS scroll-snap row, NO autoscroll) | https://21st.dev/@shadcnui-blocks/components/carousel-03 | No, design followed, coded fresh |
| Choosing your lettering / who it's for | Resistenza - Branding, Lettering, Calligraphy and Types | @shadcnspace sortable-05 (Sortable 05, as a static list) | https://21st.dev/@shadcnspace/components/sortable-05 | No, design followed, coded fresh |
| Workshop notes gallery | Vizio - The Sign Company | @ravikatiyar162 masonry-grid-with-scroll-animation (Masonry Grid, static, no scroll animation) | https://21st.dev/@ravikatiyar162/components/masonry-grid-with-scroll-animation | No, design followed, coded fresh |
| FAQ & booking | Nova Sign Group | @felipemenezes098 accordion-14 (Accordion 14) | https://21st.dev/@felipemenezes098/components/accordion-14 | No, design followed, coded fresh |
| Closing + contact | Nova Sign Group | @ravikatiyar162 contact (Contact, WITHOUT any form) | https://21st.dev/@ravikatiyar162/components/contact | No, design followed, coded fresh |
| Footer (Big Wordmark) | Vizio - The Sign Company | @vilqor wordmark-footer (Footer with Big Wordmark, id 46554, restyled in this site's palette and fonts) | https://21st.dev/@vilqor/components/wordmark-footer | Yes, restyled for Al Khaleej Sign |
| Floating WhatsApp | Resistenza - Branding, Lettering, Calligraphy and Types | @muhammad-binsalman shiny-button (Shiny Button, as a single round icon without shine effect, a plain link) | https://21st.dev/@muhammad-binsalman/components/shiny-button | No, design followed, coded fresh |
