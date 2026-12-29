# CMD BBQ website

A Hugo static website for CMD, a three-friend KCBS competition BBQ team. The site is configured for the custom domain `cmdbbq.com` and GitHub Pages.

## Publish
1. In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
2. The included workflow builds the site and deploys it automatically on every push to `main`.
3. In **Settings → Pages → Custom domain**, enter `cmdbbq.com` if GitHub has not already detected the `CNAME` file. Enable **Enforce HTTPS** after DNS verification.

## GoDaddy DNS
At GoDaddy, open the domain's DNS management and add these records:

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | mmartinovic123.github.io |

Remove conflicting records for `@` or `www`. DNS changes can take time to propagate.

## Update content
- Edit `content/about.md` for the team story.
- Edit `content/competition.md` for events and results.
- Edit `content/gallery.md` to change gallery captions or add photos.
- Put new images in `static/images/` and reference them as `/images/filename.jpg`.

The initial About text is deliberately generic until the three members' names and nicknames are supplied.
