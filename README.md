# ETHOS — Alignment Infrastructure Initiative
## Setup & GitHub Pages Deployment Guide

---

## 📁 File Structure

```
ethos-site/
├── index.html        ← Main landing page
├── thesis.html       ← /thesis working paper
├── assets/
│   └── founder.jpg   ← Your photo (place here)
└── README.md         ← This file
```

---

## STEP 1 — Configure the Contact Form (Formspree)

The contact form sends submissions to **ETHOScontact@yandex.ru**.
You need a free Formspree account to make it work:

1. Go to **https://formspree.io** → Sign Up (free)
2. Click **+ New Form**
3. Enter email: `ETHOScontact@yandex.ru`
4. Copy your form endpoint — it looks like:
   `https://formspree.io/f/xabcdefg`
5. Open `index.html` and find this line (~line 300):
   ```html
   action="https://formspree.io/f/YOUR_FORM_ID"
   ```
6. Replace `YOUR_FORM_ID` with your actual ID, e.g.:
   ```html
   action="https://formspree.io/f/xabcdefg"
   ```

> **Without Formspree:** The form still works — it falls back to
> opening the user's email client with a pre-filled message to
> ETHOScontact@yandex.ru. No data is lost.

---

## STEP 2 — Add Your Photo

Place your photo file at:
```
ethos-site/assets/founder.jpg
```

The photo must be named exactly `founder.jpg`.

Recommended:
- Format: JPG or WebP
- Size: 400×400px minimum
- The site applies grayscale filter automatically

---

## STEP 3 — Create GitHub Repository

1. Go to **https://github.com** → Sign In
2. Click **+** (top right) → **New repository**
3. Repository name: `ethos-alignment` (or your choice)
4. Set to **Public** (required for free GitHub Pages)
5. Click **Create repository**

---

## STEP 4 — Upload Files to GitHub

### Option A — GitHub Web Interface (easiest)

1. Open your new repository on GitHub
2. Click **Add file** → **Upload files**
3. Drag and drop ALL files:
   - `index.html`
   - `thesis.html`
   - Create folder `assets/` and upload `founder.jpg` inside it
4. Click **Commit changes**

To create the `assets/` folder via web:
- Click **Add file** → **Create new file**
- Type: `assets/founder.jpg` in the name field
- Then cancel and upload via **Upload files** with the path `assets/founder.jpg`

### Option B — Git Command Line

```bash
# In your terminal:

git clone https://github.com/YOUR_USERNAME/ethos-alignment.git
cd ethos-alignment

# Copy all files here:
cp /path/to/ethos-site/index.html .
cp /path/to/ethos-site/thesis.html .
mkdir -p assets
cp /path/to/your/photo.jpg ./assets/founder.jpg

git add .
git commit -m "Initial ETHOS landing page"
git push origin main
```

---

## STEP 5 — Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** tab
3. Scroll down to **Pages** section (left sidebar)
4. Under **Source** → select **Deploy from a branch**
5. Branch: **main** · Folder: **/ (root)**
6. Click **Save**

GitHub will show your site URL:
```
https://YOUR_USERNAME.github.io/ethos-alignment/
```

It takes **1–3 minutes** to go live after first deploy.

---

## STEP 6 — Custom Domain (Optional)

If you have a domain like `ethos-alignment.com`:

1. In repository **Settings** → **Pages** → **Custom domain**
2. Enter your domain and click **Save**
3. At your domain registrar, add DNS records:
   ```
   A     @    185.199.108.153
   A     @    185.199.109.153
   A     @    185.199.110.153
   A     @    185.199.111.153
   CNAME www  YOUR_USERNAME.github.io
   ```
4. Check **Enforce HTTPS** after DNS propagates (~24h)

---

## STEP 7 — Test Everything

After deploy, verify:

- [ ] Site loads at your GitHub Pages URL
- [ ] Founder photo displays correctly (grayscale)
- [ ] Network animation visible in hero
- [ ] All nav links scroll smoothly
- [ ] "Explore the Thesis" → opens thesis.html
- [ ] Contact form validates required fields
- [ ] Form submission sends to ETHOScontact@yandex.ru (via Formspree)
- [ ] Mobile layout works (test in browser DevTools)

---

## Updating the Site

After making changes to files:

**Via GitHub web:** Edit file → Commit changes

**Via Git:**
```bash
git add .
git commit -m "Update: [describe change]"
git push origin main
```

GitHub Pages auto-deploys within 2 minutes of each push.

---

## Contact

ETHOS — Independent Alignment Research Initiative  
ETHOScontact@yandex.ru
