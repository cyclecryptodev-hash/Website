
Happy Houseplants — Static Blog
==========================

A zero-build static blog for indoor plant care. Edit JSON to add posts. Deploy anywhere.

Quick Start
-----------
1) Open `posts/posts.json` and edit the site URL in top-level files (index.html, robots.txt, sitemap.xml, feed.xml) if needed.
2) To add a post, append an object to `posts/posts.json` with:
   - slug, title, description, date (YYYY-MM-DD), readingMinutes, tags, hero (optional), contentHtml (HTML string)

Deploy Options
--------------
• Cloudflare Pages: Drag & drop the `plant-blog` folder.
• Netlify: Drag & drop or "Deploy folder".
• GitHub Pages: Push this folder to a repo and enable Pages (root or /docs).

SEO
---
• Update <link rel="canonical"> + site_url inside robots/sitemap/feed to your domain.
• Add a custom domain by putting it in `CNAME` for GitHub Pages.

Ads
---
• Replace ad-slot boxes with your AdSense code after your site is approved.
• Put your AdSense `ads.txt` value in the root `ads.txt` file.

License
-------
MIT — do whatever you want.
