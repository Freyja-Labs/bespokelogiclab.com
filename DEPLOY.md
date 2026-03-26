# Deploying Bespoke Logic Lab

## Quick start (local development)

```bash
# Install Hugo (macOS)
brew install hugo

# Or on Linux
sudo apt install hugo
# Or download from https://github.com/gohugoio/hugo/releases

# Run the dev server
cd site
hugo server -D
# Open http://localhost:1313
```

## Deploy to GitHub Pages

### 1. Create the repo

```bash
cd site
git init
git add .
git commit -m "Initial BLL site"
git branch -M main
git remote add origin git@github.com:Freyja-Labs/bespokelogiclab.com.git
git push -u origin main
```

### 2. Enable GitHub Pages

1. Go to **Settings > Pages** in the GitHub repo
2. Under **Source**, select **GitHub Actions**
3. The workflow in `.github/workflows/deploy.yml` will auto-deploy on every push to `main`

### 3. Point your Squarespace domain to GitHub Pages

Since your domain is registered through Squarespace, you need to update the DNS records there:

1. Log into **Squarespace Domains** (domains.squarespace.com)
2. Click your domain (bespokelogiclab.com)
3. Go to **DNS Settings**
4. **Delete** any existing A records or CNAME records for the root domain
5. **Add four A records** pointing to GitHub Pages:

   | Type | Host | Value |
   |------|------|-------|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |

6. **Add a CNAME record** for www:

   | Type | Host | Value |
   |------|------|-------|
   | CNAME | www | Freyja-Labs.github.io |

7. Back in GitHub repo **Settings > Pages**, enter `bespokelogiclab.com` as the custom domain
8. Check **Enforce HTTPS** (may take a few minutes to provision the certificate)

DNS propagation typically takes 15-60 minutes. You can verify with:
```bash
dig bespokelogiclab.com +short
# Should show the GitHub Pages IPs
```

## Adding new blog posts

```bash
hugo new blog/my-new-post.md
# Edit content/blog/my-new-post.md
# Set draft: false when ready
git add . && git commit -m "Add post: My New Post" && git push
# Auto-deploys via GitHub Actions
```

## Site structure

```
site/
├── hugo.toml              # Site config, nav, params
├── content/
│   ├── about.md           # About page
│   ├── blog/              # Blog posts (markdown)
│   ├── resources/         # Free downloads page
│   └── products/          # Products page
├── layouts/               # HTML templates
│   ├── _default/          # Base, single, list templates
│   ├── partials/          # Header, footer, head, email form
│   ├── page/              # Static page layout (about)
│   ├── resources/         # Resources page layout
│   └── products/          # Products page layout
├── static/
│   ├── css/main.css       # Brand stylesheet
│   ├── js/main.js         # Mobile nav toggle
│   ├── images/            # Site images
│   └── CNAME              # Custom domain file
└── .github/workflows/
    └── deploy.yml         # GitHub Actions auto-deploy
```

## Things to customize

- [ ] Replace `VIDEO_ID` in `layouts/index.html` with your first YouTube video ID
- [ ] Set up email signup — add your ConvertKit/Buttondown form action URL to `hugo.toml` (`emailSignupAction`)
- [ ] Add a favicon to `static/` (favicon.ico + apple-touch-icon.png)
- [ ] Add your logo/headshot to `static/images/`
- [ ] Update resource download links once PDFs are created
- [ ] Set up Google Analytics or Plausible (add snippet to `partials/head.html`)
