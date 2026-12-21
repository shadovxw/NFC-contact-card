# NFC Contact & Emergency Card

Tap-to-share card: someone taps an NFC card on their phone → it opens a contact + emergency page.

## Files
- `index.html` — the card page (self-contained, styled like vrishank.shadovxw.me). Edit your details in the `ME` / `ICE` / `FOUND` block at the top of the script.
- `sw.js` — service worker: the card works offline after the first visit. Bump `VERSION` when files are renamed or removed.
- `avatar.jpg` — 256px photo embedded in the saved contact (vCard)
- `portrait.webp` — the painted portrait cut-out in the header (made from the portfolio's hero cut-out)
- `qr.png` — branded QR code (shown via "Show_QR" on the page); keep it next to index.html
- `reference/rc522-listing.jpg` — the RC522 kit that started the idea

## The idea
- The card has no battery — the phone's NFC powers it and reads what's stored on it.
- Two options:
  - **URL record** (recommended): link to the hosted page. Works on Android + iPhone, editable anytime, needs mobile data.
  - **Contact (vCard) record**: works fully offline on Android; iPhone support is inconsistent; can't be updated without rewriting.

## Hardware
- Buy **NTAG215** (or 213/216) cards/stickers. The S50 (MIFARE Classic) cards from the RC522 kit don't work reliably with phones.
- RC522 is still useful for reader projects (ESP32 tap triggers, access control, Monopoly banking cards).

## To finish
1. Fill in details at the top of the script in `index.html`:
   - `ME.phone`, `ME.whatsapp`, `ME.email`
   - `ICE.name`, `ICE.relation`, `ICE.phone`
2. Host `index.html` + `qr.png` at `https://shadovxw.me/card` (or similar).
3. Make sure the QR code points to that same URL; test-scan on a few phones (light-on-dark QR can fail on weak cameras).
4. Write the card: NFC Tools app → Write → Add a record → URL → `https://shadovxw.me/card` → Write → then **Lock** it.
5. Consider whether to show your personal number publicly or just WhatsApp/email.

## Features
- Call / Email, GitHub / LinkedIn, Share (native share sheet; copies the link where unsupported)
- Website row opens the portfolio; copy buttons on every detail
- Save_contact downloads a vCard with photo, title, GitHub and LinkedIn
- Emergency contact in a collapsible section (closed by default); optional medical notes (`ICE.blood`, `allergies`, `medication`, `notes`) show inside it only when filled in
- "If found" line, `MODE::` status line (`ME.status`)
- Light mode follows the phone; typing `light` / `dark` switches and remembers it (like the portfolio)
- Drifting dust background (frozen with reduced motion); works offline

## Theme (from portfolio)
- Dark: page `#050505`, card `#0c0c0e`, text `#fff`, single accent violet `#c084fc`, emergency red `#f43f5e`
- Light: page `#fafaf9`, card `#fff`, text `#111113`, accent blue `#2563eb`, emergency red `#e11d48`
- No borders: soft shadows, square card, 6px buttons
- Fonts: Inter (900 for the name), JetBrains Mono 10px uppercase for `LABEL::VALUE` text

## Local preview
Any static server works, e.g. `npx vite .` (the `.vite` cache it creates is git- and deploy-ignored).
