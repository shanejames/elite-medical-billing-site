# Elite Medical Billing Services website

Static single-page marketing site. No build step. `index.html` is the whole site.

## Deploy
Render Static Site: Build Command empty, Publish Directory `.`

## Avolv wiring
- **Lead form** posts to `https://api.avolv.ai/api/marketing/lead-ingestion?business=<team-id>`
  Wired to Dawn's Avolv team ID `cmxhmgbyj007tog3yv7ilkg1o`, set as `BUSINESS_ID` in the `<script>` block at the bottom of `index.html`. The ID is used instead of the slug so a rename never breaks the form. The team must have pipeline stages and an admin user, or leads are rejected.
- **Chat bubble**: paste the Avolv webchat snippet where marked near the bottom of `index.html` (search for "AVOLV WEBSITE-CHAT SNIPPET GOES HERE"). Generate it in Avolv under Marketing > Channels.

## Notes
- Public office number on the site is 727-877-5207. Dawn's cell is deliberately not published.
- Pricing section shows $5.50/claim and 5–10% of collections. Swap to "request a quote" by editing the Pricing section if she prefers not to post rates.
- Replace the typographic wordmark (inline SVG in the header/footer) with her real logo when she has one.
