# ClaudeExpert Course Site

A single-page static site for the ClaudeExpert course landing page. No build step required — it's plain HTML/CSS/JS.

## Preview locally

```bash
npm run dev
```

Then open http://localhost:3000

## Deploy to Vercel via GitHub

**1. Push this project to GitHub**

```bash
git init
git add .
git commit -m "Initial commit: ClaudeExpert landing page"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```

(Create the empty repo first at https://github.com/new — don't initialize it with a README, or you'll need to `git pull --rebase` before pushing.)

**2. Import the repo into Vercel**

1. Go to https://vercel.com/new
2. Choose "Import Git Repository" and select the GitHub repo you just pushed
3. Framework Preset: Vercel will detect "Other" / static — leave build command and output directory blank (nothing to build)
4. Click **Deploy**

Vercel will give you a live `.vercel.app` URL within a minute or two.

**3. Every future update ships automatically**

Once connected, any `git push` to `main` triggers a new deployment automatically. Push to a different branch to get a preview URL before merging.

**4. Optional: custom domain**

In the Vercel project settings → Domains, add your own domain (e.g. `claudeexpert.sg`) and follow the DNS instructions Vercel provides.

## Project structure

```
.
├── index.html      # the entire site (HTML + CSS + JS, self-contained)
├── vercel.json      # static site config (clean URLs)
├── package.json     # local preview script only, no build step
└── .gitignore
```

## Notes

- Trainer name, bio, photo, phone number and email are still placeholders — search for `[` in `index.html` to find every remaining field to fill in.
- Review quotes in the rotating grid are placeholder testimonials — swap in real student feedback once you have it.
- Images are currently hotlinked from Unsplash and randomuser.me for placeholder purposes — replace with your own photography before going live.
