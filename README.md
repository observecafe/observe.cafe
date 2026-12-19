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
