# Responsive HTML Email Templates — Northleaf Coffee

Three hand-coded, responsive HTML emails for a fictional coffee brand. They cover the main types of email a small online shop sends.

**Live demo:** https://sisi4ki144.github.io/email-templates/

| Template | Type | Highlights |
|---|---|---|
| `templates/welcome.html` | Welcome / onboarding | hero image, promo code box, 3-column "how it works" |
| `templates/promo.html` | Marketing campaign | countdown, 2×2 product grid with old/new prices, benefits strip |
| `templates/order-confirmation.html` | Transactional | order progress, item list, totals, addresses, support CTA |

## Compatibility techniques

- Table-based layout with a 600 px container, plus MSO conditional wrappers for Outlook (Windows).
- **Bulletproof buttons**: a VML `v:roundrect` for Outlook and an HTML link for every other client.
- Inline styles on every element. The small `<style>` block holds only resets and the mobile media query.
- Responsive stacking under 620 px (`.col` → `display:block`).
- Hidden **preheader** text for the inbox preview.
- Web-safe font stacks (Arial / Georgia), `role="presentation"` on layout tables and `alt` text on images.
- PNG/JPG images only, no SVG (Gmail and Outlook don't render SVG).

## Merge tags

The templates use neutral `{{tag}}` placeholders. Replace them with your ESP's syntax:

| Placeholder | Mailchimp | Brevo | Klaviyo |
|---|---|---|---|
| `{{first_name}}` | `*\|FNAME\|*` | `{{ contact.FIRSTNAME }}` | `{{ first_name }}` |
| `{{unsubscribe_url}}` | `*\|UNSUB\|*` | `{{ unsubscribe }}` | `{% unsubscribe_url %}` |
| `{{web_version_url}}` | `*\|ARCHIVE\|*` | `{{ mirror }}` | `{% web_view_url %}` |

## Before sending

1. Upload `assets/*.png` to your ESP or CDN and replace the relative `../assets/...` paths with absolute URLs.
2. Replace the `#` links and placeholders.
3. Send a test to Gmail, Outlook and iOS Mail (or check in Litmus / Email on Acid).

## Structure

```
index.html          gallery: desktop / mobile preview, view & copy HTML
templates/          the three email templates
assets/             images used in the emails
assets/src/art.html source of the illustrations (rendered to PNG)
```
