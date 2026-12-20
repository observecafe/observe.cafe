# 见微小馆 · The Observability Café

Personal observability engineering blog. Domain: <https://observe.cafe>.

- **Generator:** Hugo (PaperMod theme)
- **Hosting:** GitHub Pages, built by GitHub Actions
- **Languages:** English / 中文 / 日本語
- **Feed:** RSS

## Development

```bash
# local preview (with drafts)
hugo server -D

# production build
hugo
```

Output is written to `public/`.

## Structure

```
content/
  _index.md            home (default: English)
  about/_index.md      about page
  archives/_index.md   time-line archive
  posts/               articles
  zh-cn/               Chinese translations
  ja/                  Japanese translations
```

## Deployment

Pushing to `main` triggers `.github/workflows/hugo.yml`, which builds the site and
publishes it to GitHub Pages (source: GitHub Actions).

### Custom domain (observe.cafe)

The apex domain `observe.cafe` is bound to the repository (`static/CNAME`). At the
domain's DNS provider, point the apex to GitHub Pages with these A records:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

`www` is a CNAME → `observecafe.github.io` (no repository name), and redirects to
the apex. Once DNS propagates, GitHub verifies the domain and issues the HTTPS
certificate automatically.

### Analytics

Umami (Hobby cloud) is wired through `params.umami` in `hugo.yaml` (website ID and
script source) and injected by `layouts/_partials/extend_head.html`. The script
loads only in production builds; local `hugo server` sessions are not tracked.

