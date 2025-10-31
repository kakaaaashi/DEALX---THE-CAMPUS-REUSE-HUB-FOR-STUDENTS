DealX v3 - Cloudinary-ready package
-----------------------------------
What this package includes:
- Flask app (app.py) with optional Cloudinary upload support
- SQLite persistence (items.db created automatically)
- Templates: home, items, about (long), add item, item detail
- Dark modern CSS (static/style.css)
- Instructions below for Cloudinary & Render

How to make image storage permanent (recommended):
1. Create a free Cloudinary account at https://cloudinary.com/ and get your credentials:
   - CLOUDINARY_URL (recommended) OR CLOUD_NAME, CLOUDINARY_API_KEY, CLOUDINARY_API_SECRET
2. In Render (or your host), set environment variables:
   - CLOUDINARY_URL (or CLOUD_NAME, CLOUDINARY_API_KEY, CLOUDINARY_API_SECRET)
   - SECRET_KEY (optional)
3. Deploy the repo to Render. With Cloudinary configured, uploaded images will be stored in Cloudinary permanently.

Quick start (local):
1. pip install -r requirements.txt
2. python app.py
3. Open http://127.0.0.1:5000

Notes:
- If Cloudinary is not configured, the app will save uploads to static/uploads/ (works locally but may not persist on free hosting).
- To restore previous listings, copy your old items.db into the project root before deploying.
