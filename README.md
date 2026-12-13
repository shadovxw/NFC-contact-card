<<<<<<< HEAD
# NFC Contact & Emergency Card

Tap-to-share card: someone taps an NFC card on their phone → it opens a contact + emergency page.

## Files
- `index.html` — the final card page (self-contained, styled like vrishank.shadovxw.me)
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

## Theme (from portfolio)
- Background `#000`, text `#fff`, accent cyan `#06b6d4` / `#22d3ee`, logo dot purple `#c084fc`, online green `#22c55e`, emergency red `#f43f5e`
- Fonts: Inter (900 for name), JetBrains Mono uppercase for `LABEL::VALUE` HUD text
=======
# NFC-contact-card
>>>>>>> 5bb8f59c2e56de8949fef71a1e6663fa52627f99
