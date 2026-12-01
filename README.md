# Gharonda Realty – test website (Real Estate Agency)

A small static website for a **fictional** business, used to test the **SEO Strategy** module of Reppoo for the
**Real Estate Agency** industry. The business, people, phone number and address are made up.

- Live site: https://sunny-kanlas.github.io/test-website-real-estate/
- Industry template: `Real_Estate_Agency_SEO_Strategy_Bible.xlsx`
- Business schema type: `RealEstateAgent`

## Pages

The pages follow the columns of the "SEO Page Checklist" tab of the industry workbook.

| Page | URL | Checklist column |
|---|---|---|
| Home | `index.html` | Homepage |
| About | `about.html` | About / Our Story |
| Buy | `buy.html` | Buy |
| Rent | `rent.html` | Rent |
| Commercial | `commercial.html` | Commercial |
| New projects | `new-projects.html` | New Projects |
| Listing: 3 BHK in Sector 65 | `property/3bhk-sector-65.html` | Property Listing (template) |
| Localities | `locality-guides.html` | Locality Guides |
| Contact | `contact.html` | Contact |
| Blog | `blog.html` | Blog (template) |

Also on the site: `thank-you.html` (form landing page, `noindex`), `robots.txt`, `sitemap.xml`, `llms.txt`.

## Gaps left on purpose

The site is good but not perfect, so the SEO checks have something to find:

- The property listing template `property/3bhk-sector-65.html` has no canonical tag and is not in `sitemap.xml`.
- The image on `new-projects.html` has no `alt` text.
- Only the home page has FAQ content.
- No GA4 / Google Tag Manager code on any page.

## Host it

GitHub Pages, deploy from branch `main`, folder `/ (root)`. Plain HTML and CSS, no build step.
