## About this repo

Personal site for www.richardblaauw.com: plain static HTML and CSS, no build step, no generator, no framework. Keep it that way (KISS/YAGNI). Vocabulary is in `GLOSSARY.md`.

### Hosting and DNS

- GitHub Pages serves the `master` branch, root folder. `.nojekyll` disables the Jekyll build. The repo is **public** and Pages serves **every file in it**, so never commit anything private.
- Canonical address is `www.richardblaauw.com` (HTTPS enforced). The apex redirects to it. The `CNAME` file is written by GitHub when the custom domain is saved in Settings → Pages. Do not edit it by hand, and do not change the domain casually: each change restarts the certificate request.
- The domain is registered at One.com on a domain-only plan, and DNS also lives there, as personal records: `www` CNAME → `ricardoazuul.github.io`, plus the four GitHub A and four AAAA records on the apex. The MX record is `0 .` (the domain deliberately receives no mail). Do not use "Reset DNS records" at One.com: it restores the old server.
- Before disabling Pages or deleting the repo, remove the DNS records first, otherwise someone else could claim the domain on GitHub.
- The domain renews on 30 April 2027.

### Content

- `index.html` is the front page. The 14 posts live at `YYYY/MM/DD/slug/index.html`, the same paths they had on the old WordPress site. Do not rename or move them: old links and search results depend on those paths. The only uploads are in `wp-content/uploads/`.
- All internal links and the stylesheet link are **relative**, so pages work under any base path. Keep new links relative.
- The posts were converted once in December 2026 from the old WordPress site, using a throwaway script that was not kept. The original pages are in `archive/wordpress-original-posts.tar.gz` (extract with `tar --extract --gzip --file <that file>`). The old About page was left out of it on purpose, because it contained a personal email address.
- Dropped on purpose, do not re-add: comments, email subscription, RSS feeds, WordPress login, About page (its text is in the front page intro).

## Agent skills

### Issue tracker

Issues live in GitHub Issues (RicardoAzuul/rtb-richardblaauw.com), via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
