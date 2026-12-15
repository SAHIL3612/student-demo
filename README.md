# PAYAL MANDAP DECORATION & CATERING SERVICES — Royal Wedding Experience

A luxury, mobile-first Indian wedding digital welcome experience and matching printable entrance QR board.

## Files Included

- [`index.html`](index.html) — Mobile-friendly 6-screen interactive celebration experience:
  1. **Brand Welcome** (`PAYAL MANDAP DECORATION & CATERING SERVICES`) with golden glow & falling petals
  2. **Divine Blessings** — Lord Ganesha artwork with *"With the Divine Blessings"*
  3. **Wedding Couple** — Indian bride & groom showcase with *"Celebrating Love, Happiness & Togetherness"*
  4. **Lucky Spin Wheel** — 4 equal sections (*Better Luck Next Time*, *Blessings Note*, *Surprise Gift*, *Lucky Star*), top golden pointer, celebratory popup, and 1-spin replay restriction
  5. **Guest Feedback** — Interactive 5-star rating & message form
  6. **Thank You & Contact Information** — Functional **Call Now** (`tel:`) and **WhatsApp** (`https://wa.me/`) buttons
- [`board.html`](board.html) — Physical Wedding Welcome Board with a real scannable QR code, royal maroon/gold/ivory palette, floral borders, and high-res PNG (`2400×3200`) & Print/PDF export.
- [`assets/config.js`](assets/config.js) — Central configuration for phone number, WhatsApp number, business address, and default hosted URL.

## Quick Customization

Edit [`assets/config.js`](assets/config.js):
- Update `contactNumberDisplay` & `contactNumberTel` with your mobile number.
- Update `whatsappDisplay` & `whatsappDigits` with your WhatsApp number.
- Update `businessAddress` with your business address.
- Update `defaultHostedUrl` if deploying to a custom domain (when hosted online, `board.html` automatically encodes the live hosted URL of `index.html`).
