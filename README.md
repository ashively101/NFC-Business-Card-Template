# NFC Business Card Template

A free, open-source digital business card you can host yourself and tap-share with an NFC card or QR code. One tap on a phone opens a clean profile page with **Save Contact**, **Call**, **Email**, **Website**, and your social links — works on iPhone and Android, no app required.

- 100% static — one HTML file, one JSON config, one photo
- No build step, no framework, no tracking
- Buttons for **Save Contact**, **Call**, **Email**, **Website**, **Address** (opens in Google Maps), plus unlimited social chips (LinkedIn, Facebook, Instagram, X, GitHub, YouTube, TikTok, anything)
- Generates a vCard 3.0 (`.vcf`) on-device when the visitor taps **Save Contact** — includes structured address (`ADR`) so it lands cleanly in iOS/Android contacts
- Light/dark mode automatic
- Deploys free on Cloudflare Pages, GitHub Pages, Netlify, Vercel, or any static host

---

## Quick start (5 minutes)

1. Click **Use this template** on GitHub (or clone/fork this repo).
2. Edit `data.json` with your info.
3. Replace `photo.jpg` with your headshot (square, ~600×600 works well). Optional — if no photo is provided, your initials are shown on a colored circle.
4. Replace `favicon.svg` with your own icon (optional). The default is a generic blue card icon.
5. Deploy to any static host (see below).
6. Buy an NFC card and write your URL to it (see below).

That's it.

---

## Configure: `data.json`

Every field is optional except `name`. Empty/missing fields hide their button automatically.

```json
{
  "name": "Jane Doe",
  "title": "Job Title | Company",
  "tagline": "A short tagline that describes what you do.",
  "phone": "+15555555555",
  "email": "you@example.com",
  "additionalEmails": ["personal@example.com"],
  "website": "https://example.com",
  "address": {
    "street": "123 Main Street",
    "city": "Your City",
    "state": "ST",
    "zip": "00000",
    "country": "USA"
  },
  "photo": "./photo.jpg",
  "socials": [
    { "label": "LinkedIn",  "url": "https://www.linkedin.com/in/your-handle/" },
    { "label": "Facebook",  "url": "https://facebook.com/your-handle" },
    { "label": "Instagram", "url": "https://instagram.com/your-handle" },
    { "label": "X",         "url": "https://x.com/your-handle" },
    { "label": "GitHub",    "url": "https://github.com/your-handle" },
    { "label": "YouTube",   "url": "https://youtube.com/@your-handle" }
  ],
  "accent": "#0A84FF"
}
```

| Field              | Notes                                                                                  |
| ------------------ | -------------------------------------------------------------------------------------- |
| `name`             | Displayed name. Used as page title and vCard `FN`.                                     |
| `title`            | Job title / role line.                                                                 |
| `tagline`          | Italic line under the title. Omit to hide.                                             |
| `phone`            | E.164 format recommended (e.g. `+15555555555`). Adds **Call** button.                  |
| `email`            | Primary email. Adds **Email** button. Marked `WORK` in the vCard.                      |
| `additionalEmails` | Optional array of extra emails included in the vCard.                                  |
| `website`          | Adds **Website** button.                                                               |
| `address`          | Object `{street, city, state, zip, country}`. Adds **Address** button (opens Google Maps) and structured `ADR` in the vCard. Pass a plain string for a free-form single line. |
| `photo`            | Relative path or full URL. If it fails to load, initials are shown.                    |
| `socials`          | Array of `{label, url}` chips at the bottom. Add as many as you want — Facebook, LinkedIn, Instagram, X, TikTok, YouTube, GitHub, Threads, Mastodon, Bluesky, Snapchat, etc. |
| `accent`           | Any CSS color. Drives buttons, photo border, and theme color.                          |

---

## Deploy

The whole site is static files. Pick whichever host you like.

### Cloudflare Pages (recommended — free, fast, custom domain easy)

1. Push your repo to GitHub.
2. Go to **Cloudflare → Workers & Pages → Create → Pages → Connect to Git**.
3. Select your repo. **Build command:** *(leave blank)*. **Output directory:** `/`.
4. Deploy. You'll get a `*.pages.dev` URL immediately.
5. (Optional) Add a custom domain under **Custom domains**.

The included `_headers` file sets sensible security headers and tells Cloudflare not to cache `data.json` (so edits go live instantly) but to cache the photo for 30 days.

### GitHub Pages

1. Push your repo to GitHub.
2. **Settings → Pages → Source: Deploy from a branch → main / root**.
3. Wait ~1 min. Your site is at `https://<username>.github.io/<repo>/`.

### Netlify / Vercel

Drag the folder onto netlify.com/drop, or `vercel deploy` from the project directory. No config needed.

