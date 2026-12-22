# Figma Design — Bayt Al Bahar (Dubai Restaurant)

## Files

- `dubai-design-board.svg` — Figma-ready board with desktop homepage, mobile homepage, style guide, and reservation form
- `design-spec.md` — exact colours, type, spacing, and components

## How to use in Figma

1. Create a new Figma design file.
2. Drag `dubai-design-board.svg` onto the canvas.
3. Right-click the board and choose **Ungroup** to edit shapes and text.
4. Rebuild the frames as components if your teacher requires a native Figma file.
5. Add real restaurant photos in the image areas.

Figma cannot be generated as a native `.fig` file from code. This SVG board is the closest editable starting point.

## Design spec

### Colours
- Gold `#A8792F`
- Dark brown `#7C5720`
- Cream `#FAF5EA`
- Sand `#E8C98A`
- Ink `#17202A`
- Muted `#667085`
- Border `#E6E8EC`

### Type
- Headings: Playfair Display, 600
- Body: Manrope, 400/600
- Arabic: Cairo, 400/700
- H1 desktop 64–76px; H2 42–52px; body 16–18px, line height 1.65

### Layout
- Desktop 1440px, 12-column grid, 80px margins
- Mobile 390px, 20px margins
- Section padding 88px desktop, 56px mobile
- Card radius 18px; button radius 999px
- Shadow `0 18px 50px rgba(23,32,42,.10)`

### Components
- Header: logo, links, language switcher, WhatsApp
- Hero: eyebrow, H1, paragraph, two buttons, image panel, review card
- Dish card: image, name, description, price
- Review card: stars, quote, avatar, name
- Reservation form: name, phone, date, time, party size, notes, WhatsApp submit
- Footer: logo, links, contact, address, hours

### Arabic version
- `dir="rtl"` and `lang="ar"`
- Cairo font
- Mirror navigation and card order
- Keep prices and phone numbers in Latin digits
- Use `margin-inline-start` and `padding-inline-end`
