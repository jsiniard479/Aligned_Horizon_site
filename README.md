# Aligned Horizon — Website

A 4 page static site (Home, Resources, Campaign Progress, Contact) styled in grey · white · red. No build step, no dependencies, just HTML/CSS/JS. Ready to drop onto Cloudflare Pages.

## Files
```
aligned-horizon-site/
├── index.html        ← Landing page (includes the #donate section)
├── resources.html    ← Resources / guides
├── blog.html         ← Blog (renders posts from posts/ automatically)
├── progress.html     ← Campaign progress (timeline + goals)
├── contact.html      ← Contact page + form
├── styles.css        ← Shared stylesheet
├── main.js           ← Nav toggle + scroll animations
├── posts/
│   ├── index.json    ← List of posts (n8n updates this automatically)
│   └── *.md          ← One Markdown file per post (n8n commits these)
├── assets/
│   └── logo.png      ← ⚠️ ADD YOUR LOGO HERE (see below)
└── README.md
```

## How the blog auto publish works
1. This folder lives in a GitHub repo (`aligned-horizon-site`) connected to Cloudflare Pages.
2. The n8n workflow drafts a post, you approve it in Telegram, and n8n then:
   - updates `posts/index.json` (adds the new entry at the top), and
   - commits the post as `posts/<date>-<slug>.md`.
3. Cloudflare Pages sees the commit and redeploys. `blog.html` reads `posts/index.json` in the
   browser and renders the Markdown, so no build step is ever needed.

⚠️ One time setup: in the n8n workflow, open the three GitHub nodes (Get Blog Index, Update Blog
Index, Commit Blog Post) and replace the owner value `YOUR-GITHUB-USERNAME` with your GitHub username.

## Donations
The Donate button on the home page (`#donate` section) points to a placeholder Ko-fi URL.
Create your page on a donation platform (Ko-fi, GiveButter, PayPal, or a Stripe Payment Link) and
replace the `href` on the Donate button in `index.html`. Never collect card details on this site
directly; always send visitors to the hosted checkout. Do not describe donations as tax deductible
until the organization has formal nonprofit status.

## 1. Add your logo (required)
Save your Aligned Horizon logo image into the `assets/` folder named exactly **`logo.png`**.
That's the file the hero and the browser tab (favicon) use. A square-ish PNG on a transparent
or black background works best. (Until you add it, the hero shows the text "Aligned Horizon".)

## 2. Preview locally (optional)
Just double-click `index.html` — it opens in your browser. Everything works offline except the
Google Fonts, which load when you're online.

## 3. Publish to Cloudflare Pages (free)
Two easy ways:

**A. Drag-and-drop (fastest)**
1. Go to **dash.cloudflare.com → Workers & Pages → Create → Pages → Upload assets**.
2. Drag the whole `aligned-horizon-site` folder in.
3. Deploy → you get a free `*.pages.dev` URL instantly.
4. **Custom domain:** Pages project → *Custom domains* → add your domain (Cloudflare walks you through DNS). Free SSL is automatic.

**B. Git-connected (recommended once the blog auto-publishing is wired)**
1. Put this folder in a GitHub repo.
2. Cloudflare Pages → *Connect to Git* → pick the repo.
3. Build settings: **Framework preset = None**, **Build command = (empty)**, **Output directory = /**.
4. Every push auto-deploys. This is the setup that lets the n8n blog agent publish by committing a file.

## 4. Wire the contact form
In `contact.html`, the form currently points at a Formspree placeholder. Either:
- Create a free form at **formspree.io**, copy your endpoint, and replace `your-form-id` in the form `action`, **or**
- Point the `action` at an **n8n Webhook** URL to route submissions straight into your workflow/inbox.

## Notes
- Colors, fonts, and spacing are controlled by CSS variables at the top of `styles.css` — easy to tweak.
- The blog cards in `resources.html` and the guide download links are placeholders (`href="#"`);
  swap them for real links once the PDFs and blog posts are live.
- Update `hello@alignedhorizon.org` and the social links (currently `#`) with your real accounts.
