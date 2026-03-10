# MVMT Studio — Athleisure Catalog Website

A visual-first, SEO-optimised athleisure catalog site. Static HTML/CSS/JS — no build tools, no framework. Deploy anywhere in seconds.

---

## 📁 Project Structure

```
athleisure-site/
├── index.html              ← Main page (all content lives here)
├── vercel.json             ← Vercel deployment config (headers, cache, clean URLs)
├── robots.txt              ← SEO: tells search bots what to crawl
├── sitemap.xml             ← SEO: helps Google index your pages
├── assets/
│   ├── css/
│   │   └── style.css       ← All styles + CSS variables (brand tokens)
│   ├── js/
│   │   └── main.js         ← Navbar, filter, scroll reveal, mobile menu
│   └── images/             ← Add your product photos here
│       └── og-cover.jpg    ← Social share preview image (1200×630px recommended)
```

---

## 🚀 Deploy to Vercel (Free)

### Option A — Drag & Drop (Easiest)
1. Go to [vercel.com](https://vercel.com) → Sign up free
2. Click **"Add New → Project"**
3. Drag and drop the entire `athleisure-site` folder
4. Done — you'll get a live URL like `mvmt-studio.vercel.app`

### Option B — GitHub (Recommended for ongoing edits)
1. Create a free GitHub account
2. Create a new repository, upload all files
3. Go to [vercel.com](https://vercel.com) → "Import Git Repository"
4. Connect your GitHub repo — Vercel auto-deploys on every push

### Adding a Custom Domain
1. Buy a domain (~$10/yr) from Namecheap or Cloudflare
2. In Vercel dashboard → Your project → Settings → Domains
3. Add your domain and follow DNS instructions

---

## ✏️ Editing Guide (No Coding Knowledge Needed)

### Change Brand Name
In `index.html`, find all instances of `MVMT Studio` and `MVMTSTUDIO` and replace.  
In `style.css`, no changes needed — it inherits from HTML.

### Update WhatsApp Number
1. Open `index.html`
2. Find & Replace all: `91XXXXXXXXXX` → your number with country code (e.g. `919876543210`)
3. To update the pre-filled message too, edit the `?text=` part in each `wa.me` link (URL-encode spaces as `%20`)

### Add a Product Card
Copy this block in `index.html` inside `<div class="product-grid">` and update the fields:

```html
<article class="card reveal" data-category="tops">
  <!-- data-category options: tops | bottoms | sets | accessories -->
  <div class="card__media">
    <div class="card__img-placeholder" style="background: linear-gradient(135deg, #COLOR1 0%, #COLOR2 100%);">
      <span>EMOJI</span>
    </div>
    <!-- OR replace above with a real image: -->
    <!-- <img src="assets/images/your-photo.jpg" alt="Product Name" class="card__img-placeholder" loading="lazy" style="object-fit:cover;width:100%;height:100%" /> -->
    <div class="card__overlay">
      <a href="https://wa.me/91XXXXXXXXXX?text=Hi!%20I%27m%20interested%20in%20PRODUCT%20NAME" 
         class="card__wa-btn" target="_blank" rel="noopener">
        <!-- WhatsApp SVG icon (copy from another card) -->
        Enquire
      </a>
    </div>
  </div>
  <div class="card__body">
    <span class="card__tag">Tops</span>
    <h3 class="card__name">Product Name</h3>
    <p class="card__desc">Short description of the product.</p>
    <div class="card__meta">
      <span class="card__fabric">🧵 Fabric Type</span>
      <span class="card__sizes">S · M · L · XL</span>
    </div>
    <div class="card__footer">
      <span class="card__price">₹1,299</span>
      <a href="https://wa.me/91XXXXXXXXXX?text=..." class="card__enquire" target="_blank" rel="noopener">
        WhatsApp ↗
      </a>
    </div>
  </div>
</article>
```

### Add Real Product Photos
1. Add your image files to `assets/images/` (JPG/WebP recommended, max ~300KB each)
2. In the card, replace the `card__img-placeholder` div with:
   ```html
   <img src="assets/images/your-photo.jpg" alt="Descriptive alt text for SEO" 
        loading="lazy" style="width:100%;height:100%;object-fit:cover;" />
   ```

### Change Brand Colors
Open `assets/css/style.css` → find `:root` at the top → edit these variables:
- `--clr-accent` → the neon highlight color (default: lime `#e8ff47`)
- `--clr-bg` → page background
- `--clr-surface` → card/navbar background

### Update SEO Info
Open `index.html` → find the `<!-- SEO META TAGS -->` comment → update:
- `<title>` tag
- `<meta name="description">` 
- `<meta property="og:*">` tags for social sharing
- Update `sitemap.xml` with your real domain

---

## 📸 Image Optimization Tips
- Use JPG or WebP format
- Resize to max 800px wide for product cards
- Use [Squoosh](https://squoosh.app) (free, in-browser) to compress before uploading
- Always add meaningful `alt` text — this helps SEO

---

## 🔧 Tech Stack
- Pure HTML5 + CSS3 + Vanilla JS
- No build tools, no npm, no framework
- Google Fonts (Bebas Neue + DM Sans) — loaded from CDN
- Deployed via Vercel static hosting

---

*Built with ❤️ for MVMT Studio*
