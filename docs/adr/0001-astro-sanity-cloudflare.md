# Astro, Sanity and Cloudflare instead of Next.js on Vercel

The site is built with Astro, its content lives in Sanity, and it is hosted on Cloudflare Workers
static assets with one serverless route for the contact form. Vercel was rejected because its free
Hobby plan is limited to non-commercial use, and the site will promote paid sessions. Next.js was
rejected because hosting it for free outside Vercel needs the OpenNext adapter, and an image-led
content site gains little from it. Strapi was rejected because it would mean running a server,
database and image storage. Astro ships pages without JavaScript unless a component needs it,
Sanity's image CDN provides focal-point crops, blurred placeholders and AVIF/WebP, and Cloudflare's
free tier allows commercial use, which keeps the site at €0 a month.
