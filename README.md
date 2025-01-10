# awareness-wp-plugin

Phishing often comes from a profile with a stolen face. Staff can check it.

| | |
|---|---|
| Kind | WordPress plugin |
| Widgets | Face search widget |
| Audience | company staff |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

- Copy the folder into `wp-content/plugins/` and activate it.
- Settings, then FaceSeek widgets: enter your referral code.
- Put a shortcode in any post or page.

```bash
# in a post or page
[face_search_widget]
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Behaviour

A single-file plugin that adds two shortcodes, `[face_search_widget]` and `[ai_detector_widget]`, plus a settings page for your referral code. Output is escaped and the code is restricted to letters, digits, dash and underscore.

## Limits

- Some caching or security plugins strip third-party scripts from shortcodes; whitelist faceseek.online.
- Block themes and page builders may need the shortcode inside a Shortcode block.

## Links

- See https://faceonlive.com/face-search-online/ for FaceOnLive's online face search, which this project complements.
- A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).
