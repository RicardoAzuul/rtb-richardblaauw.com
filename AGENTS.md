## About this repo

Personal blog for www.richardblaauw.com, built with **Jekyll** and published by **GitHub Pages' built-in Jekyll build**. There is no GitHub Actions workflow, no framework and no JavaScript. Keep it that way (KISS/YAGNI). Vocabulary is in `GLOSSARY.md`.

### Writing a post

1. Create `_posts/YYYY-MM-DD-slug.md` containing only a front matter title, then the text:
   ```
   ---
   title: "My title"
   ---

   Text in Markdown.
   ```
   Add `lang: nl` to the front matter for a Dutch post. The layout (`post`) is applied automatically.
2. Preview locally: `bundle install` once, then `bundle exec jekyll serve` and open http://localhost:4000.
3. Commit and push to `master`, or merge a PR into `master`. Pages rebuilds and the post is online within a minute or two. The archive list on the front page and `feed.xml` update by themselves.

A post's address is `/YYYY/MM/DD/slug/`, set by `permalink` in `_config.yml`. That is the same pattern as the old WordPress site, so **do not change `permalink`**: old links depend on it. Posts with a future date are not published until that date.

### Hosting and DNS

- GitHub Pages serves the `master` branch, root folder. The repo is **public** and Pages serves **every file that is not excluded in `_config.yml`**, so never commit anything private. Files that are not part of the site (`AGENTS.md`, `GLOSSARY.md`, `docs/`, `Gemfile`) are listed under `exclude:`; add new non-site files there.
- GitHub builds with its own pinned versions of Jekyll and plugins (https://pages.github.com/versions/). `Gemfile` only mirrors them for local preview, so only use plugins from that list. `theme: null` disables the default theme; the layouts in `_layouts/` and `style.css` are the whole design.
- Canonical address is `www.richardblaauw.com` (HTTPS enforced). The apex redirects to it. The `CNAME` file is written by GitHub when the custom domain is saved in Settings → Pages. Do not edit it by hand, and do not change the domain casually: each change restarts the certificate request.
- The domain is registered at One.com on a domain-only plan, and DNS also lives there, as personal records: `www` CNAME → `ricardoazuul.github.io`, plus the four GitHub A and four AAAA records on the apex. The MX record is `0 .` (the domain deliberately receives no mail). Do not use "Reset DNS records" at One.com: it restores the old server.
- Before disabling Pages or deleting the repo, remove the DNS records first, otherwise someone else could claim the domain on GitHub.
- The domain renews on 30 April 2027.

### Content

- `index.html` is the front page (a Jekyll template that lists every post). The 14 old posts are in `_posts/`, with bodies in HTML, as converted from WordPress. Uploads (the photo and MP3) are in `wp-content/uploads/`, a path kept from WordPress so old links keep working; put new uploads there too.
- Links inside layouts and posts are root-absolute (`/style.css`, `/wp-content/...`), which works because the site lives at the domain root. In templates use the `relative_url` filter.
- The old posts were converted once in December 2026 from the old WordPress site, using throwaway scripts that were not kept. The original pages are in `archive/wordpress-original-posts.tar.gz` (extract with `tar --extract --gzip --file <that file>`). The old About page was left out of it on purpose, because it contained a personal email address.
- Dropped on purpose, do not re-add: comments, email subscription, WordPress login, About page (its text is in the front page intro). RSS was dropped at migration and then re-added through Jekyll (`/feed.xml`).

## Agent skills

### Issue tracker

Issues live in GitHub Issues (RicardoAzuul/rtb-richardblaauw.com), via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
