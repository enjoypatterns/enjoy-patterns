# Patterns website

Jekyll site promoting the Patterns iOS app.

```sh
export PATH=/opt/homebrew/opt/ruby/bin:$PATH   # Homebrew Ruby (macOS system Ruby is too old)
bundle install
bundle exec jekyll serve                       # http://localhost:4000
```

- Home page: `index.html`
- How people use it: one Markdown file per idea in `_uses/` (front matter: `title`, `order`, `color`, `summary`, `trackers`)
- Blog: `_posts/YYYY-MM-DD-slug.md` (front matter: `title`, `lead`)
- Privacy: `privacy.md`
- Styles: `assets/css/main.css` (light/dark, colours taken from the ensō logo)

The site address, App Store link, Ko-fi page and contact email are set in `_config.yml` (`url`, `app_store_url`, `ko_fi_url`, `contact_email`).
