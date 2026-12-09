BOOKSMART SEO V1 — VERCEL DEPLOYMENT

Files:
- index.html: upgraded storefront, SEO metadata and structured data
- robots.txt: allows search engines and points to the sitemap
- sitemap.xml: homepage sitemap

DEPLOY:
1. Download and extract this ZIP.
2. In your Vercel project, replace the existing index.html with this index.html.
3. Add robots.txt and sitemap.xml beside index.html in the same project root.
4. Deploy the project.
5. Visit https://booksmartcoza.vercel.app/robots.txt and https://booksmartcoza.vercel.app/sitemap.xml to confirm they load.

NOTES:
- The website still uses the existing Supabase project, publishable key, tables and product-images bucket.
- Product structured data is not added until products exist. The page creates a catalogue ItemList schema once products load.
- This is SEO foundation work, not a guarantee of Google rankings or indexing.
- Once products are uploaded, create dedicated crawlable product pages and add their URLs to the sitemap.