### Local preview

Any static server works. With Python:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

---

## Buying an NFC card

Any **NTAG213 / NTAG215 / NTAG216** chip works — these are the standard NFC Forum Type 2 chips that all modern iPhones and Android phones read without an app. Sticker, PVC card, metal card, wood, silicone wristband — all the same chip family inside.

| Chip | Usable storage | Good for                                            |
| ---- | -------------- | --------------------------------------------------- |
| NTAG213 | ~137 bytes  | Cheapest. Plenty for a short URL.                   |
| NTAG215 | ~504 bytes  | **Sweet spot.** Most popular for business cards.    |
| NTAG216 | ~888 bytes  | Overkill for a URL — only worth it for vCard-on-tag. |

You only need to write a single URL (e.g. `https://yourname.com`) so an **NTAG215 PVC card** is the standard choice.

### What to look for

- **Chip:** NTAG215 (or NTAG213 for cheapest)
- **Form factor:** Standard credit-card-sized PVC, or a metal card if you want something premium
- **Printable / blank:** "Blank white" cards if you want to print/sticker them yourself; "matte black" / "metal" if you want a clean unprinted look
- **Quantity:** Most sellers have 5- or 10-packs that work out to a couple dollars per card

### Where to buy

Search any of these terms on **Amazon**, **AliExpress**, or **Etsy**:

- `NTAG215 NFC card`
- `NFC business card blank`
- `programmable NFC card NTAG215`
- `metal NFC business card` (premium look)

Reputable brand names commonly sold on Amazon include **GoToTags**, **NXP**, **TimeskeyNFC**, and **Zoweetek**. Avoid anything labeled "MIFARE Classic" or "MIFARE Ultralight C" for this use case — those are different chip families and can be flaky with iPhones.

> Avoid proprietary "smart business card" services (Linq, Popl, Mobilo, etc.) if you want to own your data. Those use the same NTAG chips under the hood — you're paying a subscription to host a profile page that this template gives you for free.

### Writing your URL to the card

You'll do this **once**, from your phone, with a free app.

**iPhone (iOS 14+):**
1. Install **NFC Tools** (free, by *wakdev*) from the App Store.
2. Open it → **Write** → **Add a record** → **URL / URI**.
3. Paste your deployed URL (e.g. `https://yourname.com`).
4. Tap **Write** and hold the NFC card near the top of your iPhone until it confirms.

**Android:**
1. Install **NFC Tools** (same app, free) from the Play Store.
2. Same steps as above. Tap the card to the back of your phone to write.

**(Optional) Lock the tag** so it can't be overwritten: in NFC Tools → **Other** → **Lock tag**. ⚠️ This is permanent. Only do it after you've verified the URL works.

### How recipients use it

- **iPhone:** They just tap the card to the top of their phone. A notification appears with your URL — they tap it, your card opens in Safari, and they tap **Save Contact**. No app needed (iPhone XS and newer; older iPhones need the Camera app's QR scanner instead).
- **Android:** Tap the card to the back of the phone (NFC must be on in settings). The browser opens to your URL.
- **No NFC?** Add a QR code printed on the back of the card pointing to the same URL — works on every phone.

---

## File structure

```
.
├── index.html      # The card UI + vCard generator (one file, no deps)
├── data.json       # Your info — edit this
├── photo.jpg       # Your headshot (optional)
├── favicon.svg     # Browser tab icon (replace with your own)
├── _headers        # Cloudflare Pages security + cache headers
├── LICENSE         # MIT
└── README.md
```

---

## FAQ

**Do I need a custom domain?**
No, the free `*.pages.dev` / `*.github.io` URL works fine. A short custom domain (`yourname.com`) just looks more professional on the card and uses fewer bytes if you're using an NTAG213.

**Can I update my card after handing it out?**
Yes — that's the whole point. The card just stores a URL. Edit `data.json`, redeploy, and every existing card now shows your new info. No reprinting.

**Does this work on iPhones without an app?**
Yes, on iPhone XS and newer. Older iPhones (8/X) need the Camera app's QR scanner — add a QR code to the printed side of your card.

**Can I write the whole vCard onto the chip instead of a URL?**
Technically yes (use NTAG216 for the space), but it's a worse experience: the contact preview is uglier, you can't update it, and there's no analytics or web fallback. Hosting a page and writing the URL is the right call.

**How do I add analytics?**
Drop a Plausible/Umami/GoatCounter snippet into `index.html` before `</head>`. Avoid Google Analytics if you want to keep this lightweight and privacy-respecting.

---

## License

MIT — see [LICENSE](./LICENSE). Use it, fork it, sell it, whatever. Attribution appreciated but not required.
