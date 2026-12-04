# Northwire Automation website: launch guide

A static site with 3 pages: the homepage plus two niche pages for SEO. It has no build step and can be hosted for free.

## 1. Replace the placeholders
Search all files for these values and swap in your own:
- **Business name** "Northwire" and the domain `northwireautomation.com` (also in `sitemap.xml` and `robots.txt`)
- **Email** hello@northwireautomation.com and **phone** (555) 010-2040
- **Stripe links:** `REPLACE_AUDIT_LINK`, `REPLACE_LEAD_ENGINE_DEPOSIT`, `REPLACE_CRM_DEPOSIT`
- **Contact form:** `REPLACE_FORM_ID`

## 2. Take payments (Stripe)
1. Create a Stripe account in your business's name.
2. Go to Payment Links → New. Create:
   - AI Efficiency Audit: $750, one-time
   - Lead Engine deposit: $1,750, one-time (50% of setup)
   - AI CRM deposit: $3,750, one-time (50% of setup)
3. Under "After payment", redirect to a booking link (for example Calendly) so buyers schedule right away.
4. For monthly care plans, create recurring products and send the client a link once the build goes live.
Fees: 2.9% + 30¢ per successful US card charge (standard pricing).

## 3. Contact form
Create a free form at formspree.io and paste its ID in place of `REPLACE_FORM_ID`. Submissions will go to your email. You can also connect it to your own CRM, which makes a good live demo.

## 4. Put it online (free)
- **Netlify or Cloudflare Pages:** drag this folder into a new site, then connect your domain.
- Buy the domain at Cloudflare, Namecheap, or Porkbun (about $10–15/yr).

## 5. Get found on Google
1. Add the site to **Google Search Console** and submit `sitemap.xml`.
2. Create a **Google Business Profile** (service-area business) and link it to the site.
3. Add one niche page per industry you serve (copy one of the existing niche pages).
4. Publish 2 helpful blog posts a month that answer buyer questions, such as "How much does an AI CRM cost?" or "How to stop losing leads from missed calls".
5. Add real case studies and client reviews as you earn them. Never use invented ones.
