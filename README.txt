NIGHTMARE DESIGNS - GITHUB PAGES DEPLOY GUIDE
=============================================

You have everything you need to launch nightmaredesigns.org for free using GitHub Pages.

FILES IN THIS ZIP:
- index.html        : Your full site. Logo embedded, all services current.
- 404.html          : Custom 404 page matching your site.
- CNAME             : Tells GitHub your custom domain is nightmaredesigns.org
- business_card.png : 3.5x2in @ 300dpi print-ready card.
- README.txt        : This file.

YOUR SERVICES ON SITE:
- Vinyl Decals (plotter cut, no die-cut stickers)
- Custom Websites  
- Computer Repair
- Virus Removal
- Custom Software (Python/JS)
- Remembrance Decals
Contact: Caleb.gates@ntmre.com
GitHub: github.com/nightmaredesigns

=== HOW TO DEPLOY ON GITHUB PAGES ===

STEP 1: Create the repository
1. Go to github.com/nightmaredesigns
2. Click "New" repository
3. Repository name: nightmaredesigns.github.io
4. Set to Public
5. Check "Add a README file"
6. Click "Create repository"

STEP 2: Upload your files
1. In the new repo, click "Add file" → "Upload files"
2. Drag in: index.html, 404.html, CNAME from this zip
3. Commit changes

STEP 3: Enable GitHub Pages
1. In repo, go to Settings → Pages
2. Source: Deploy from a branch
3. Branch: main, folder: / (root)
4. Click Save
5. Wait 1-2 minutes. Your site will be live at https://nightmaredesigns.github.io

STEP 4: Connect nightmaredesigns.org
1. Buy nightmaredesigns.org if you haven't (Namecheap, Cloudflare, etc.)
2. In your domain registrar's DNS settings, add these A records:
   @     A     185.199.108.153
   @     A     185.199.109.153  
   @     A     185.199.110.153
   @     A     185.199.111.153
3. Add CNAME record:
   www   CNAME   nightmaredesigns.github.io
4. Back in GitHub repo Settings → Pages, under "Custom domain" type: nightmaredesigns.org
5. Check "Enforce HTTPS" once DNS propagates (5min - 48hrs)

DONE. Your site is live at nightmaredesigns.org with free HTTPS.

=== PLOTTER WORKFLOW ===
Your logo and business_card.png are 300dpi. Import into your cutting software and trace. For vinyl, convert all text to outlines before cutting. You don't do die-cut stickers, so ignore any sticker sheet layouts.

=== CODER NOTES ===
index.html has all JS inline and unminified. Edit directly on GitHub or clone locally. The contact form uses mailto: to Caleb.gates@ntmre.com. To add a backend later, replace the form onsubmit handler. The gallery uses localStorage so clients can save their own photos.

=== TROUBLESHOOTING ===
Logo not showing? You used the embedded version, so it can't break. If you see a broken image, you uploaded the wrong file.
Email not working? mailto: requires the visitor to have an email app. For a web form, use Netlify Forms or Formspree later.
Domain not working? DNS takes time. Check https://dnschecker.org

Need help? The site is yours to edit. You're a coder, so crack it open.
