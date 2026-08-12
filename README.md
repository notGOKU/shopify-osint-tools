# Free tools for image research

![stack](https://img.shields.io/badge/stack-Shopify%20theme%20section-blue) ![license](https://img.shields.io/badge/license-MIT-green)

A curated page of tools for verifying photos, with working demos. This repo is a Shopify theme section for analysts looking for open-source research tools, with the face search widget on the page.

> Written for a real page, kept deliberately small.

## Setup

- Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
- Create a page and pick the `face-check` template.
- Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## The embed code

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

A `faceseek-widget` section with settings for heading, referral code and which widget to show, plus a page template that uses it.

## Good to know

- Shopify may block third-party scripts on checkout pages; keep this on a normal page.
- Theme app extensions are the long-term route; this is the quick theme-section way.

Check each tool's terms before you automate anything.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- App block version
- Locale strings
- Preset with intro copy

## See also

Everything here runs locally; if you want a hosted search API instead, start at https://www.faceseek.online/resources#api.

## License

MIT
