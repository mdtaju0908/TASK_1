# Week 1 Task Report: Transforming Wireframes into Static Web Pages

## 1. Project overview

**Project:** Brightside — responsive landing page concept  
**Technologies:** HTML5 and CSS3  
**Files:** `index.html` and `styles.css`

The task brief did not include an actual wireframe image. Therefore, I used a common landing-page structure as the reference concept: a header with navigation, a two-column hero section, a values strip, service cards, an approach section, an about section, a call-to-action, and a footer. The page is a static front-end concept and does not require JavaScript or a back-end service.

## 2. Design decisions

- **Visual hierarchy:** A large headline and clear primary action make the hero section the first point of attention. Smaller section headings and card labels establish the remaining hierarchy.
- **Color palette:** An off-white background, dark charcoal text, and purple accent color create consistent contrast. Soft lavender, peach, and mint surfaces distinguish supporting illustrations and cards.
- **Typography:** Manrope is used for headings and DM Sans for body text. System font fallbacks are included so the page remains readable if the web fonts are unavailable.
- **Spacing and alignment:** A centered maximum-width container keeps content aligned. CSS Grid handles the main two-column layouts and card grid, while Flexbox handles navigation, buttons, and footer alignment.
- **Illustration:** The dashboard-style hero graphic is built from HTML elements and CSS shapes. This avoids reliance on large image assets and keeps the page lightweight.

## 3. HTML structure and accessibility

The page uses semantic elements including `header`, `nav`, `main`, `section`, `article`, and `footer`. Heading levels follow a logical order. Navigation and actions use descriptive links, decorative shapes are hidden from assistive technology, and a skip link helps keyboard users jump to the main content. Visible keyboard focus styles are provided with `:focus-visible`.

## 4. Responsive layout strategy

The stylesheet uses a desktop-first layout with two main breakpoints:

- **At 900px and below:** The content container narrows, the hero illustration scales down, and the trust strip changes to a stacked layout.
- **At 680px and below:** The hero and approach sections become single-column layouts, service cards stack vertically, navigation moves to its own row, and CTA/footer content stacks for smaller screens.
- **At 380px and below:** Button spacing, navigation text, and dashboard details are adjusted for narrow phones.

The layout uses flexible widths, CSS Grid, Flexbox, `clamp()`, and relative units to avoid fixed page widths. A reduced-motion media query also respects the user's operating-system preference.

## 5. Challenges and solutions

| Challenge | Solution |
|---|---|
| Keeping the desktop hero balanced without using a supplied image | Built a lightweight dashboard illustration from HTML and CSS shapes, then adjusted its size at the tablet and mobile breakpoints. |
| Preventing content from overflowing on small screens | Used flexible containers, grid-column changes, wrapping, and smaller-screen spacing rules instead of fixed page widths. |
| Maintaining consistent spacing and colors | Defined reusable CSS custom properties for the palette, fonts, container width, and corner radius. |
| Making the page usable with a keyboard | Added a skip link, clear focus-visible outlines, semantic navigation, and meaningful link labels. |

## 6. Testing checklist

The implementation is designed for review at common viewport widths. Before final submission, open `index.html` in a browser and check these widths using the browser's responsive/device toolbar:

- [ ] Desktop: 1440px wide
- [ ] Laptop: 1024px wide
- [ ] Tablet: 768px wide
- [ ] Mobile: 390px wide
- [ ] Narrow mobile: 320px wide
- [ ] Navigation links scroll to the correct sections
- [ ] No horizontal scrollbar appears at the tested widths
- [ ] Keyboard focus is visible when tabbing through links

## 7. Conclusion

This task demonstrates how a landing-page wireframe concept can be translated into a semantic HTML structure and styled with maintainable, responsive CSS. The design uses reusable variables, clear layout sections, and media queries to provide a consistent experience across desktop, tablet, and mobile screen sizes.

**Note:** As the original wireframe was not attached to the task brief provided, this submission is a complete sample implementation rather than a pixel-for-pixel reproduction of a supplied mockup.
