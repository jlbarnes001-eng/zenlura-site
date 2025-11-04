QR One Media — Site Starter
How to deploy:
1) Upload this folder to Vercel (Add New Project → Import → drag-and-drop).
2) After deploy, add your domain in Vercel → Settings → Domains: qronemedia.com or a subdomain like shop.qronemedia.com
3) In Porkbun DNS:
   - Root domain (qronemedia.com): A @ → 76.76.21.21
   - www subdomain: CNAME www → cname.vercel-dns.com
   - Or custom subdomain (shop): CNAME shop → cname.vercel-dns.com
4) Edit /data/products.json with your real items (title, subtitle, price, cover_image_url, gumroad_url).
