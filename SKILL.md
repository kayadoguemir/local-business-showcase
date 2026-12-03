---
name: local-business-showcase
description: "Builds a one-file showcase website for a local business (bakery, café, butcher, boutique, barber): a swipeable product stage, WhatsApp ordering and a dark footer with a map."
---

# Local business showcase

The shared style of the websites Doğu Emir Kaya builds and sells to local businesses; it took shape on sites for a dessert shop, a shake bar, a butcher and a barber. Use it when the user says "make it in this style", "in my style" or "build a site for business X". Write the site in the business's own language (usually Turkish; for businesses abroad, the language of that country).

## The signature (all required)

1. **One strong stage (hero = showcase).** It fills the screen (100svh). The product sits in the middle: a cut-out product image (background removed); if there is none, a tilted, rounded photo card. The product changes by swiping, with arrow buttons, with the keyboard and with small round thumbnails.
2. **Each product has its own colour world.** When the product changes, the background gradient, the accent colour and the button colours change together (CSS variables + a 0.9 s GSAP transition).
3. **A giant word behind it.** One word that describes the product (e.g. CROWN, FADE, COCOA) at 8–10 % opacity; it slides out and back in when the product changes.
4. **Floating objects.** Six small SVGs tied to the product (pistachios, syrup drops, scissors, flames…), placed in percentages around the product and drifting slowly; they scatter and gather again when the product changes. Hand-drawn SVG, never emoji.
5. **Left: the title block.** A counter (01 — 06), the category, a two-line italic serif title (each line revealed through a mask), a short description, the price (if known), and "Order" + "Next" buttons.
6. **Right: the order panel (glass).** Quantity, options, an estimated total and a **pre-written WhatsApp message** (`wa.me/NUMBER?text=`). No cart and no payment: orders and bookings always go through WhatsApp.
7. **One "wow" moment.** In the first section after the stage, a scroll scene specific to the business: the section pins and something is built as you scroll (layers of pastry, a cut of meat being portioned, the steps of a haircut). At most one or two such scenes per page.
8. **Product or service list.** Instead of a grid of identical cards, a layout that stands out (tabbed colourful cards, a menu board, a reels wall). Clicking a card switches the stage to that product.
9. **Story + real numbers.** A large serif heading, a short paragraph and three numbers (only ones with a source: founding year, Google rating, followers), plus a scrolling strip of giant outlined letters.
10. **Dark footer.** On the left: address, phone (copied on click), Instagram, Google rating and buttons. On the right: an OpenStreetMap map (dark filter) with a pin showing the logo or profile photo and a pulsing ring. At the very bottom: the brand name in giant letters across the full width.
11. **Mobile.** Product on top, text below; the panel is hidden and a fixed "Order" bar appears at the bottom of the screen; horizontal scroll scenes become cards swiped by hand.

## Workflow

1. **Gather information (never invent).** Business name, logo, colours, address + coordinates, phone/WhatsApp, Instagram, Google rating and review count, products and prices. Sources: the business's website, Google Maps (Chrome), the Instagram profile. Prices, opening hours or claims that cannot be found stay off the site; write "please confirm with the shop" instead. Take the WhatsApp number from the Instagram contact button or from Google Maps, and tell the user which one you used.
2. **Images.**
   - If there are product photos, remove the background (rembg `isnet-general-use`), convert to WebP and embed as base64.
   - Otherwise use Instagram/Google Maps photos and crop away any meme captions (usually keep the top 65 %).
   - Map: in Claude's browser, open a `tile.openstreetmap.org` page, fetch the z=17 tiles from the same origin and build a 1600×1000 WebP centred on the coordinates. Credit "Map © OpenStreetMap contributors" in the footer.
3. **Build the colour worlds.** For each product: four colours (`bg`, `bg2`, `acc`, `deep`) and one giant word. The brand colour must appear in at least one world.
4. **Choose the "wow" moment.** Derive it from the craft: dessert shop → layers stacking up; butcher → the cut; barber → a five-step visit; café → a cup filling. One scene, a pinned section with scroll-driven progress.
5. **Code it.** A single HTML file:
   - GSAP 3.12.5 (cdnjs);
   - Google Fonts: a serif for headings + a sans for body text (e.g. Cormorant Garamond / Instrument Serif + Plus Jakarta Sans);
   - images as base64 WebP.
   Build the stage with CSS grid: `grid-template-rows: auto minmax(0,1fr) auto` (nav / main area / thumbnail strip) and a main area of `minmax(250px,26vw) 1fr 280px`, so nothing overlaps at any screen size. Hide the panel at ≤1180px; switch to the mobile layout at ≤760px or at ≤1000px in portrait.
6. **Check (required, before publishing).** Use Playwright at 9 sizes: 1280×720, 1366×768, 1536×864, 1920×1080, 1024×700, 900×820, 768×1024, 390×844, 360×640. At each size check that:
   - the nav, title block, stage, panel and strip do not overlap (only stage × floating objects is expected);
   - there is no horizontal overflow;
   - there are no console errors.
   Look at the screenshots yourself. Scroll the scroll scene from start to end and confirm the last state is visible. If a library's own scroll tracker misbehaves, use your own value driven by `window.scrollY`.
7. **Publish and hand over.** Publish the page. If the business is not yet a client, add "Design proposal: <designer's name and contact>" to the footer; ask the user for these details and do not store them in the skill. Summarise in two or three sentences and say which information is still unconfirmed.

## Don't

- A cart, a payment form or card details.
- Invented prices, hours, reviews or "the best" claims.
- A dull grid of identical cards; crowds of small uppercase labels above headings.
- Stock photos instead of the product (if the business has no images of its own, ask the user first).
- More than two pinned scroll scenes per page; `filter: blur` on moving elements.
- Sending messages: any message to the business that goes with the site is always shown to the user as a screenshot first.
