# Ayla accessories — Demo Site

A single-page, self-contained demo website built by **ARO Solutions** for a boutique
jewellery / accessories store in Amman, Jordan.

| | |
|---|---|
| **Business** | Ayla accessories |
| **Category** | Jewelry store (accessories boutique) |
| **Pitch type** | `site` |
| **Build date** | 2026-07-01 |
| **Demo URL** | https://aro-software.github.io/demo-ayla-accessories/ |

## About this build

A delicate, feminine boutique aesthetic — blush / pearl / rose-gold with a refined
charcoal for text, a Cormorant Garamond serif display paired with a clean Jost sans,
airy whitespace and fine hairline detailing. A typography-driven "Ayla." logotype is
generated in CSS/SVG (no logo file).

**Sections:** hero · about · collections (earrings, necklaces, bracelets, rings, hair &
gifts) · gallery · hours + Google Maps embed · a centered "Visit Us" invitation.

**Motion:** IntersectionObserver scroll-reveal, staggered hero entrance, sticky
condensing header, smooth-scroll nav, gentle image zoom. All motion is wrapped in
`@media (prefers-reduced-motion: reduce)` and uses transform/opacity only (60fps).

**Mobile-first:** designed at 375px first, tap targets ≥ 44px, `clamp()` fluid type,
no horizontal scroll.

## ⚠️ Contact / CTA note

This business has **no phone or WhatsApp number available**, so **no WhatsApp CTA and no
phone number appear anywhere** on the site (nothing was fabricated). The primary
call-to-action is instead **"Visit Us / Get Directions"** linking to the business's
Google Maps listing, with strong emphasis on the physical boutique and its daily hours
(open every day, 11:00 AM – 10:00 PM).

## Assets

- `assets/photo-1.jpg` — hero image (`fetchpriority="high"`) and gallery
- `assets/photo-2.jpg` — about + gallery

Only these two local images are used. No web image fetches (CDN fonts only).

## Credits

Demo by ARO Solutions · https://aro.solutions
Portfolio: [Khalili Jewellery](https://khalilijewellery.com)
