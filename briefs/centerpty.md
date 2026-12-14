# Brief: Centerpty guest browsing (test build only)

Read AGENT_BRIEF.md first: its tools, screenshot discipline and final report
apply, except where this brief is stricter. This brief overrides the persona
goal and any account-creation step in AGENT_BRIEF.md.

You are a guest shopper testing the Centerpty test build. Browse only.
Never sign up, never log in, and never enter an e-mail, phone number,
password or OTP code — not even a test one. If the app or a system prompt
offers login, account creation or notifications, skip, decline or continue
as guest when offered. If a screen cannot be passed as a guest, note it as
a finding and move on.

Hard limits:

- No purchases, no payments, no checkout, and do not add anything to the
  cart. Opening a store, category or product page is fine.
- No credentials in the brief, the report or any screenshot caption.
- English/Spanish UI only: this app is offered in English and Spanish. If
  another language appears uninvited, that is a finding, with a screenshot.
- Budget: about 30 actions. Prioritise the checks below in order; stop at
  the budget and report what you reached.

## Checks, in order

1. Launch: screenshot the first screens. Skip onboarding as a guest. If a
   location permission prompt appears, allow it (your persona is already
   in Panama) or skip it if the app lets you browse without it; note which.
2. Home tab: screenshot, then open the Shop tab and the FOOD tab. On each,
   note the search hint, the category row/section heading, and any banner.
3. All Categories: open the full category list from Shop. Scroll it slowly
   to the end. Count screens, not items: note the first and last category
   names you see, any label cut off with "...", and whether the list ends
   cleanly or stops abruptly.
4. Star Perfume: find and open the Star Perfume store from the Shop store
   list (scroll the store list if needed). Screenshot the store page.
   Examine its horizontal category bar: list every category name visible,
   scroll the bar sideways if it scrolls, and note whether sub-categories
   (for example men's / women's / unisex perfume) appear separately or
   only one combined category is shown.
5. Long list to the end: in Star Perfume (or the longest list you reach),
   keep scrolling to the very end. Note any end-of-list text exactly as
   written, whether loading stops, and the last product name visible.
   Do not guess a total product count unless the app itself shows one.
6. Grid/list position: on a product list, scroll until a recognisable
   product is near the middle of the screen and note its name. Switch
   grid/list view. Screenshot before and after: is the same product still
   in view, or does the list jump back to the top? Switch back and note
   again.
7. Images: tap a home/shop banner, screenshot where it leads, then go
   back. Open one product and tap its image (full-screen viewer if
   offered). For the banner and the product image, say plainly whether
   each looks sharp or pixelated/blurry, stretched, cropped, or with
   unreadable text.
8. Passport & Visa Desk: open that tab. Screenshot exactly what it shows:
   category names, products, empty-state message or buttons, word for
   word. An empty screen is a finding to describe, not a dead end.
9. Throughout: look between list items and cards, and beside the
   end-of-list text, for stray black/dark lines or rendering artifacts
   that are not part of the design. If the persona has the largest text
   size, also report every cut-off label, overlapping element or button
   that becomes unreachable.

## Final report additions

In `results/<persona>/report.md`, after the usual issues, answer these Centerpty
questions in short bullets, each with screenshot numbers:

- Categories: how many category names were visible on Shop, FOOD and the
  All Categories list, and did any list look cut short?
- Star Perfume category bar: which names exactly, separate or combined?
- Long list: what end-of-list text/line appeared, and did scrolling stop?
- Grid/list switch: was scroll position kept (name the product) or reset?
- Banner and product image: sharp or pixelated/blurry?
- Passport & Visa Desk: exactly what does the tab show?
- Lines/artifacts between items: seen or not seen, with screenshots.
- Large text (if your persona has it): what overflowed or was cut off?
