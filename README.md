# Dolphin Trade Bot — Public Assets

Hosted images and other public assets for the
[Dolphin Trade Bot](https://github.com/SaasDolphin/dolphin_tradebot)
project.

Used by transactional emails so embedded images are referenced via a
public URL instead of CID inline attachments (Gmail counts CID parts as
attachments in inbox previews even when they're inline-only).

## Files

- `logo.png` — 78×78 dolphin mark used in the email header.

## Usage

```html
<img src="https://raw.githubusercontent.com/SaasDolphin/dolphin-assets/main/logo.png" alt="Dolphin Trade Bot"/>
```

Once the production CDN at `cdn.dolphintradebot.com` (Cloudflare R2,
Hafta 6) is live, asset URLs will move there.
