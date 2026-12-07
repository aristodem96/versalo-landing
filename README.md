# Versalo: landing page

One-page landing page for **Versalo** (a fictional product), which translates Shopify stores into 30 languages in one click.

- Plain static HTML: inline CSS and JS, no frameworks, no external fonts or scripts. That keeps mobile PageSpeed at 90+.
- Signup form validates on the client. It shows errors next to each field and a success message without a page reload. On a successful signup it runs:
  ```js
  window.dataLayer.push({event: "generate_lead", plan: "starter"})
  ```
- SEO and social tags: title, meta description, canonical, Open Graph title, description and image (`og-image.png`, 1200×630).
- Responsive down to 390 px with no horizontal scroll.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
