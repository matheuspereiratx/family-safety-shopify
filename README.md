# Parents' Online Safety Corner: Shopify theme section

Teens get friend requests from people with attractive photos. Show them how to check where a photo comes from.

## Decisions

**Use the provider's snippet unchanged.** The script tag and the attribution line stay exactly as supplied.

**Keep the referral code in one place.** A `faceseek-widget` section with settings for heading, referral code and which widget to show, plus a page template that uses it.

**Be upfront about limits.** Teach the habit of checking; do not use it to track people down.

**Small.** Shopify may block third-party scripts on checkout pages; keep this on a normal page.

## Using it

- Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
- Create a page and pick the `face-check` template.
- Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Open questions

- App block version
- Locale strings
- Preset with intro copy

## Related

Want to see what a face-search demo looks like first? There is a FaceOnLive Space at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT
