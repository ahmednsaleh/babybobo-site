# Baby Bobo marketing site

Static one-page site for Baby Bobo. Hosts the landing page, privacy policy, and support page required by Apple for App Store submission.

## Deploy to GitHub Pages

```bash
cd ~/Developer/baby-bobo-site
git init
git add .
git commit -m "feat: initial marketing site"
# Create empty repo on GitHub first: babybobo-site
git remote add origin https://github.com/ahmednsaleh/babybobo-site.git
git branch -M main
git push -u origin main
```

Then on github.com → repo → Settings → Pages → Source: `main / root`. Live in ~1 minute at:
`https://ahmednsaleh.github.io/babybobo-site/`

## URLs for App Store Connect

- **Privacy Policy URL** (REQUIRED): `https://ahmednsaleh.github.io/babybobo-site/privacy.html`
- **Support URL** (REQUIRED): `https://ahmednsaleh.github.io/babybobo-site/support.html`
- **Marketing URL** (optional): `https://ahmednsaleh.github.io/babybobo-site/`

## Custom domain later (optional, $12–20/yr)

Buy `babybobo.app` → add `CNAME` file with one line `babybobo.app` → point DNS at GitHub Pages. URLs become `babybobo.app/privacy` etc. You can swap this in after launch without resubmitting the app — just update the URLs in ASC.
