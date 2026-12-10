# Jas Print It website: deploy and project notes

Single-page static website. No build step. Open `index.html` to test locally.

## Folder contents
- `index.html` the whole site (logo is embedded in it)
- `photos/` hero carousel (hero-1..5, plus -sm phone versions) and Our Work (work-1..8), all WebP
- `og-image.jpg` the picture shown when the link is shared on Facebook or Messenger
- `favicon.png`, `favicon-512.png`, `apple-touch-icon.png` browser and phone icons
- `robots.txt` allows search engines
- `assets/logo.png` original cropped logo (source copy)
Keep all of these together, or photos and icons will not show.

## Deploy (free options, pick one)
1. **Netlify Drop (easiest):** go to app.netlify.com/drop, drag the whole unzipped folder in. You get a live link in about a minute.
2. **Cloudflare Pages:** create a project, choose "Upload assets", upload the folder.
3. **GitHub Pages:** upload the folder to a repository, then turn on Pages in the repository settings.

## After you have the live address (do these once)
1. DONE 2026-12-10: the live address is https://pagarajohn8-del.github.io/jas-print-it-website/ and it is set in the og:url, og:image, canonical, schema, sitemap.xml and robots.txt. If a custom domain is added later, replace that address in all of those places.
2. Put the website link on the Google Business Profile and the Facebook page.
3. Add the site to Google Search Console and submit it.
4. Test the sharing preview in the Facebook Sharing Debugger.
5. DONE: `sitemap.xml` and `canonical` added.
6. The Google map in the contact section uses the exact location (Plus Code 2GGF+VG Magallanes, Agusan del Norte). It shows blank inside the Claude preview but works on the live site. Check the pin once deployed.

## Still to add when confirmed
- Open days (only hours are known: 8:00 am to 6:00 pm). Add them to the local business markup in `index.html`.
- Towns served, if more than Magallanes.
- Real phone-friendly tweaks as needed after testing on a real phone.

## Brand
Purple #551681, gold #f5aa01, cream #fefaec. Fonts: Fredoka (headings), Nunito (text).
Tagline: "Have something in mind? JAS Print it".

## Contact details on the site
Messenger m.me/760686230469886, phone 09461239476, email jasprintit2025@gmail.com,
Purok 2, Brgy. Buhang, Magallanes, Agusan del Norte. Open 8:00 am to 6:00 pm.
Facebook: https://www.facebook.com/profile.php?id=61581080378839
Google review: https://g.page/r/CfhjbnDqI-0aEBM/review

## Decisions made
- Single page for now. Separate service pages are a later improvement for SEO.
- Inquiries go to Messenger only, no form. Pricing calculator is not on the site.
- LED light boxes shown as "Coming soon".
- Hero: 5-slide carousel, same text on every slide, purple tint, grid kept at soft opacity (change `--grid` in the hero CSS, now .12).
- Carousel photos look like stock photos. Our Work photos are the real ones.
- Our Work photos show real customers, so confirm they are fine with it being public.

## Future ideas
- Separate pages for tarpaulin, stickers, signage, souvenirs, each with real photos.
- Customer reviews section using real Google reviews.
- Facebook feed or latest posts.
