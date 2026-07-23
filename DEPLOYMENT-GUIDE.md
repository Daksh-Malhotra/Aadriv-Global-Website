# Aadriv Global — Going Live on aadriv.com
### A step-by-step deployment guide

Total time: ~45 minutes. Total cost: ₹0 (you already own the domain).

---

## Part 1 — Create a GitHub account (5 min)

GitHub is where your website's files will live. Think of it as the demat account for your code.

1. Go to **github.com** → Sign up with daksh@aadriv.com
2. Choose a username (e.g. `aadrivglobal`)
3. Verify your email. Done.

## Part 2 — Upload the website (10 min)

1. On GitHub, click the **+** (top right) → **New repository**
2. Name it `aadriv-website` → keep it **Public** (or Private — both work) → click **Create repository**
3. On the new repo page, click **"uploading an existing file"**
4. Unzip `aadriv-site.zip` on your computer, then **drag ALL the files and the `notes` folder** into the upload box
   - You should see: index.html, about.html, philosophy.html, notes.html, contact.html, style.css, and notes/why-aadriv-writes.html
5. Click **Commit changes**. Your code is now safely stored.

## Part 3 — Deploy on Vercel (10 min)

Vercel serves your site to the world, free, on fast global servers.

1. Go to **vercel.com** → **Sign up** → choose **"Continue with GitHub"** (one click, links the two)
2. Click **Add New → Project**
3. You'll see `aadriv-website` in the list → click **Import**
4. Change nothing. Click **Deploy**.
5. In ~30 seconds you'll get a live link like `aadriv-website.vercel.app` — open it and check every page.

## Part 4 — Connect aadriv.com (15 min)

Your email (daksh@aadriv.com) will NOT be affected — we only ADD two records, we never touch the MX records that carry your mail.

1. In Vercel: your project → **Settings → Domains** → type `aadriv.com` → **Add**
   - Also add `www.aadriv.com` when prompted (Vercel will redirect it automatically)
2. Vercel will show you two DNS records to add, typically:
   - **A record**: Name `@`, Value `76.76.21.21`
   - **CNAME record**: Name `www`, Value `cname.vercel-dns.com`
   (Use the exact values Vercel shows you.)
3. Now open your domain's DNS manager:
   - Google Domains migrated to **Squarespace** — log in at account.squarespace.com with your Google domain email → Domains → aadriv.com → **DNS Settings**
   - (If your DNS is managed elsewhere, e.g. Cloudflare or GoDaddy, same idea: find "DNS records")
4. **Add** the two records from step 2. Do not delete or edit any existing MX, TXT, or SPF records — those run your email.
5. Save. DNS can take 10 minutes to a few hours to propagate.
6. Back in Vercel → Domains, wait for the tick marks. Vercel issues a free SSL certificate automatically — your site will be live at **https://aadriv.com** with the padlock.

## Part 5 — Updating the site in future (5 min per update)

The workflow, forever:

1. Come to Claude: "Update my About page to add X" or "Here's a new note I wrote, add it to the site"
2. Claude edits the file(s) and gives you the updated versions
3. On GitHub → open the file → click the **pencil icon** → paste the new content → **Commit changes**
   (Or drag-and-drop replace via "Add file → Upload files")
4. Vercel detects the change and redeploys automatically. Live in under a minute.

### Adding a new note (blog post)
1. Ask Claude to write it as a new HTML file (there's a ready template — Claude has it)
2. Upload the new file into the `notes/` folder on GitHub
3. Add the entry block to `notes.html` (Claude will give you the exact snippet)

---

## Troubleshooting

- **Site not loading after DNS change?** Wait up to 24h; check the records match Vercel's exactly.
- **Email stopped working?** It won't, unless an MX record was deleted. If worried, screenshot your DNS records BEFORE editing and share with Claude to verify.
- **Want a custom "note" page or a photo added?** Just ask Claude — every part of this site is editable.
