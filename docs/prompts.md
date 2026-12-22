# Copy-Paste Prompts for Claude or Google AI Studio

## 1. Rawalpindi salon — full website prompt

Build a complete, responsive 6-page website for a salon in Rawalpindi called **Noor Hair & Beauty Studio**.

Business details:
- Address: 12-B, Saddar, Rawalpindi, Punjab
- Phone/WhatsApp: +92 300 1234567
- Hours: Mon–Sat, 10:00 AM – 8:00 PM
- Services: haircut and styling, bridal makeup, facial and skin, hair colour, party makeup, threading and waxing
- Starting prices: PKR 3,500; PKR 25,000; PKR 4,500; PKR 6,000; PKR 8,000; PKR 500
- Audience: women and families in Rawalpindi
- Tone: warm, elegant, trustworthy, not salesy

Pages: Home, Services, Gallery, About, Contact, Privacy Policy.

Design:
- Deep rose #8B3A5B, soft blush #FBF1F3, warm accent #E8B4B8
- Playfair Display headings, Manrope body
- Sticky header, mobile menu, rounded cards, soft shadows
- Hero with a strong headline and two buttons
- Fully responsive at 360px, 768px, and 1440px

Functionality:
- WhatsApp button on every page linking to https://wa.me/923001234567
- Contact form that opens WhatsApp with name, phone, service, date, time, and notes
- Google Maps embed for Saddar, Rawalpindi
- Click-to-call and email links
- Unique title and meta description per page
- Accessible form labels

Output separate HTML files, one CSS file, one JavaScript file, and a README.

## 2. Islamabad dental clinic — full website prompt

Build a complete, responsive 5-page website for a dental clinic in Islamabad called **Cedar Dental Care**.

Business details:
- Address: Office 4, F-11 Markaz, Islamabad
- Phone/WhatsApp: +92 51 123 4567
- Hours: Mon–Sat, 9:00 AM – 7:00 PM
- Treatments: check-up, whitening, fillings, root canal, braces and aligners, kids dentistry
- Starting prices: PKR 2,500; PKR 18,000; PKR 4,000; PKR 18,000; consultation PKR 3,000; PKR 2,000
- Audience: families and nervous patients
- Tone: calm, clear, friendly

Pages: Home, Treatments, About, Contact, Privacy Policy.

Design:
- Teal #1C6B73, pale mint #EEF8F8, aqua accent #8FD3D8
- Playfair Display headings, Manrope body
- Clean clinical design, rounded cards, plenty of white space
- Hero with a reassuring headline and WhatsApp booking button
- Trust section with experience, sterilisation, and emergency slots

Functionality:
- WhatsApp button linking to https://wa.me/923001234567
- Appointment form that opens WhatsApp
- Google Maps embed for F-11 Markaz
- Click-to-call and email links
- Basic SEO and accessible forms

Do not make fake medical claims or guarantees.

## 3. Dubai restaurant — English website prompt

Build a complete, responsive 7-page website for a contemporary Gulf restaurant in Dubai called **Bayt Al Bahar**.

Business details:
- Address: Shop 8, Al Seef, Dubai Creek
- Phone/WhatsApp: +971 50 123 4567
- Hours: daily, 12:00 PM – 12:00 AM
- Cuisine: contemporary Gulf and Arabic
- Menu: lamb ouzi AED 145, hammour AED 95, mezze AED 65, chicken machboos AED 75, kunafa AED 38, Arabic coffee AED 22
- Audience: residents, families, and tourists near Dubai Creek
- Tone: warm, premium but relaxed

Pages: Home, Menu, Gallery, About, Reservations, Contact, Privacy Policy.

Design:
- Gold #A8792F, dark brown #7C5720, cream #FAF5EA, sand #E8C98A
- Playfair Display headings, Manrope body
- Premium editorial layout, large hero headline, elegant menu list
- Sticky header with language switcher and WhatsApp button
- Fully responsive

Functionality:
- WhatsApp reservation button linking to https://wa.me/971501234567
- Reservation form that opens WhatsApp with date, time, party size, and notes
- Google Maps embed for Al Seef, Dubai Creek
- Menu with prices and dietary notes
- Restaurant schema markup and accessible forms

## 4. Arabic version prompt for the Dubai restaurant

Create the Arabic version of the Bayt Al Bahar website. Use the same design system, but make it a proper right-to-left Arabic website, not a translated copy.

Requirements:
- Set `lang="ar"` and `dir="rtl"` on every Arabic page
- Use the Cairo font
- Translate navigation, headings, buttons, forms, menu descriptions, and footer into natural Gulf Arabic
- Mirror navigation, cards, buttons, and directional icons
- Keep logos, photos, phone numbers, and prices in their normal direction
- Use logical CSS properties such as `margin-inline-start` instead of `margin-left`
- Test mixed Arabic and English text, especially prices and phone numbers
- Keep pages: الرئيسية، القائمة، المعرض، من نحن، الحجز، اتصل بنا، الخصوصية
- Add a language switcher back to English
- Put the Arabic pages in an `/ar/` folder with working links

## 5. Figma design prompt for the Dubai restaurant

Design a polished desktop and mobile homepage for **Bayt Al Bahar**, a contemporary Gulf restaurant on Dubai Creek.

Brand: premium, warm, relaxed.
Colours: gold #A8792F, dark brown #7C5720, cream #FAF5EA, sand #E8C98A.
Headings: Playfair Display. Body: Manrope.

Frames:
1. Desktop homepage, 1440px
2. Mobile homepage, 390px
3. Desktop menu page, 1440px
4. Reservation form component
5. Colour and typography style guide

Homepage sections:
- Sticky navigation with logo, links, language switcher, WhatsApp button
- Hero with large headline, paragraph, two buttons, and image area
- Three signature dishes
- Story section with image and text
- Guest reviews
- Reservation call-to-action
- Footer with address, hours, and contact

Use a 12-column grid, 8px spacing system, rounded cards, and soft shadows. Name layers clearly.

## 6. Final polish prompt

Review the website and fix these issues:

- Mobile menu opens and closes correctly
- Every link works and no page is broken
- All forms have accessible labels
- Spacing is clean at 360px width
- WhatsApp buttons use the correct number
- Every page has a unique title and meta description
- Unused CSS and JavaScript are removed
- Colour contrast passes accessibility checks
- Arabic pages are truly RTL, not just translated
- Add a favicon and Open Graph image
- Content is still readable with JavaScript disabled

Return the corrected files and a short list of changes.
